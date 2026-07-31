# Zenspace: Inline Editing on the Real Site (design)

**Date:** 2026-07-31
**Branch:** `site-revamp`
**App:** `app/` (Next.js 16.2.3 App Router, React 19.2.4, Tailwind 4, Supabase Postgres + Storage, Prisma 7)
**Status:** design, not yet implemented

---

## 1. Goal

Let the studio owner edit the website by standing on the website. Log in, append
`?edit=1` to any public URL, and every piece of database-backed content on that page
becomes directly editable in place: click a headline and type, click a photo and
replace it, drag a gallery photo to reorder it, press "Add" to create a new category
or artist or review. Changes save the moment they are committed, with an Undo toast.

The existing `/admin` forms stay exactly as they are. Two surfaces, one API, one
registry of field limits. The owner picks whichever fits the moment: the forms for
bulk data entry and for the fields that must not be free text (slugs, audience
enums, publish state), the live site for "that word is wrong" and "swap that photo".

Success looks like this. The owner never opens `/admin` to fix a typo. A visitor who
loads the same page gets byte-identical static HTML, makes zero extra network
requests, and downloads zero bytes of editor JavaScript.

## 2. Non-goals

These are out of scope by explicit decision, not by omission. Each one is a thing the
owner may ask for; the answer is no, and the reason is recorded here.

- **No section reordering.** The owner cannot move the reviews section above the
  artists section, or drag the piercing cards to the top of the home page. Section
  order is layout, and layout is code.
- **No style editing.** No font pickers, no colour pickers, no spacing controls, no
  per-element class overrides. The per-audience colour schemes in
  `components/PiercingAudienceContent.tsx:36-38` and `:49-51` stay locked.
- **No draft or publish workflow.** There is no preview state, no "save as draft", no
  scheduled publishing. Every commit is live immediately. The one place `published`
  exists (`blog_posts.published`) stays under the control of `/admin/blog`; inline
  post creation forces `published: true`.
- **No schema changes.** No new tables, no new columns, no migrations to
  `prisma/schema.prisma` or `supabase/schema.sql`. This is the constraint that decides
  most of the open questions below, and it is the reason a large amount of visible
  copy on the site cannot be made editable in this project (section 12).
- **No page builder.** The owner cannot add a new section, a new page, or a new kind
  of block outside the three block types `lib/blocks.ts` already defines.
- **No rich text.** `EditableText` edits plain strings. No bold, no links, no lists
  inside a paragraph. The `blocks` jsonb array is the only structured content and it
  already has its own editor at `app/admin/_components/BlockEditor.tsx`.
- **No multi-user conflict resolution.** Section 9 documents last-write-wins per
  field. There is no locking, no presence, no operational transform.

---

## 3. Architecture

### 3.1 The constraint that shapes everything

Every public route is statically rendered and cached. `app/(site)/layout.tsx:8` sets
`export const revalidate = 3600`, every getter in `lib/data.ts` is wrapped in
`unstable_cache` with a tag, and `app/api/admin/[table]/route.ts:29-89` (`bust()`)
fires `revalidateTag(tag, { expire: 0 })` plus targeted `revalidatePath` calls after
every write. `cacheComponents` / PPR is **not** enabled in `next.config.ts`.

The admin session is an httpOnly cookie. `app/api/admin/login/route.ts:26` sets
`admin=1` with `httpOnly: true, sameSite: "lax", path: "/", maxAge: 604800`.

Those two facts collide. The obvious implementation of "show the editor when the
admin is logged in" is to call `cookies()` in the `(site)` layout and branch. That is
exactly what must not happen. The bundled Next 16 docs are unambiguous:

> `cookies` is a Request-time API whose returned values cannot be known ahead of
> time. Using it in a layout or page will opt a route into dynamic rendering.
> Source: `node_modules/next/dist/docs/01-app/03-api-reference/04-functions/cookies.md:69`

A single `cookies()` call in `app/(site)/layout.tsx` would opt **every route under
`(site)`** into dynamic rendering. Every visitor would hit Postgres through
`getSiteSettings` / `getArtists` / `getCategories` on every request, `revalidate =
3600` would become meaningless, and the whole ISR model this repo was built around
would be gone. The cost of the editor would be paid by every anonymous visitor,
forever, so that one person can occasionally fix a typo.

The same reasoning rules out `useSearchParams()` for reading `?edit=1`:

> If a route is prerendered, calling `useSearchParams` will cause the Client
> Component tree up to the closest `Suspense` boundary to be client-side rendered.
> Source: `node_modules/next/dist/docs/01-app/03-api-reference/04-functions/use-search-params.md:82`

and, worse, at line 179: a static page that calls it without a `Suspense` boundary
**fails the production build**. `app/(site)/piercing/earrings/[slug]/page.tsx:6-7`
sets `dynamic = "force-static"` with `revalidate = 3600`, so it would be the first
casualty.

### 3.2 Activation: client-side, effect-only, lazy

The activation path is therefore entirely client-side and entirely inside an effect:

1. `<EditModeBoot />` mounts in `app/(site)/layout.tsx`, after `<WhatsAppFab />`. It
   is a `"use client"` component whose render output is `null`. It contributes nothing
   to the static HTML.
2. In `useEffect`, it reads `window.location.search` directly. Not `useSearchParams`,
   not the `searchParams` page prop. Reading `window.location` in an effect is invisible
   to the prerenderer, so the route stays static.
3. If `edit` is not `1`, it returns immediately and does nothing else, forever. No
   fetch, no dynamic import, no state.
4. Only if `edit=1` does it `fetch("/api/admin/me", { cache: "no-store" })`. That
   route is the only place the cookie is read, it runs server-side, and it returns
   `{ admin: boolean }` and nothing else.
5. On `{ admin: true }` it `await import("./EditorRoot")` and renders it into a
   portal. `EditorRoot` mounts the `EditProvider`, the toolbar, the undo toast host,
   and sets `document.documentElement.dataset.editMode = "1"`.
6. On `{ admin: false }` it renders a small "not signed in" prompt linking to
   `/admin-login?next=<current url>` and stops.

A visitor's experience: the HTML is identical byte for byte, `EditModeBoot` mounts,
its effect reads the query string, finds nothing, and returns. The `EditorRoot` chunk
is never requested because `import()` is only reached on the true branch. Webpack /
Turbopack code-splits it into its own chunk, so it is not in the shared bundle.

### 3.3 The shell-and-live split

Every primitive is two components. The **shell** is in the public bundle and is
deliberately tiny. The **live** component holds the contentEditable logic, the upload
picker, the drag-and-drop, the character counter, and is behind `React.lazy`.

```tsx
// components/edit/EditableText.tsx  ("use client")
const Live = lazy(() => import("./EditableTextLive"));

export function EditableText({ as: As = "span", className, children, ...rest }: EditableTextProps) {
  // Without the provider this is false and stays false. The lazy chunk is never
  // reached, so a visitor downloads none of the editor code.
  const editing = useEditMode();
  if (!editing) return <As className={className}>{children}</As>;
  return (
    <Suspense fallback={<As className={className}>{children}</As>}>
      <Live as={As} className={className} {...rest}>{children}</Live>
    </Suspense>
  );
}
```

`useEditMode()` reads a context whose default value is `false`. With no provider
mounted, the shell compiles down to "render the element you were given". The cost to
a visitor is the context module (about 20 lines) plus one extra client component
boundary per editable node.

That boundary is the one real cost of this design. Server components such as
`app/(site)/piercing/earrings/[slug]/page.tsx` currently render their text directly;
after this change each editable string sits inside a client component. Most of the
site is already `"use client"` (`PageContent`, `AboutContent`, `CategoryContent`,
`ContactContent`, `PiercingAudienceContent`, `OurArtistsContent`,
`ArtistProfileContent`, `Navbar`, `Footer`), so the incremental cost is limited to
the earrings detail page and `components/BlockRenderer.tsx`, which will need a thin
client wrapper.

### 3.4 New module layout

```
lib/edit/fields.ts             the registry (section 6). Single source of truth.
lib/edit/tables.ts             EditableTable union, singleton tables, cascade map.
lib/edit/EditContext.tsx       EditProvider + useEditMode() + useEditActions().
lib/edit/useSave.ts            save / create / remove / reorder, optimistic + undo.
lib/edit/motion.ts             useEditSafeMotion(): strips whileHover/whileInView.
components/edit/EditModeBoot.tsx        public bundle, renders null.
components/edit/EditorRoot.tsx          lazy chunk: provider, toolbar, toast host.
components/edit/EditToolbar.tsx         fixed bar: status, pending count, Exit.
components/edit/UndoToast.tsx           "Saved. Undo" / "Save failed. Retry".
components/edit/EditLink.tsx            <Link> wrapper that preserves ?edit=1.
components/edit/EditableText.tsx        shell   + EditableTextLive.tsx
components/edit/EditableImage.tsx       shell   + EditableImageLive.tsx
components/edit/EditableCollection.tsx  shell   + EditableCollectionLive.tsx
components/edit/EditableStars.tsx       adapter over EditableText (reviews.rating).
components/edit/EditableBlocks.tsx      adapter over EditableCollection (jsonb).
app/api/admin/me/route.ts               GET -> { admin: boolean }.
app/api/admin/[table]/reorder/route.ts  POST { ids } -> one transaction, one bust().
```

