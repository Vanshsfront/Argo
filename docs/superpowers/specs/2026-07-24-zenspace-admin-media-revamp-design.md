# Zenspace — Admin & Media Revamp (design)

**Date:** 2026-07-24
**Branch:** `site-revamp`
**App:** `app/` (Next.js 16 App Router, Tailwind 4, Supabase Postgres + Storage + RLS, Prisma)

## Goal

Fix a batch of admin/media issues reported by the studio and make the admin panel
map cleanly to the pages it controls. Nine reported items collapse into five
themes once the root causes are traced:

1. Footer "Quick Links" (Terms, Privacy, Blog) 404 — the pages don't exist and
   nothing is admin-editable.
2. Bulk upload for kids vs. adult piercing photos.
3. "Change photo: photo1" — the About page **Photo 1** won't update.
4. "A picture we couldn't change" — About Photo 1, the Studio strip, and the two
   homepage piercing cards.
5. Admin panel should map each image to the exact page/section it appears on.
6. Photos get mixed up between pages.
7. Kids and adult piercing must be separate.
8. Videos won't upload.
9. Hero "Instagram video" doesn't play.

## Root-cause analysis

**One bug explains #3, #4 (About/Studio), and #8.** Every uploader in the admin
(`ImageUpload`, `FileUpload`, `MultiImageUpload`, and the `SettingsSection`
image fields) streams the whole file through the serverless route
`POST /api/admin/upload`, which buffers it in memory and forwards it to Supabase
Storage. On Vercel, a serverless function request body is capped at **~4.5 MB**.

- Small web images pass → most fields "work".
- A high-res phone photo (5–12 MB) fails → About Photo 1 and Studio strip "won't
  change".
- Any real video fails → "videos won't upload".

The fix is architectural: stop proxying bytes through the function. Mint a
**signed upload URL** server-side and have the browser upload the file
**directly to Supabase Storage**, which has no 4.5 MB cap.

**#6/#7 confirmed:** `piercing_photos` is a single flat table with no `audience`
column. Both `/piercing/kids` and `/piercing/adults` call the same
`getPiercingPhotos()` with no filter, so every photo shows on both pages.
(Earrings and safety items already have an `audience` column and filter
correctly — piercing photos are the outlier.)

**#4 (homepage cards):** the two cards in the homepage "Choose Your Piercing
Experience" section hard-code `"/assets/photos/tattoo-7.jpeg"` (kids) and
`"/assets/photos/tattoo-4.jpeg"` (adults) in `components/PageContent.tsx`
(lines ~213 and ~269). No admin field controls them.

**#9:** the hero renders `settings.hero_image` via `next/image` — a static
image. There is no video support. Decision (confirmed with the studio): support
an **uploaded video** that autoplays muted/looping in the hero, falling back to
the image when no video is set. (Not an Instagram embed.)

**#1:** `Footer.tsx` already links to `/terms`, `/privacy`, `/blog`, but no such
routes exist. Confirmed scope: a **rich multi-section blog** (block editor) plus
admin-editable **Terms** and **Privacy** pages.

## Architecture decisions

### A. Signed direct-to-Supabase uploads (foundation)

New guarded route `POST /api/admin/upload-url`:

- Auth: same `admin` cookie guard as the other admin routes.
- Body: `{ filename, contentType }`.
- Builds a unique object path (`${Date.now()}-${safeName}`), calls
  `serviceClient.storage.from("media").createSignedUploadUrl(path)`, and returns
  `{ path, token, publicUrl }` (public URL from `getPublicUrl(path)`).

Client uploaders switch to the browser Supabase client
(`lib/supabase/client.ts`) and call
`supabase.storage.from("media").uploadToSignedUrl(path, token, file)`. The
signed token authorizes the upload to that exact path, so **no new storage RLS
insert policy is needed** — the existing public-read policy is unchanged.

A shared helper `lib/uploadMedia.ts` (`uploadMedia(file): Promise<string>`)
encapsulates: request a signed URL → `uploadToSignedUrl` → return `publicUrl`.
`ImageUpload`, `FileUpload`, and `MultiImageUpload` all call it, replacing their
direct `fetch("/api/admin/upload")` calls. Progress/error UI stays as-is.

The old `POST /api/admin/upload` route is kept as a fallback (harmless, small
files) or removed once all callers are migrated — implementation plan will pick
one; default is **remove after migration** to avoid two code paths.

Storage config: raise the `media` bucket file-size limit so large photos and
videos are accepted:

```sql
update storage.buckets set file_size_limit = 209715200 where id = 'media'; -- 200 MB
```