### 3.5 Data flow of one edit

```
owner types in a contentEditable
  -> local overlay state in EditProvider  (screen updates immediately)
  -> commit on blur, or 800ms idle, or Enter on a single-line field
  -> useSave.save({ table, id, field }, next, prev)
  -> PATCH /api/admin/<table>  body: { id, <field>: next }   (only the changed field)
  -> route guard() checks the admin cookie
  -> prisma update
  -> bust(table): revalidateTag(..., { expire: 0 }) + revalidatePath(...)
  -> 200 -> UndoToast "Saved. Undo" for 8s
  -> on toast expiry (or immediately for nav/footer fields) useRouter().refresh()
```

`refresh()` from `next/cache` is not usable here. The bundled doc is explicit:
"`refresh` can **only** be called from within Server Actions. It cannot be used in
Route Handlers, Client Components, or any other context."
(`node_modules/next/dist/docs/01-app/03-api-reference/04-functions/refresh.md:10`).
The client uses `useRouter().refresh()` from `next/navigation`, which re-requests the
route; because `bust()` already invalidated the cache entry, the refreshed payload
contains the new value.

### 3.6 Motion interference

Every content component on this site is wrapped in framer-motion. Three distinct
problems, all of which need the same fix.

- **`whileHover` transforms move the target out from under the cursor.** The hero
  media (`components/PageContent.tsx:102-107`, `scale: 1.02, rotate: 1`), artist card
  photos (`:351-353`, `scale: 1.04, rotate: -1`), the process cards (`:509-533`, `y:
  -10`), `components/OurArtistsContent.tsx:60`,
  `components/ArtistProfileContent.tsx:93`,
  `components/CategoryDetailContent.tsx:68`, and the piercing gallery items
  (`components/PiercingAudienceContent.tsx:168`, `y: -8, scale: 1.02`). A hover
  toolbar or a drag handle on any of these jitters.
- **`whileInView` with `viewport={{ once: true }}` starts children at `opacity: 0`.**
  An item appended to a collection after the entrance animation has already fired can
  mount invisible and never animate in. Seen at `PageContent.tsx:343`,
  `PiercingAudienceContent.tsx:112` and `:157`, `OurArtistsContent.tsx:47-53`,
  `CategoryContent.tsx:39-45`, `CategoryDetailContent.tsx:57-63`,
  `ArtistProfileContent.tsx:78-83`, `AboutContent.tsx:109-114`.
- **An active CSS transform mis-places the contentEditable caret in Safari.** The
  closing CTA animates `scale: 0.9 -> 1` (`PageContent.tsx:548`) around the very h2 and
  p that are editable.

Fix: `lib/edit/motion.ts` exports `useEditSafeMotion(props)`. When edit mode is off it
returns `props` unchanged. When edit mode is on it returns props with `whileHover` and
`whileTap` removed, `whileInView` replaced by `animate`, and `initial` set to `false`
so nothing starts hidden or transformed. Call sites become
`<motion.div {...useEditSafeMotion({ whileHover: ..., variants: ... })}>`. This keeps
the animations exactly as they are for visitors and disables them only for the one
person editing.

`components/Marquee.tsx:26-27` renders its children twice, the second copy
`aria-hidden`. Two extra rules: the clone must be rendered with the edit provider
suppressed (so no handles appear on it at all), and `globals.css` gains
`html[data-edit-mode] .marquee-track { animation-play-state: paused }` so the owner is
not chasing a moving target.

---

## 4. The three primitives

All three are `"use client"`. `table` is the union from `lib/edit/tables.ts`, which is
the same nineteen keys the API's `MODELS` map accepts
(`app/api/admin/[table]/route.ts:105-133`).

### 4.1 EditableText

```ts
import type { ElementType, ReactNode } from "react";
import type { EditableTable } from "@/lib/edit/tables";

export type EditableTextProps = {
  /** Backing table. "site_settings" is the singleton and needs no id. */
  table: EditableTable;
  /** Row id. Required except for site_settings, which the API upserts at id 1. */
  id?: string;
  /** Column name. `${table}.${field}` must exist in lib/edit/fields.ts. */
  field: string;
  /**
   * The raw string that goes into the editor. Defaults to `children` when
   * children is a string. Pass it explicitly whenever the rendered output is
   * decorated, e.g. `{count}+` or a quoted review.
   */
  value?: string | null;
  /** Rendered as-is when edit mode is off. */
  children: ReactNode;
  /** Element to render. Defaults to "span". */
  as?: ElementType;
  className?: string;
  /**
   * Overrides the registry cap. Use ONLY when this render site is tighter than
   * the registry default, never to loosen it. Loosening is a registry change.
   */
  max?: number;
  /** Shown in edit mode when the value is empty. Without it the field is unreachable. */
  placeholder?: string;
  /**
   * True when a hardcoded fallback constant is on screen rather than the DB value
   * (pickLocal, DEFAULT_BODY, COPY.title, the "|| ..." literals). The editor opens
   * empty rather than pre-filled with a string that is not in the database.
   */
  isFallback?: boolean;
  /** Allows newlines. Defaults to the registry kind being "textarea". */
  multiline?: boolean;
  /**
   * Renders the affordance as a popover button next to the element instead of
   * making the element itself editable. Required for values that live in an
   * attribute (href, src, poster, alt) and have no editable text node.
   */
  asPopover?: boolean;
  /** Popover label when the value is not visible on screen at all. */
  popoverLabel?: string;
};

export function EditableText(props: EditableTextProps): React.ReactElement;
```

Behaviour in edit mode: a dotted outline on hover, a caret on click, a live counter
badge showing `42/60` that turns amber at 85% of the cap and red at the cap. Input
past the cap is refused (the `beforeinput` event is cancelled). A paste over the cap
is truncated and the toast says how many characters were dropped. Commit on blur,
on `Enter` for single-line fields, on `Cmd/Ctrl+Enter` for multiline. `Escape` reverts
to the pre-edit value without saving.

### 4.2 EditableImage

Covers images, videos and the one PDF. The name stays `EditableImage` because that is
what the owner calls all of them.

```ts
export type EditableImageProps = {
  table: EditableTable;
  id?: string;
  field: string;
  /** Current stored URL. null means the column is empty and a fallback is on screen. */
  value: string | null;
  /** The existing <Image>/<video>/poster subtree, rendered untouched when not editing. */
  children: ReactNode;
  /**
   * What the browser file picker accepts. Defaults to the registry kind:
   * image -> "image/*", video -> "video/*", pdf -> "application/pdf".
   */
  accept?: string;
  /**
   * Aspect ratios this column is cropped to at its various render sites, so the
   * picker can warn before a portrait upload is centre-cropped.
   * e.g. ["1/1 on the card", "16/9 on the detail page"].
   */
  crops?: readonly string[];
  /**
   * "overlay"  - a Replace/Remove bar over the image (the default).
   * "corner"   - a small badge, for images inside a clickable card.
   * "detached" - a labelled button rendered nearby; the only option for values
   *              that never appear as a visible element (a video poster, a PDF href).
   */
  anchor?: "overlay" | "corner" | "detached";
  /** Human label for the detached/empty affordance, e.g. "Hero video (optional)". */
  label?: string;
  /** Allows clearing the value to null. Off for columns the layout requires. */
  clearable?: boolean;
  className?: string;
};

export function EditableImage(props: EditableImageProps): React.ReactElement;
```

Upload goes through the existing `lib/uploadMedia.ts`: `POST /api/admin/upload-url`
mints a signed Supabase URL, the browser PUTs the bytes straight to storage, and the
returned public URL is what gets PATCHed. **Never** proxy bytes through a route; that
is the ~4.5 MB serverless body cap that the 2026-07-24 revamp already fixed.

The `value === null` case is the important one. Roughly a third of the images on this
site render a hardcoded local fallback when the column is empty: `pickLocal()`
(`PageContent.tsx:15-25`) for the hero, artists, categories and reviews;
`FALLBACK_STUDIO_PHOTOS` (`AboutContent.tsx:7-12`); the literal
`"/assets/photos/tattoo-7.jpeg"` and `"/assets/photos/tattoo-4.jpeg"` for the two home
piercing cards (`PageContent.tsx:228`, `:284`). With `value === null` the primitive
shows an "Add a photo" affordance, not "Replace this photo", because there is nothing
to replace. `about_photo_1` / `about_photo_2` are the sharpest case: they fall back to
`photos[0]?.src` / `photos[1]?.src` (`AboutContent.tsx:35-36`), so the image on screen
may be a `studio_photos` row while the write target is `site_settings`. The editor
always writes `site_settings.about_photo_N` regardless of what is displayed.

### 4.3 EditableCollection

```ts
export type CollectionItem = { id: string; sort_order?: number | null };

export type EditableCollectionProps<T extends CollectionItem> = {
  table: EditableTable;
  items: T[];
  /**
   * Columns stamped onto every row this collection creates. This is how a row
   * lands on the right page: { audience: "kids" } for piercing_photos and
   * safety_items, { category_id } for category_photos and earring_products,
   * { artist_id } for portfolio_items.
   */
  scope?: Record<string, string | number | boolean | null>;
  /** Blank row for "Add". Merged over `scope`. e.g. { client_name: "New client", rating: 5 }. */
  template?: Record<string, unknown>;
  /** Column that carries the order. null disables drag-reorder (blog_posts, jsonb blocks). */
  orderField?: "sort_order" | null;
  /**
   * Identifies synthetic rows that are not in the database: GUEST_ARTISTS
   * ("guest-1"), PLACEHOLDER_REVIEWS ("p-r-1"), the "f-studio"/"f-0" studio
   * fallbacks, FALLBACK_STUDIO_PHOTOS ("fallback-0"). These render as "Add"
   * slots and never get an editable handle pointing at a fake id.
   */
  isPlaceholder?: (item: T) => boolean;
  /** Per-item render. `index` exists for the jsonb blocks case, which has no id. */
  children: (item: T, index: number) => ReactNode;
  /** Wrapper element, so grid/flex classes stay in the page and out of the primitive. */
  as?: ElementType;
  className?: string;
  /** Label on the add button, e.g. "Add a studio photo". */
  addLabel?: string;
  /**
   * Extra sentence in the delete confirmation. Must be non-null wherever the
   * delete cascades: earring_categories deletes its products
   * (prisma/schema.prisma:193), categories deletes its photos (:130), artists
   * deletes its portfolio items (:172).
   */
  deleteWarning?: (item: T) => string | null;
  /** Sentence shown above the reorder handles when the order is shared across routes. */
  reorderNote?: string;
};

export function EditableCollection<T extends CollectionItem>(
  props: EditableCollectionProps<T>,
): React.ReactElement;
```

The rule that makes this primitive worth building: **when edit mode is on, the
collection container always renders, even at length 0.** Today an empty collection
deletes its own container and there is no place to click. Nine sites do this:
`PiercingAudienceContent.tsx:154` (`{photos.length > 0 && ...}` removes the whole
gallery section), `SafetyItems.tsx:5` (`if (items.length === 0) return null`),
`AboutContent.tsx:102` (`{photos.length > 1 && ...}`), plus the "coming soon" branches
at `OurArtistsContent.tsx:44`, `CategoryContent.tsx:36`,
`CategoryDetailContent.tsx:54`, `ArtistProfileContent.tsx:85`,
`PiercingAudienceContent.tsx:145` and `earrings/[slug]/page.tsx:34`. Without this rule
several fields are permanently unreachable from the inline surface. The same rule
applies to `EditableText` and `EditableImage`: every truthiness guard on this site
(`{e.description && ...}`, `{p.caption && ...}`, `{waHref && ...}`, `{tel && ...}`,
`{p.price_inr != null && ...}`) must gain an `|| editing` so an empty value still has
a slot.

### 4.4 Two adapters (not new primitives)

- **`EditableStars`** for `reviews.rating`. An Int 1..5 rendered as a repeated
  `<Star>` (`PageContent.tsx:597`). A text input is wrong; this is five clickable
  stars that PATCH `{ id, rating: n }`. Built on the same `useSave` hook.
- **`EditableBlocks`** for the `blocks` jsonb array shared by `blog_posts` and
  `legal_pages`. It wraps `EditableCollection` with `orderField: null` and index keys,
  and it overrides the save path: every change PATCHes the **entire array** as one
  value, because `lib/blocks.ts` gives blocks no per-item id. Undo snapshots the whole
  array. This is the one collection where a failed save loses more than one field, and
  the toast says so.

---

## 5. The field registry

`lib/edit/fields.ts` is the single source of truth for labels, kinds and hard caps.
Both the inline primitives and the existing `/admin` forms
(`app/admin/_components/forms.ts`, `app/admin/_components/SettingsSection.tsx`) read
from it, so a cap can never disagree between the two surfaces.

```ts
export type FieldKind =
  | "text" | "textarea" | "url" | "image" | "video" | "pdf" | "int" | "stars" | "select";

export type FieldDefinition = {
  label: string;
  kind: FieldKind;
  /** Hard character cap for text/textarea/url. Digit count for int. Absent for media. */
  max?: number;
  /** Why the cap is what it is, and any cross-page warning. Shown as help text. */
  help?: string;
  options?: readonly string[];        // kind: "select"
  /** This column renders on more than one route. The editor warns before saving. */
  siteWide?: boolean;
  /** Aspect ratios this image gets cropped to. */
  crops?: readonly string[];
  /** Editable from /admin only. Present so the registry documents the whole column set. */
  adminOnly?: true;
};

export const FIELDS: Record<string, FieldDefinition>;
export function fieldDef(table: string, field: string): FieldDefinition | undefined;
```

Caps were derived from the real rendered widths, and where one column renders at two
typographic scales **the tighter one wins**. That is why `earring_categories.name` is
28 (the ~300px card at `text-2xl`, `PiercingAudienceContent.tsx:136`) and not 40 (the
full-width `text-5xl md:text-6xl` hero, `earrings/[slug]/page.tsx:21`), and why
`categories.name` is 24 (the `/category` card h2 shares its flex row with the
"Explore" span, `CategoryContent.tsx:69`) and not 34 (`PageContent.tsx:400`).

### 5.1 site_settings (singleton, PATCHed without an id)

| Key | Label | Kind | Max | Notes |
|---|---|---|---|---|
| `site_settings.hero_title` | Hero headline (bold first line) | text | 60 | `PageContent.tsx:74` |
| `site_settings.hero_subtitle` | Hero second line (italic) | text | 40 | `PageContent.tsx:76` |
| `site_settings.hero_description` | Hero paragraph | textarea | 180 | `PageContent.tsx:79` |
| `site_settings.hero_image` | Hero photo | image | n/a | `:121`; also the video poster at `:112` |
| `site_settings.hero_video` | Hero video (optional) | video | n/a | `:111`. Set, and it replaces the hero photo |
| `site_settings.home_piercing_kids_image` | Kids piercing card photo | image | n/a | `:228`, round crop |
| `site_settings.home_piercing_adults_image` | Adults piercing card photo | image | n/a | `:284`, round crop |
| `site_settings.google_review_count` | Google review count | int | 5 | Int column. `:426` renders `{n}+`, `ContactContent.tsx:119` renders `{n} reviews` |
| `site_settings.google_reviews_url` | Google reviews link | url | 200 | `ContactContent.tsx:109`, href only |
| `site_settings.cta_title` | Closing CTA headline | text | 70 | `PageContent.tsx:553` |
| `site_settings.cta_subtitle` | Closing CTA subtitle | textarea | 140 | `PageContent.tsx:556` |
| `site_settings.aftercare_pdf` | Aftercare PDF | pdf | n/a | `PageContent.tsx:521`, href on the After Care card |
| `site_settings.about_title` | About page title | text | 60 | `AboutContent.tsx:48` |
| `site_settings.about_heading` | About section heading | text | 40 | `AboutContent.tsx:93` |
| `site_settings.about_body` | About paragraphs | textarea | 1200 | `AboutContent.tsx:96`, split on blank lines |
| `site_settings.about_photo_1` | About photo 1 (large, back) | image | n/a | `AboutContent.tsx:64` |
| `site_settings.about_photo_2` | About photo 2 (front) | image | n/a | `AboutContent.tsx:76` |
| `site_settings.piercing_kids_title` | Kids piercing headline | text | 55 | `PiercingAudienceContent.tsx:91` |
| `site_settings.piercing_adults_title` | Adults piercing headline | text | 55 | `PiercingAudienceContent.tsx:91` |
| `site_settings.piercing_kids_intro` | Kids piercing intro | textarea | 220 | `:92` |
| `site_settings.piercing_adults_intro` | Adults piercing intro | textarea | 220 | `:92` |
| `site_settings.piercing_title` | Piercing landing headline | text | 48 | **Orphan column, to be wired.** See 5.6 |
| `site_settings.piercing_intro` | Piercing landing intro | textarea | 200 | **Orphan column, to be wired.** |
| `site_settings.piercing_baby_blurb` | Piercing landing kids blurb | text | 90 | **Orphan column, to be wired.** |
| `site_settings.address` | Studio address | textarea | 240 | siteWide. Footer, contact card, contact "Find us" **and the Google Maps query** |
| `site_settings.phone` | Phone number(s) | text | 40 | siteWide. Split on `/` or `,` for the tel: href |
| `site_settings.email` | Contact email | text | 48 | siteWide. `Footer.tsx:14` renders it twice, in the mailto and as the text |
| `site_settings.whatsapp` | WhatsApp number | text | 20 | siteWide. Country code + digits, no `+` |
| `site_settings.instagram` | Instagram profile URL | url | 200 | siteWide |
| `site_settings.facebook` | Facebook page URL | url | 200 | siteWide |
| `site_settings.pinterest` | Pinterest profile URL | url | 200 | siteWide |