> Note: Supabase also enforces a **project-global** upload size limit
> (default 50 MB) in Dashboard → Storage → Settings. The studio/owner must raise
> that too for videos larger than 50 MB. This is a dashboard action, documented
> in the plan, not something code can change.

### B. Hero video (#9)

- Add `hero_video` (text URL) to `site_settings`.
- In `PageContent` hero: if `settings.hero_video` is set, render a `<video>`
  (`autoPlay muted loop playsInline`, `poster={hero_image}`, `object-cover`);
  else keep the existing `<Image>`. Same rounded container.
- Admin: add a **video** upload field to the Home hero section.

### C. Homepage piercing-card images (#4)

- Add `home_piercing_kids_image` and `home_piercing_adults_image` to
  `site_settings`.
- `PageContent` uses `settings.home_piercing_kids_image || "/assets/photos/tattoo-7.jpeg"`
  and the adults equivalent, so current visuals are preserved as fallbacks.
- Admin: image fields in the Home section labeled by their on-page location.

### D. Piercing audience split (#6/#7) + audience bulk upload (#2)

- Add `audience` (`kids` | `adults`) to `piercing_photos`. Existing rows: default
  all to `adults` in the migration (studio can re-tag; safest non-destructive
  default), and note this in the plan so the owner knows to review.
- `lib/data.ts`: `getPiercingPhotos(audience)` filters by audience (mirrors the
  `getSafetyItems`/`getEarringCategories` pattern). Kids/adults pages pass their
  own audience.
- Admin: the piercing gallery screen splits into **two** clearly-labeled
  sections — "Kids gallery" and "Adults gallery" — each with its own
  `MultiImageUpload` (bulk) that stamps `audience` via `extraFields`, and its own
  filtered `CrudList`. `MultiImageUpload`/`InlinePhotoLibrary` already accept
  `extraFields`; the CrudList list is filtered client-side by `audience` (the
  generic list endpoint returns all rows).
- API/data plumbing: `piercing_photos` already routes through the generic
  `[table]` API; add `audience` to its search fields and ensure `bust()` still
  revalidates the kids/adults paths (it already revalidates
  `/piercing/kids` and `/piercing/adults`).

### E. Admin information architecture (#5)

Reorganize `AdminShell` `NAV_GROUPS` to be **page-first**, and relabel every
image field with its exact on-page location. Target structure:

- **Home page** → Hero (text + image + **video**) · "Create your story" strip
  (studio photos) · "Watch us at work" (short videos) · **Piercing-experience
  cards** (kids image + adults image) · Closing CTA
- **Piercing** → Kids & Adults content · **Kids gallery** · **Adults gallery** ·
  Earrings · Safety items
- **About page** → title / heading / body · Photo 1 · Photo 2
- **Blog** → posts (block editor)
- **Legal** → Terms · Privacy
- **Work & people** → Artists · Categories
- **Reviews** → Reviews · Custom requests
- **Booking forms** → Forms · Submissions
- **Site-wide** → contact · social · Google reviews · admin password

Field labels state the destination, e.g. *"Home → 'A place where we create your
story' strip"*, *"Homepage piercing card — Kids (Little Stars)"*. This is
labeling + grouping; no data moves.

### F. Blog (#1) — rich multi-section

**Model `blog_posts`:**

| column | type | notes |
|---|---|---|
| id | uuid | pk |
| slug | text | unique, auto-derived from title |
| title | text | required |
| excerpt | text | short summary for the list card |
| cover_image | text | signed-upload URL |
| blocks | Json | ordered array of blocks |
| published | boolean | default false |
| published_at | timestamptz | nullable |
| sort_order | int | default 0 |

**Block shape** (`blocks` JSON): ordered array of
`{ type: "heading" | "paragraph" | "image", ... }`:
- `heading`: `{ type, level: "h2" | "h3", text }`
- `paragraph`: `{ type, text }`
- `image`: `{ type, url, caption? }`

(Quote/embed blocks are **out of scope** — YAGNI.)

**Admin:** a dedicated editor (the generic `CrudList` can't build ordered
blocks):
- `/admin/blog` — list of posts (title, published badge, edit/delete, reorder).
- `/admin/blog/new` and `/admin/blog/[id]` — editor with title, slug (auto),
  excerpt, cover image (signed upload), published toggle, published_at, and an
  ordered **BlockEditor** (add heading/paragraph/image, move up/down, delete,
  per-block fields; image blocks use `uploadMedia`).