`address` is capped at 240, not the 200 that a naive read of the contact page would
suggest. The value seeded by `supabase/schema.sql` is 206 characters, so any cap below
about 210 would refuse the string the site is already rendering.

`google_review_count` is capped at 5 digits. The tighter of the two render sites wins,
and 99,999 reviews is a comfortable ceiling. The API already coerces this column
(`app/api/admin/[table]/route.ts:209-220`, `normalizeSettingsBody`), so the inline
editor sends a numeric string and lets the route truncate.

### 5.2 Home page tables

| Key | Label | Kind | Max | Notes |
|---|---|---|---|---|
| `studio_photos.photo` | Studio photo | image | n/a | Home marquee `PageContent.tsx:155`, About grid `AboutContent.tsx:118` |
| `studio_photos.caption` | Studio photo caption | text | 60 | Visible on /about (`:126`); alt-text only on the home page (`PageContent.tsx:143`) |
| `short_videos.video` | Short video clip (9:16) | video | n/a | `ShortVideoCard.tsx:37` |
| `short_videos.poster` | Short video poster | image | n/a | `ShortVideoCard.tsx:38` |
| `short_videos.caption` | Short video caption | text | 60 | `ShortVideoCard.tsx:47` |
| `reviews.photo` | Review photo | image | n/a | `PageContent.tsx:587`; also the video poster at `:578` |
| `reviews.video` | Review video (optional) | video | n/a | `PageContent.tsx:577` |
| `reviews.client_name` | Client name | text | 32 | `:595` |
| `reviews.rating` | Star rating | stars | 1..5 | `:597`. Int column, star picker, never a text box |
| `reviews.review` | Review text | textarea | 220 | `:601`, `line-clamp-5`. Over the cap is truncated with an ellipsis, not broken |

### 5.3 Artists and categories

| Key | Label | Kind | Max | Notes |
|---|---|---|---|---|
| `artists.photo` | Artist photo | image | n/a | `PageContent.tsx:356`, `OurArtistsContent.tsx:64`, `ArtistProfileContent.tsx:44` |
| `artists.name` | Artist name | text | 28 | Tighter of `PageContent.tsx:364` (30) and `OurArtistsContent.tsx:73` (28) |
| `artists.role` | Artist role | text | 24 | Uppercase, `tracking-widest` |
| `artists.experience` | Experience | text | 40 | `ArtistProfileContent.tsx:69` |
| `artists.specialty` | Specialty | text | 60 | `ArtistProfileContent.tsx:70` |
| `artists.bio` | Artist bio | textarea | 900 | `ArtistProfileContent.tsx:72` |
| `artists.slug` | URL slug | text | 80 | `adminOnly`. Changing it breaks every existing link |
| `artists.portfolio_url` | External portfolio URL | url | 200 | `adminOnly`. Rendered nowhere on the profile page today |
| `categories.photo` | Category cover photo | image | n/a | `PageContent.tsx:392`, `CategoryContent.tsx:56` |
| `categories.name` | Category name | text | 24 | Binding site is `CategoryContent.tsx:69`, sharing a row with "Explore" |
| `categories.description` | Category description | textarea | 320 | Currently dead on the public site. See 5.6 |
| `categories.slug` | URL slug | text | 80 | `adminOnly` |
| `category_photos.photo` | Category photo | image | n/a | `CategoryDetailContent.tsx:72` |
| `category_photos.caption` | Photo caption | text | 70 | `CategoryDetailContent.tsx:79`; doubles as alt text |
| `portfolio_items.photo` | Portfolio photo | image | n/a | `ArtistProfileContent.tsx:96` |
| `portfolio_items.title` | Portfolio title | text | 60 | `adminOnly`. Never rendered on the public site |

### 5.4 Piercing tables

| Key | Label | Kind | Max | Notes |
|---|---|---|---|---|
| `piercing_photos.photo` | Gallery photo | image | n/a | `PiercingAudienceContent.tsx:171`, `aspect-[4/5]` |
| `piercing_photos.caption` | Gallery photo caption | text | 70 | `:172`; doubles as alt text |
| `piercing_photos.audience` | Audience | select | kids / adults | `adminOnly` inline; stamped from the route on create |
| `safety_items.photo` | Safety item photo | image | n/a | `SafetyItems.tsx:14`, `aspect-[4/3]` in a 260px column |
| `safety_items.title` | Safety item title | text | 60 | `SafetyItems.tsx:18` |
| `safety_items.body` | Safety item body | textarea | 400 | `SafetyItems.tsx:19`, `whitespace-pre-wrap` |
| `safety_items.audience` | Audience | select | kids / adults / both | `adminOnly` inline. A typo makes the row vanish from both pages |
| `earring_categories.photo` | Earring category cover | image | n/a | Cropped 1/1 on the card, 16/9 as the hero |
| `earring_categories.name` | Earring category name | text | 28 | Card at `PiercingAudienceContent.tsx:136` is the binding constraint |
| `earring_categories.description` | Earring category description | textarea | 160 | Card `text-sm` is the binding constraint, not the wide page paragraph |
| `earring_categories.audience` | Audience | select | kids / adults / both | `adminOnly` inline |
| `earring_categories.slug` | URL slug | text | 80 | `adminOnly`. Unique; changing it breaks links and printed QR codes |
| `earring_products.photo` | Earring product photo | image | n/a | `earrings/[slug]/page.tsx:41`, `aspect-square` |
| `earring_products.name` | Earring product name | text | 34 | `:47` |
| `earring_products.price_inr` | Price (INR) | int | 7 | `:48`. Int column; must be coerced client-side or the PATCH is rejected |
| `earring_products.description` | Earring product description | textarea | 170 | `:51` |

### 5.5 Blog, legal and blocks

| Key | Label | Kind | Max | Notes |
|---|---|---|---|---|
| `blog_posts.cover_image` | Post cover image | image | n/a | `blog/page.tsx:21`, `blog/[slug]/page.tsx:26` |
| `blog_posts.title` | Post title | text | 70 | Both list card and detail h1 |
| `blog_posts.excerpt` | Post excerpt | textarea | 160 | List card only |
| `blog_posts.slug` | URL slug | text | 80 | `adminOnly`. See the slug-clobber hazard in section 8.4 |
| `blog_posts.published` | Published | select | true / false | `adminOnly` |
| `blog_posts.published_at` | Publish date | text | n/a | `adminOnly`. Drives list order |
| `legal_pages.title` | Page title | text | 48 | `privacy/page.tsx:14`, `terms/page.tsx:14` |
| `legal_pages.slug` | URL slug | text | 20 | `adminOnly`. `"terms"` or `"privacy"`; changing it 404s the page |
| `blocks.heading.text` | Heading | text | 80 | `BlockRenderer.tsx:10` and `:12` |
| `blocks.heading.level` | Heading size | select | h2 / h3 | `BlockRenderer.tsx:9` |
| `blocks.paragraph.text` | Paragraph | textarea | 2000 | `BlockRenderer.tsx:16`, `whitespace-pre-wrap` |
| `blocks.image.url` | Content image | image | n/a | `BlockRenderer.tsx:22` |
| `blocks.image.caption` | Image caption | text | 120 | `BlockRenderer.tsx:24`; doubles as the alt text |

The five `blocks.*` keys are shared by `blog_posts.blocks` and `legal_pages.blocks`.
`components/BlockRenderer.tsx` serves `/blog/[slug]`, `/privacy` and `/terms`, so one
set of keys covers all three routes. Note the two column widths on the blog detail
page: the h1 and cover sit in `max-w-3xl` (768px), while `BlockRenderer.tsx:6` applies
its own `max-w-2xl` (672px). Counter popovers must not assume one width.

### 5.6 Wiring fixes the registry depends on

Three columns exist and are edited today but reach no visible pixel. They must be
wired before or during this work, otherwise the owner edits a field that never
appears.

1. **`categories.description` is dead.** `app/(site)/category/[slug]/page.tsx:5-10`
   declares a hardcoded `FRIENDLY_DESCRIPTION` map keyed on slug, and line 26 passes
   `description={FRIENDLY_DESCRIPTION[slug]}`. The DB column is edited via
   `CATEGORY_FIELDS` (`app/admin/_components/forms.ts:18`) and silently discarded.
   Any category whose slug is not `"realistic"` or `"small-minimal"` renders no
   description at all. Fix: pass `cat.description`, drop the map.
2. **`piercing_title`, `piercing_intro`, `piercing_baby_blurb` are orphans.** They
   exist in `prisma/schema.prisma:27-29`, in `lib/data.ts:45-47` and in
   `supabase/schema.sql:20-22`, and are read by nothing. Meanwhile
   `app/(site)/piercing/page.tsx` fetches no data at all and hardcodes nine strings.
   Wiring these three to the h1 (`:14`), the intro (`:15`) and the kids blurb (`:29`)
   makes most of that page editable with no schema change. The remaining four strings
   there (both card h2s, the adults blurb, the two "Explore" labels) have no column
   and must stay hardcoded.
3. **`portfolio_items` loses its ids before render.**
   `app/(site)/our-artist/[slug]/page.tsx:24` does `(a.portfolio || []).map((p) =>
   p.photo)`, so `ArtistProfileContent` receives `works: string[]`. `EditableCollection`
   needs the row id to PATCH or DELETE. The prop must become an object array. Milder
   versions of the same problem: `app/(site)/our-artist/page.tsx:10` and
   `app/(site)/category/[slug]/page.tsx:27` both drop `sort_order`.

Related, type-only and required for drag-reorder: `sort_order` is missing from
`StudioPhoto` (`lib/data.ts:76`), `CategoryPhoto` (`:75`), `Category` (`:74`),
`PiercingPhoto` (`:77`), `PortfolioItem` (`:82`) and `Artist` (`:62`), even though
every Prisma model declares it and every getter orders by it. Widening these types is
a code change, not a schema change.

Two other findings that need a decision but no code in this project:

- **`earring_options` is a dead table.** `prisma/schema.prisma:72-81`,
  `getEarringOptions` at `lib/data.ts:266`, `TAGS.earringOptions`, an entry in the
  API's `MODELS` map, and a whole `CrudList` at
  `app/admin/piercing-content/page.tsx:30-48`, and it is rendered by nothing. It was
  superseded by `earring_categories` + `earring_products`. Build no inline UI for it.
- **Stale admin help text.** `app/admin/piercing-content/page.tsx:19` says
  `aftercare_pdf` is "Shown as a download button on both piercing pages." It is not;
  its only render is the home page Process section (`PageContent.tsx:521`).

---

## 6. Collections and ordering

| Collection | Table | Order column | Scope stamped on create | Where |
|---|---|---|---|---|
| Home studio marquee | `studio_photos` | `sort_order` | none | `PageContent.tsx:141` |
| About studio grid | `studio_photos` | `sort_order` | none | `AboutContent.tsx:108` |
| "Watch us at work" | `short_videos` | `sort_order` | none | `PageContent.tsx:175` |
| Home artists | `artists` | `sort_order` | none | `PageContent.tsx:347` |
| Home categories | `categories` | `sort_order` | none | `PageContent.tsx:384` |
| Home reviews | `reviews` | `sort_order` | none | `PageContent.tsx:453` |
| /our-artist grid | `artists` | `sort_order` | none | `OurArtistsContent.tsx:54` |
| /category grid | `categories` | `sort_order` | none | `CategoryContent.tsx:46` |
| Category photos | `category_photos` | `sort_order` | `category_id` | `CategoryDetailContent.tsx:64` |
| Artist portfolio | `portfolio_items` | `sort_order` | `artist_id` | `ArtistProfileContent.tsx:89` |
| Piercing "Recent work" | `piercing_photos` | `sort_order` | `audience` | `PiercingAudienceContent.tsx:164` |
| Earring categories | `earring_categories` | `sort_order` | `audience` | `PiercingAudienceContent.tsx:119` |
| Earring products | `earring_products` | `sort_order` | `category_id` | `earrings/[slug]/page.tsx:37` |
| Safety items | `safety_items` | `sort_order` | `audience` | `SafetyItems.tsx:10` |
| Blog list | `blog_posts` | **none** | `published: true`, `published_at: now()` | `blog/page.tsx:18` |
| Post / legal body | jsonb `blocks` | array index | none | `BlockRenderer.tsx:7` |

Notes that change behaviour:

- **Blog reorder is disabled on purpose.** `lib/data.ts:396` orders
  `[{ published_at: "desc" }, { sort_order: "asc" }]`, so `sort_order` is only a
  tiebreaker between posts sharing a timestamp. A drag handle on `/blog` would appear
  to do nothing. Changing the getter's `orderBy` is a code change, not a schema change,
  but it changes public ordering semantics and needs the owner's explicit sign-off
  (open question OQ-3).
- **Cross-page coupling must be stated in the UI.** `studio_photos` feeds the home
  marquee and the About grid. `safety_items` and `earring_categories` rows with
  `audience: "both"` render on `/piercing/kids` **and** `/piercing/adults`, so
  reordering while standing on the kids page silently reorders the adults page. That is
  what `reorderNote` is for.
- **Reorder is one request, not N.** Dragging item 6 to position 1 renumbers six rows.
  Six PATCHes means six `bust()` calls and six revalidation storms. A new route
  `POST /api/admin/[table]/reorder` takes `{ ids: string[] }`, writes them in one
  `prisma.$transaction`, and calls `bust(table)` once.
- **Blocks are keyed by array index.** `lib/blocks.ts` gives blocks no id, so this is
  the only collection on the site not keyed by a database id, and the only one where a
  change PATCHes the entire value.
- **Delete cascades.** Deleting an `earring_categories` row deletes all its products
  (`prisma/schema.prisma:193`), a `categories` row deletes its photos (`:130`), an
  `artists` row deletes its portfolio items (`:172`). The confirmation states the
  child count and the undo path restores the children too (section 8.2).

---

## 7. Save pipeline

### 7.1 useSave

```ts
export type SaveTarget = { table: EditableTable; id?: string; field: string };
export type SaveOutcome = { ok: true } | { ok: false; status: number; error: string };

export function useSave(): {
  /** PATCH a single field. `prev` is kept for undo and for rollback on failure. */
  save(target: SaveTarget, next: unknown, prev: unknown): Promise<SaveOutcome>;
  /** POST a new row. Undo deletes it by the returned id. */
  create(table: EditableTable, data: Record<string, unknown>): Promise<SaveOutcome & { row?: any }>;
  /** DELETE a row. `snapshot` (row + cascaded children) is what undo re-creates. */
  remove(table: EditableTable, id: string, snapshot: RowSnapshot): Promise<SaveOutcome>;
  /** One transaction, one cache bust. */
  reorder(table: EditableTable, ids: string[], prevIds: string[]): Promise<SaveOutcome>;
  /** Number of writes still in flight. The toolbar shows it. */
  pending: number;
};
```

Rules:

- **One field per request.** The body is `{ id, <field>: value }` and nothing else.
  This is the mitigation for concurrent editing (section 9.4) and it keeps the
  slug-derivation hazard contained.
- **Optimistic.** The provider holds an overlay map keyed `table:id:field`. The
  primitive renders the overlay value if present, otherwise its prop. The screen
  updates on commit, before the request resolves.
- **Debounced commit, not per keystroke.** Commit fires on blur, on `Enter` for
  single-line, or after 800ms of no typing, whichever comes first. Consecutive commits
  to the same target coalesce: the in-flight request is not cancelled, but the next one
  is queued behind it so writes to one field never race each other.
- **`site_settings` sends no id.** The route upserts the singleton at `id: 1`
  (`app/api/admin/[table]/route.ts:299-306` for POST, `:322-330` for PATCH).
- **Refresh after settle.** `useRouter().refresh()` fires when the undo toast expires,
  or immediately for any `artists` / `categories` field, because those feed the Navbar
  through `app/(site)/layout.tsx:12-23` and the optimistic overlay only repaints the
  card, not the nav.

### 7.2 Undo semantics

One toast, one undo, eight seconds. After the toast expires the undo is gone; there is
no history stack and no `Cmd+Z` across edits. The toast is a single line plus an Undo
button, rendered by the same visual language as `app/admin/_components/Toast.tsx`.