- Saves via the generic `POST/PATCH /api/admin/blog_posts`. The route already
  passes non-string values (the `blocks` array) through untouched; extend
  `normalizeBody` to coerce `published` (string→bool) and `published_at`, and
  extend slug auto-derive to include `blog_posts`.

**Public:**
- `/blog` — grid of **published** posts (cover, title, excerpt, date), newest
  first. `getBlogPosts()` in `lib/data.ts` (cached, `published: true`).
- `/blog/[slug]` — renders cover + title + date + blocks via a shared
  `BlockRenderer`. 404 for unknown/unpublished slugs.

**Seed:** 1–2 dummy published posts in the migration/seed.

### G. Legal pages (#1) — Terms & Privacy

Reuse the same block editor/renderer for consistency (confirmed default).

**Model `legal_pages`:** `id uuid`, `slug text unique` (`terms` | `privacy`),
`title text`, `blocks Json`, `updated_at`. Seed two rows with dummy legal copy.

- Admin: **Legal** section lists the two pages; each opens the shared
  **ContentEditor** (title + BlockEditor). Edits via
  `PATCH /api/admin/legal_pages`.
- Public: `/terms` and `/privacy` fetch by slug (cached) and render title +
  blocks with `BlockRenderer`. Fallback to seeded copy if the row is missing.

**Shared components** (used by blog and legal):
- `BlockEditor` (admin) — edits an ordered `blocks` array.
- `BlockRenderer` (public) — renders `blocks` to styled markup.

## Data model changes (summary)

`site_settings` — add: `hero_video`, `home_piercing_kids_image`,
`home_piercing_adults_image`.

`piercing_photos` — add: `audience` (`kids` | `adults`, default `adults`).

New tables: `blog_posts`, `legal_pages`.

Storage: raise `media` bucket `file_size_limit` to 200 MB.

**Migrations & RLS:** add a Prisma migration for the columns/tables (the project
uses `prisma migrate`). Add matching RLS **public-read** policies for
`blog_posts` and `legal_pages` and the bucket size bump in
`supabase/schema.sql`, following the existing `public read <table>` pattern, so
the anon key can read published content. Writes continue to go through the
service-role connection.

**API wiring:** register `blog_posts` and `legal_pages` in the generic admin
API — `[table]/route.ts` (`TABLE_TAGS`, `MODELS`, `searchFilter`,
`normalizeBody` coercions, `bust()` path revalidation for `/blog`, `/blog/[slug]`,
`/terms`, `/privacy`) and `[table]/[id]/route.ts` (`MODELS`). Add cache tags to
`lib/data.ts` `TAGS`.

## Delivery phases

1. **Upload fix** — `/api/admin/upload-url`, `lib/uploadMedia.ts`, migrate the 3
   uploaders, bump bucket limit. Unblocks #3, #4 (About/Studio), #8.
2. **Hero video (#9)** + homepage piercing-card images (#4) — settings columns,
   `PageContent`, admin fields.
3. **Piercing audience split (#6/#7)** + audience bulk upload (#2) — `audience`
   column, `getPiercingPhotos(audience)`, split admin gallery, kids/adults pages.
4. **Admin IA relabel/reorg (#5)** — `AdminShell` nav + field labels.
5. **Blog + Legal (#1)** — models, generic-API wiring, `BlockEditor`/
   `BlockRenderer`, admin editors, public pages, seed, footer links verified.

Phases 1–4 are independently shippable; phase 5 is the largest and can be its
own implementation pass.

## Testing / verification

- **Upload fix:** upload a >5 MB image and a >10 MB video in admin; confirm both
  save and render on the public page. Confirm About Photo 1 and a Studio photo
  now update.
- **Hero video:** set a hero video; confirm it autoplays muted/loops and falls
  back to the image when cleared.
- **Piercing split:** tag photos kids vs adults; confirm each page shows only its
  own set and none leak across.
- **Blog/legal:** create a draft + a published post; confirm only published
  appears on `/blog`; confirm `/blog/[slug]`, `/terms`, `/privacy` render blocks;
  confirm footer links resolve (no 404).
- **Build:** `npm run build` (runs `prisma generate` + `next build`) passes.
- Manual admin walkthrough of the reorganized sidebar to confirm each field's
  label matches where the media appears.

## Out of scope

- Rich text (bold/italic/links) *inside* a paragraph block — blocks are
  plain-text paragraphs + headings + images only.
- Quote/video/embed block types.
- Migrating existing piercing photos automatically to the "correct" audience
  (they default to `adults`; the studio re-tags).
- Changing the Supabase project-global storage limit (dashboard action, noted
  for the owner).
- Reworking earrings/safety admin (already audience-correct).