| Action | Undo does | Fully reversible? |
|---|---|---|
| Edit a text or media field | PATCH the previous value back | Yes |
| Reorder | PATCH the previous id order in one transaction | Yes |
| Create a row | DELETE by the id the POST returned | Yes |
| Delete a leaf row | POST the snapshot **including its original id** | Yes. Every model is `String @id @default(uuid())`, so Prisma accepts an explicit id |
| Delete a parent row | POST the parent, then POST each cascaded child | Usually. See below |
| Edit a block | PATCH the previous whole `blocks` array | Yes, and it also reverts any other block edited in the same array since |

Cascading delete is the honest weak point. Before issuing the DELETE, `remove()` GETs
the children (`/api/admin/earring_products` filtered to the category, and so on) and
stores them in the snapshot. Undo re-creates the parent first, then the children. If
any child re-create fails, the toast becomes an error that names exactly which rows
were restored and which were not, and the owner is told to check `/admin`. Silently
half-restoring is worse than saying so.

Undo of an image edit does **not** delete the uploaded file from Supabase Storage. The
previous URL is restored; the orphan object stays in the bucket. Storage is cheap and
deleting is not reversible.

### 7.3 What happens on failure

A failed save does three things, in this order: revert the optimistic overlay so the
screen shows the truth, keep the text the owner typed in a retry buffer so their work
is not lost, and show a red toast carrying the **server's** message with a Retry
button. The API already produces good messages: `friendlyError()`
(`app/api/admin/[table]/route.ts:255-275`) turns a P2021/P2022 into "This database is
missing `<column>` ... apply supabase/schema.sql", and a P2002 slug collision into "A
category with that slug already exists."

Retry re-sends the same body. Three consecutive failures on the same target stop the
retry loop and the toast becomes "Could not save. Open /admin to check." with a link.

---

## 8. Security model

**8.1 The cookie is the only authority.** `admin=1`, httpOnly, sameSite lax, 7 days
(`app/api/admin/login/route.ts:26`). Client JavaScript cannot read it. Everything else
follows from that.

**8.2 `?edit=1` is a hint, never a grant.** Anyone can type it. It causes exactly one
thing to happen: a `GET /api/admin/me`. The response is computed server-side from the
cookie. A visitor gets `{ admin: false }`, the editor chunk is never imported, and no
editing affordance ever renders. There is no client-side flag that can be flipped in
devtools to gain edit powers, because the primitives are inert without the provider and
the provider is inside a chunk that is only fetched on the true branch. Even if an
attacker forced that chunk to load, every write still goes to the guarded API and gets
a 401.

**8.3 No new write surface.** The inline editor issues exactly the same requests the
`/admin` forms already issue: `POST/PATCH/DELETE /api/admin/[table]`,
`POST /api/admin/upload-url`. Every one of those calls `guard()`
(`app/api/admin/[table]/route.ts:139-142`) which 401s a missing or wrong cookie. The
one new endpoint is `GET /api/admin/me`, and its entire response body is
`{ admin: true }` or `{ admin: false }`. It must never echo the cookie value, the
password, or any row data, and it must set `Cache-Control: no-store` and
`export const dynamic = "force-dynamic"` so a CDN never caches one admin's answer for
everyone.

**8.4 Two server-side fixes that are security-adjacent.**

- **Slug clobber.** `normalizeBody` at `app/api/admin/[table]/route.ts:169` runs
  `if (table === "blog_posts" && !out.slug && typeof out.title === "string")
  out.slug = slugify(out.title)` on **PATCH as well as POST**. An inline title edit
  that sends `{ id, title }` therefore silently rewrites the post's slug and changes
  its URL, breaking every inbound link and the page the owner is standing on. The same
  pattern at `:165-167` affects `categories`, `artists` and `earring_categories` when
  `name` is sent without `slug`. Fix: skip slug derivation when `id` is present in the
  body. This is a bug today, independent of inline editing, and it becomes a
  data-destroying bug the moment field-level PATCHes exist.
- **Cap enforcement.** Character caps are UI-level only. A hand-crafted PATCH can put
  4,000 characters into `hero_title` and break the layout for everyone. Recommendation:
  import `lib/edit/fields.ts` into the route and clamp string values to the registry
  max before writing. This is a code change, not a schema change, and it means the
  registry is genuinely the single source of truth rather than a suggestion.

**8.5 What is deliberately not done.** No rate limiting (none exists today, and the
threat model is one owner with one password). `proxy.ts` is left alone: its matcher is
`/admin/:path*` and extending it to public routes would add per-request work to every
visitor without gaining anything, since the proxy cannot vary static HTML on a cookie
without destroying the cache.

**8.6 Session expiry mid-edit.** The cookie lasts 7 days. When a save comes back 401,
the toast reads "Your admin session expired. Sign in again to keep editing." with a
link to `/admin-login?next=<current path>?edit=1`, and the typed value stays in the
retry buffer so signing in and pressing Retry recovers it.

---

## 9. Error handling

**9.1 Network failure mid-edit.** `fetch` rejects or times out. The overlay reverts,
the typed value is held in the retry buffer, and the toast says "No connection. Your
change was not saved." with Retry. The editor stays focused on the field with the
typed text still in it. If the owner navigates away with a buffered failure
outstanding, a `beforeunload` handler warns. Multiple failures collapse into one toast
listing the count.

**9.2 Upload failure.** Two distinct failure points, and they need different messages.
If `POST /api/admin/upload-url` fails, no bytes have moved: "Could not start the
upload." If the direct `uploadToSignedUrl` PUT fails, the signed token may have been
consumed: the retry mints a **fresh** signed URL rather than reusing the old one. The
image slot shows an inline progress bar during upload and reverts to the previous
image on failure; the DB is only PATCHed after the upload resolves, so a failed upload
never leaves a broken URL in a column. Client-side guards before any upload starts:
reject non-matching MIME types, warn above 25 MB for images and above 200 MB for
videos.

**9.3 Over-limit paste.** Typing past the cap is refused at `beforeinput`. Paste is
different: the owner is usually pasting something they wrote elsewhere and silently
dropping half of it is hostile. Paste truncates to the cap, the counter flashes red,
and a toast says "Pasted text was 340 characters. Trimmed to 220." The value is not
saved until the owner commits, so they can fix it first. `Escape` still reverts to the
original.

**9.4 Concurrent edit from the other admin surface.** Two surfaces write to one
database with no version column, and adding one is a schema change. Accepted
behaviour: **last write wins, per field.** It is mitigated, not solved:

- Inline PATCHes carry one field, so two people editing different fields of the same
  row do not clobber each other. This is the main reason for the one-field rule.
- The `/admin` `EntityForm` sends the whole row, so a form save does overwrite
  concurrent inline edits to that row. Unavoidable without a schema change.
- After any successful write, `router.refresh()` pulls the server's version, so the
  inline surface converges on the truth within one round trip.
- The exception is `blocks`. The whole jsonb array is one value, so two people editing
  two different paragraphs of the same post **will** clobber each other wholesale. The
  block editor shows a persistent note saying so.

**9.5 Image that fails to load.** A broken URL (deleted storage object, bad paste,
Supabase outage) renders as a blank box today. In edit mode, `EditableImage` attaches
an `onError` handler and swaps in a "This image did not load" panel showing the stored
URL, a Replace button and a Remove button, so a broken reference is fixable rather
than invisible. This never renders for visitors; the visitor path has no error
handler and behaves exactly as it does now.

**9.6 Two failure modes specific to this codebase.**

- **"Missing row" and "slow database" are indistinguishable.**
  `withTimeout` (`lib/data.ts:100-121`) resolves to the fallback after 5 seconds, so
  `getLegalPage("terms")` returns `null` both when the row is absent and when the query
  timed out. Inline creation of a legal page must therefore never POST on the strength
  of a `null` render: it first does `GET /api/admin/legal_pages` and only POSTs when
  that returns an array with no matching slug. Otherwise a slow database produces a
  unique-constraint error on `slug`.
- **A malformed `blocks` write renders an empty page silently.** The pages do
  `Array.isArray(post.blocks) ? post.blocks : []`. `EditableBlocks` validates the array
  against the `Block` union from `lib/blocks.ts` before sending, and refuses to PATCH
  anything that does not typecheck.

---

## 10. Testing strategy

**There is no test framework in this repository.** `package.json` has no `test`
script and no test dependency: not Jest, not Vitest, not Playwright, not Testing
Library. Nothing in this section describes tests that exist. All of it is a
recommendation, and the effort is real.

### 10.1 What to add

- **Vitest + @testing-library/react + jsdom** for unit and component tests. Vitest is
  the low-friction choice here because the repo is already ESM + TypeScript with a
  Turbopack build, and Vitest needs no separate Babel config.
- **Playwright** for two end-to-end smoke flows. The repo has a `.playwright-mcp/`
  directory already, so the browser tooling is familiar, but Playwright is not a
  project dependency and would need to be added along with a `test:e2e` script.
- **Keep `npx tsc --noEmit` as the gate it already is.** The registry being a typed
  `Record` means a typo in a field key is a compile error, which catches a whole class
  of bug without any test at all.

### 10.2 What the first tests should assert

Ordered by value per hour of effort.

1. **Registry integrity** (pure, no DOM, cheapest and highest value). Every key
   matches `^[a-z_]+\.[a-z_0-9]+$` or is a `blocks.*` key. Every `text`, `textarea` and
   `url` entry has a `max` greater than zero. No duplicate keys. Every table prefix is
   a member of the API's `MODELS` map. And, crucially, that
   `app/admin/_components/forms.ts` and the registry agree on the label for every key
   they share, so the two surfaces cannot drift.
2. **The slug-clobber regression** (route-level, and it **fails today**). Write it
   first: PATCH `/api/admin/blog_posts` with `{ id, title: "New title" }` and assert
   `slug` is unchanged. Then fix `normalizeBody`. Same test for `categories` and
   `artists` with `{ id, name }`.
3. **The visitor path costs nothing.** Render `<EditableText>` with no provider and
   assert the output is exactly `<span class="...">text</span>`, that no effect ran,
   and that `fetch` was never called. This is the guarantee the whole design rests on
   and it is the one most likely to be broken by a careless refactor.
4. **Cap behaviour.** Typing 61 characters into a max-60 field yields 60 and fires no
   save. Pasting 340 characters into a max-220 field yields 220 and shows the trim
   toast.
5. **Undo round-trip.** `save()` with a stubbed 200 shows the toast; clicking Undo
   issues the inverse PATCH with the previous value. `save()` with a stubbed 400
   reverts the overlay and surfaces the server's `error` string verbatim.
6. **Placeholder rows are inert.** `EditableCollection` given `GUEST_ARTISTS` renders
   an "Add an artist" slot and never an editable handle carrying the id `"guest-1"`.
7. **Playwright smoke, anonymous.** Load `/` with no cookie. Assert zero requests to
   `/api/admin/me`, and that no chunk matching `editor` appears in the network log.
   Then load `/?edit=1` still anonymous and assert the same thing plus one 200 from
   `/api/admin/me` whose body is `{"admin":false}`.
8. **Playwright smoke, admin.** Log in, load `/?edit=1`, edit the hero title, assert
   the outgoing PATCH body is exactly `{"hero_title":"..."}` with no other keys, assert
   the toast, click Undo, assert the inverse PATCH.

Tests 1, 3, 4, 5 and 6 need no database. Tests 2, 7 and 8 need a running app and a
disposable database, which is why they come later.

---

## 11. Phase breakdown

### Phase 1: Foundation

Nothing on any page changes visually. At the end of this phase an admin can append
`?edit=1`, see the toolbar, and edit exactly one proof-of-concept field.

**New files**

- `app/api/admin/me/route.ts`: `GET`, reads `cookies()`, returns `{ admin: boolean }`,
  `dynamic = "force-dynamic"`, `Cache-Control: no-store`.
- `app/api/admin/[table]/reorder/route.ts`: `POST { ids: string[] }`, guarded, one
  `$transaction`, one `bust(table)`.
- `lib/edit/fields.ts`: the registry from section 5.
- `lib/edit/tables.ts`: `EditableTable` union, singleton set, cascade child map.
- `lib/edit/EditContext.tsx`: `EditProvider`, `useEditMode()`, `useEditActions()`,
  the overlay map.
- `lib/edit/useSave.ts`: save / create / remove / reorder, optimistic overlay, undo
  queue, retry buffer.
- `lib/edit/motion.ts`: `useEditSafeMotion()`.
- `components/edit/EditModeBoot.tsx`, `EditorRoot.tsx`, `EditToolbar.tsx`,
  `UndoToast.tsx`, `EditLink.tsx`.
- `components/edit/EditableText.tsx` + `EditableTextLive.tsx`.
- `components/edit/EditableImage.tsx` + `EditableImageLive.tsx`.
- `components/edit/EditableCollection.tsx` + `EditableCollectionLive.tsx` (render and
  add/delete only; drag lands in phase 3).

**Edited files**

- `app/(site)/layout.tsx`: mount `<EditModeBoot />` after `<WhatsAppFab />`. No
  `cookies()`, no change to `revalidate = 3600`.
- `app/api/admin/[table]/route.ts`: skip slug derivation when `id` is present
  (`:165-170`); coerce `earring_products.price_inr` and `reviews.rating` to Int in
  `normalizeBody`; clamp string fields to the registry max.
- `app/admin/_components/forms.ts` and the `SettingsSection` field lists in
  `app/admin/home/`, `piercing-content/`, `about/`, `site-wide/`: derive `label`,
  `help` and `maxLength` from `lib/edit/fields.ts`.
- `app/admin/_components/EntityForm.tsx`: apply `maxLength` from the registry.
- `lib/data.ts`: add `sort_order` to `Artist` (`:62`), `Category` (`:74`),
  `CategoryPhoto` (`:75`), `StudioPhoto` (`:76`), `PiercingPhoto` (`:77`),
  `PortfolioItem` (`:82`). Type-only.
- `app/globals.css`: edit-mode outline, handle and counter styles; pause the marquee
  under `html[data-edit-mode]`.

**Proof of concept:** `site_settings.hero_title` at `components/PageContent.tsx:74`.

### Phase 2: Home page, end to end

- `components/PageContent.tsx`: the big one. Roughly thirty nodes wrapped. Hero title,
  subtitle, description, image, video and poster; the two piercing card photos; artist
  name, role and photo; category name and photo; the Google review count; the review
  card fields; the CTA title and subtitle; and popover editors for the attribute-only
  values (`instagram` at `:433`, `aftercare_pdf` at `:521`, `whatsapp` via
  `whatsappHref` at `:65`). Replace the `GUEST_ARTISTS` (`:41-45`) and
  `PLACEHOLDER_REVIEWS` (`:47-51`) padding with `isPlaceholder`, so the fake ids
  `"guest-1"` and `"p-r-1"` never reach a PATCH. Same for the synthetic `"f-studio"` /
  `"f-0"` studio ids at `:145-146`. Apply `useEditSafeMotion` at `:102-107`, `:343`,
  `:350-353`, `:509-533`, `:547-548`.
- `components/Marquee.tsx`: suppress the edit provider inside the `aria-hidden` clone
  (`:26-27`) so handles are not duplicated.
- `components/ShortVideoCard.tsx`: pause the `IntersectionObserver` autoplay
  (`:20-32`) while edit mode is on.
- `components/VideoCarousel.tsx`: keep `CARD_WIDTH` (`:20`) authoritative; edit chrome
  must overlay, never widen the card, or scroll snapping desyncs.
- `components/VideoPlaceholderCard.tsx`: carry the "Add the first video" affordance,
  since the empty state renders this instead of the collection.
- Flag but do not fix: the home page has two different Instagram links, the hardcoded
  `"https://www.instagram.com/zenspace_tattoo/"` at `:179` and `settings.instagram` at
  `:433`. They can disagree.
- Fix while nearby: the `cta_title` default in `prisma/schema.prisma:18` still contains
  an em-dash and disagrees with the JSX fallback at `PageContent.tsx:553`; `cta_subtitle`
  disagrees too.

### Phase 3: Galleries: add, delete, drag-reorder

- `components/edit/EditableCollectionLive.tsx`: pointer-based drag with a keyboard
  fallback (`Space` to lift, arrows to move, `Space` to drop). Do not use
  framer-motion `Reorder`; it fights the existing `variants` + `whileInView` on every
  one of these grids.
- `lib/edit/useSave.ts`: wire `reorder()` to the new route.
- Call sites: `components/PageContent.tsx` (studio marquee `:141`, short videos `:175`),
  `components/AboutContent.tsx` (`:108`), `components/PiercingAudienceContent.tsx`
  (`:164`), `components/CategoryDetailContent.tsx` (`:64`),
  `components/ArtistProfileContent.tsx` (`:89`).
- `app/(site)/our-artist/[slug]/page.tsx:24`: stop collapsing portfolio rows to
  `string[]`; pass `{ id, photo, title, sort_order }`.
- `components/ArtistProfileContent.tsx`: change the `works` prop type accordingly.
- `app/(site)/category/[slug]/page.tsx:27` and `app/(site)/our-artist/page.tsx:10`:
  keep `sort_order` in the projections.
- Every empty-state branch listed in section 4.3 gains an edit-mode container.

### Phase 4: Inline creation and deletion

- New category, new artist, new review, new blog post, new studio photo, new earring
  product, new safety item, new piercing photo.
- Creation is a POST with the minimum viable row plus the collection's `scope`, then
  focus jumps to the first text field of the new card so the owner types straight into
  it. Slug derivation stays server-side and create-only.
- Blog creation sets `published: true` and `published_at: new Date()`, mirroring
  `app/admin/blog/BlogForm.tsx:39`. Without this the new post is invisible on the page
  it was created on, because `lib/data.ts:395` and `:409` only ever read
  `published: true`. Rendering drafts publicly is not an option; it would leak them into
  the static HTML.
- Legal page creation POSTs by slug when the row is absent, guarded by the
  timeout-versus-missing check from section 9.6, reusing the templates in
  `app/admin/legal/templates.ts`.
- Delete confirmations state the cascade count. Undo restores parent then children.

### Phase 5: Remaining pages

- `components/AboutContent.tsx`: title, heading, body, both photos, studio grid.
  Handle `FALLBACK_STUDIO_PHOTOS` (`:7-12`) and `DEFAULT_BODY` (`:14-15`) as fallbacks,
  not as values.
- `app/(site)/piercing/page.tsx`: fetch `getSiteSettings()` and wire the three orphan
  columns to `:14`, `:15`, `:29`. Tell the owner the other four strings stay hardcoded.
- `components/PiercingAudienceContent.tsx`: titles, intros, earring cards, gallery,
  and persistent slots for the WhatsApp and phone CTAs that currently vanish when the
  value is blank (`:190`, `:200`).
- `components/SafetyItems.tsx`: remove the `return null` early exit under edit mode.
- `app/(site)/piercing/earrings/[slug]/page.tsx`: name, description, cover, product
  grid. This is a genuine server component, so the primitives are the client boundary.
  Keep `dynamic = "force-static"`; nothing here may call `useSearchParams`.
- `components/ContactContent.tsx`: address (and its double life as the map query at
  `:163`), review count, reviews URL, WhatsApp and phone popovers. Do not touch the
  dead contact form at `:130-155`; it is `onSubmit={(e) => e.preventDefault()}` with no
  POST behind it.
- `components/CategoryContent.tsx`, `components/CategoryDetailContent.tsx`,
  `app/(site)/category/[slug]/page.tsx`: including deleting `FRIENDLY_DESCRIPTION`
  and passing `cat.description`.
- `components/OurArtistsContent.tsx`, `components/ArtistProfileContent.tsx`.
- `app/(site)/blog/page.tsx`, `app/(site)/blog/[slug]/page.tsx`,
  `app/(site)/privacy/page.tsx`, `app/(site)/terms/page.tsx`.
- `components/BlockRenderer.tsx`: needs a `"use client"` wrapper, since it is a server
  component today and is shared by all three of those routes.
- `components/Footer.tsx`: address, email (which renders twice, in the `mailto:` and
  as the link text, at `:14`), phone, and the three social URLs. The `|| "#"` fallbacks
  at `:39-41` need a visible "not set" state, otherwise the owner cannot tell which
  social links are configured.
- `components/Navbar.tsx`: **read-only.** Renaming a category from a hover dropdown is
  surprising, the real surface is `/category`, and the dropdown auto-close timer
  (`:35-38`) fights any affordance. Suppress the auto-close while edit mode is on so
  the owner can at least navigate.
- `components/edit/EditLink.tsx` applied across the layout so `?edit=1` survives
  navigation. Without it the owner drops out of edit mode on the first footer click.

---

## 12. Known limitations to state to the owner

This is the part the owner will push on. Under the no-schema-changes rule, a large
amount of visible copy has no column to write to and therefore cannot be made
editable. The honest list:

- **The entire Navbar.** The wordmark, the tagline, every nav label, the "View all"
  links, both empty states, and the "Locate us" link, which is hardcoded twice
  (`Navbar.tsx:139` and `:224`) and must be kept in sync by hand. Zero database-backed
  content.
- **Both footer link columns.** "Useful Links" (`Footer.tsx:21-24`) and "Quick Links"
  (`:30-33`) are eight literal `<Link>` elements. The "Follow Us" row is three fixed
  anchors: the three URLs are editable, the set is not, so no YouTube or X icon can be
  added.
- **Most of the home page's section headings and button labels.** "Book a
  consultation", "A place where we create your story", "Watch us at work", "Choose Your
  Piercing Experience", "For Little Stars", "For everyone", every trust chip, both
  "Book Now" and "Know More" pairs, the four trust-strip claims including the "Trusted
  by 10K+ Clients" number, "Meet our artists", "Our Categories", "The Process" and all
  four process cards, and "Book an appointment".
- **The six piercing trust badges** (`PiercingAudienceContent.tsx:26-53`) pair a string
  with a lucide icon component, so an item cannot be created from the database without
  also choosing an icon.
- **The prefilled WhatsApp messages** (`WA_MESSAGE`, `PiercingAudienceContent.tsx:21-24`
  and the home page equivalent) are real customer-facing copy that lives inside a URL.
- **Alt text everywhere.** There is no `alt` column on any table. Alt text is derived
  from the name or caption, so editing a caption silently changes the accessibility
  text. This is a genuine accessibility gap and the only fix is a schema change.
- **Page titles.** Every `metadata` export is static, and
  `app/(site)/piercing/earrings/[slug]/page.tsx` exports none at all, so those product
  pages inherit the root title. Only `/blog/[slug]` derives its title from content.
  Editing a legal page title inline will not change the browser tab.
- **The `/piercing` landing page keeps four hardcoded strings** even after the three
  orphan columns are wired: both card h2s, the adults blurb, and the two "Explore"
  labels.

---

## 13. Open questions and risks

**OQ-1. Does the owner want the `/admin` forms to shrink?** The design keeps both
surfaces at full strength. Once inline editing works, the per-field form screens become
mostly redundant for content, and their remaining unique value is the admin-only fields
(slugs, audience enums, publish state, `portfolio_url`, `portfolio_items.title`). A
future project could reduce them to those. Not this one.

**OQ-2. What happens to `earring_options`?** A whole admin section
(`app/admin/piercing-content/page.tsx:30-48`) writes to a table nothing renders. Either
delete the admin section or delete the table. Both are outside this project, but the
owner should decide, because right now data entered there disappears into nothing.

**OQ-3. Should `/blog` become manually orderable?** Today `sort_order` is only a
tiebreaker (`lib/data.ts:396`). Making drag-reorder work means changing the getter's
`orderBy`, which changes the public ordering of the blog for everyone. Needs sign-off.

**OQ-4. Are the caps right?** This table is the deliverable the owner reviews. The
tightest ones are the ones most likely to annoy: `categories.name` at 24,
`artists.role` at 24, `earring_categories.name` at 28. Each was derived from a real
rendered width, but the owner may prefer a slightly broken layout to a refused
keystroke in a specific place.

**OQ-5. Should service form modals be editable inline?** The three
`<ServiceFormModal>` instances (`PageContent.tsx:539-543`) render real database content
(`service_forms.title`, `.intro`, and `service_form_fields` rows) that is only visible
after a process card is clicked. Currently out of scope; edited at
`/admin/service-forms`.

**R-1. Client bundle growth.** Every editable node adds a client component boundary.
Most pages are already `"use client"`, but the earrings detail page and
`BlockRenderer` are not. Measure the `/piercing/earrings/[slug]` and `/blog/[slug]`
bundle before and after; if the growth is material, consider a server-side shell that
only becomes a client component when a build flag is on.

**R-2. The static guarantee is fragile.** One careless `cookies()`, `headers()` or
`useSearchParams()` added to a `(site)` page or layout silently converts the whole
route group to dynamic rendering and nobody notices until the database bill arrives.
Recommend a build-time check, or at minimum a comment block at the top of
`app/(site)/layout.tsx` explaining why. Playwright test 7 in section 10.2 is the
regression net.

**R-3. contentEditable in Safari inside a transform.** Caret and selection rectangles
are mis-placed inside an element with an active CSS transform. `useEditSafeMotion`
removes the transforms in edit mode, but framer-motion may leave a residual
`transform: none` versus a matrix depending on how the animation settles. Test on real
Safari, on iPad in particular, since that is a plausible device for the owner.

**R-4. Reorder plus revalidation is a thundering herd.** Even with the batched reorder
route, one `bust("categories")` fires `revalidatePath("/", "layout")` plus two more
paths. A burst of edits during a session means repeated full-layout revalidation.
Acceptable for one editor; worth watching in the Vercel logs.

**R-5. Cascading delete undo can half-fail.** Documented in section 7.2 and surfaced
honestly in the UI, but it remains the one operation that can leave the database in a
state the owner did not ask for.

**R-6. No test framework means every one of these guarantees is currently unverified.**
The design is defensible on paper. Section 10 is not optional garnish; without at least
tests 1 through 5, the shell-and-live split will regress within a few features and
nobody will notice until a visitor's bundle contains the editor.
