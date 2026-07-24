# Zenspace Admin & Media Revamp — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix the 9 reported admin/media issues and make the admin panel map cleanly to the pages it controls.

**Architecture:** The foundation is a switch from proxying upload bytes through a 4.5 MB-capped serverless route to **signed direct-to-Supabase uploads** (fixes large photos + videos in one shot). On top of that: hero video support, a per-audience piercing photo split, page-first admin navigation, and new Blog + Terms + Privacy pages driven by a shared block editor/renderer.

**Tech Stack:** Next.js 16 (App Router, Turbopack), React 19, Tailwind 4, Supabase (Postgres + Storage + RLS), Prisma 7, `@supabase/ssr`, lucide-react, framer-motion.

## Global Constraints

- **Working directory for all paths below:** `app/` (the nested Next.js repo). Repo-root paths (docs) are called out explicitly.
- **This is Next.js 16** — `params` in pages and route handlers is a `Promise` and must be `await`ed (see existing `app/api/admin/[table]/route.ts`). Read `node_modules/next/dist/docs/` before using unfamiliar APIs (per `AGENTS.md`).
- **No unit-test harness exists.** Per-task verification = `npx tsc --noEmit` and/or `npm run build`, plus the explicit manual browser check in each task. Never invent a test runner.
- **All admin routes are guarded** by the `admin` cookie (`c.get("admin")?.value === "1"`). Every new admin API path must keep that guard.
- **Uploads** must go through the new `uploadMedia()` helper — never re-introduce `fetch("/api/admin/upload")` in new code.
- **Public reads** use the anon Supabase key with RLS `using (true)` policies; **writes** go through the service-role Prisma connection. Any new public-readable table needs a `public read <table>` RLS policy.
- **Commit** after each task with the message shown. Do not push unless asked.
- Supabase media host is already whitelisted in `next.config.ts` `images.remotePatterns`; block/cover images live in the same `media` bucket, so `next/image` works for them.

---

## Phase 1 — Upload fix (unblocks #3, #4 About/Studio, #8)

### Task 1: Database schema, migration, RLS & bucket limit

Adds every new column/table up front so later tasks just consume them. Nothing here depends on the upload work.

**Files:**
- Modify: `prisma/schema.prisma`
- Create: `prisma/migrations/20260724000000_admin_media_revamp/migration.sql`
- Modify: `supabase/schema.sql` (repo bootstrap SQL — keep it in sync)
- Create: `lib/blocks.ts`

**Interfaces:**
- Produces: `site_settings.hero_video`, `site_settings.home_piercing_kids_image`, `site_settings.home_piercing_adults_image`; `piercing_photos.audience`; tables `blog_posts`, `legal_pages`; TS type `Block` from `lib/blocks.ts`.

- [ ] **Step 1: Add the `Block` type** — Create `lib/blocks.ts`:

```ts
export type Block =
  | { type: "heading"; level: "h2" | "h3"; text: string }
  | { type: "paragraph"; text: string }
  | { type: "image"; url: string; caption?: string };
```

- [ ] **Step 2: Edit `prisma/schema.prisma`** — In `model SiteSettings`, add three columns after `hero_image`:

```prisma
  hero_image          String?
  hero_video          String?
  home_piercing_kids_image   String?
  home_piercing_adults_image String?
```

In `model PiercingPhoto`, add `audience`:

```prisma
model PiercingPhoto {
  id         String  @id @default(uuid()) @db.Uuid
  photo      String
  caption    String?
  audience   String  @default("adults")
  sort_order Int?    @default(0)

  @@map("piercing_photos")
}
```

At the end of the file, add two models:

```prisma
model BlogPost {
  id           String    @id @default(uuid()) @db.Uuid
  slug         String    @unique
  title        String
  excerpt      String?
  cover_image  String?
  blocks       Json      @default("[]")
  published    Boolean   @default(false)
  published_at DateTime? @db.Timestamptz(6)
  sort_order   Int?      @default(0)
  created_at   DateTime? @default(now()) @db.Timestamptz(6)

  @@map("blog_posts")
}

model LegalPage {
  id         String    @id @default(uuid()) @db.Uuid
  slug       String    @unique // "terms" | "privacy"
  title      String
  blocks     Json      @default("[]")
  updated_at DateTime? @default(now()) @db.Timestamptz(6)

  @@map("legal_pages")
}
```

- [ ] **Step 3: Write the migration SQL** — Create `prisma/migrations/20260724000000_admin_media_revamp/migration.sql`:

```sql
-- site_settings: hero video + homepage piercing card images
ALTER TABLE "public"."site_settings" ADD COLUMN IF NOT EXISTS "hero_video" TEXT;
ALTER TABLE "public"."site_settings" ADD COLUMN IF NOT EXISTS "home_piercing_kids_image" TEXT;
ALTER TABLE "public"."site_settings" ADD COLUMN IF NOT EXISTS "home_piercing_adults_image" TEXT;

-- piercing_photos: audience split (existing rows default to adults; re-tag in admin)
ALTER TABLE "public"."piercing_photos" ADD COLUMN IF NOT EXISTS "audience" TEXT NOT NULL DEFAULT 'adults';

-- blog_posts
CREATE TABLE IF NOT EXISTS "public"."blog_posts" (
  "id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "slug" TEXT NOT NULL,
  "title" TEXT NOT NULL,
  "excerpt" TEXT,
  "cover_image" TEXT,
  "blocks" JSONB NOT NULL DEFAULT '[]'::jsonb,
  "published" BOOLEAN NOT NULL DEFAULT false,
  "published_at" TIMESTAMPTZ(6),
  "sort_order" INTEGER DEFAULT 0,
  "created_at" TIMESTAMPTZ(6) DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT "blog_posts_pkey" PRIMARY KEY ("id")
);
CREATE UNIQUE INDEX IF NOT EXISTS "blog_posts_slug_key" ON "public"."blog_posts"("slug");

-- legal_pages
CREATE TABLE IF NOT EXISTS "public"."legal_pages" (
  "id" UUID NOT NULL DEFAULT gen_random_uuid(),
  "slug" TEXT NOT NULL,
  "title" TEXT NOT NULL,
  "blocks" JSONB NOT NULL DEFAULT '[]'::jsonb,
  "updated_at" TIMESTAMPTZ(6) DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT "legal_pages_pkey" PRIMARY KEY ("id")
);
CREATE UNIQUE INDEX IF NOT EXISTS "legal_pages_slug_key" ON "public"."legal_pages"("slug");
```

- [ ] **Step 4: Update `supabase/schema.sql`** — Append a new section before the storage bucket block (so a fresh bootstrap includes RLS, seeds, and the bucket limit). Add:

```sql
-- ─── admin & media revamp (2026-07-24) ────────────────────────────
alter table site_settings add column if not exists hero_video text;
alter table site_settings add column if not exists home_piercing_kids_image text;
alter table site_settings add column if not exists home_piercing_adults_image text;
alter table piercing_photos add column if not exists audience text not null default 'adults';

create table if not exists blog_posts (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  title text not null,
  excerpt text,
  cover_image text,
  blocks jsonb not null default '[]'::jsonb,
  published boolean not null default false,
  published_at timestamptz,
  sort_order int default 0,
  created_at timestamptz default now()
);

create table if not exists legal_pages (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  title text not null,
  blocks jsonb not null default '[]'::jsonb,
  updated_at timestamptz default now()
);

alter table blog_posts  enable row level security;
alter table legal_pages enable row level security;
do $$ begin
  create policy "public read blog_posts"  on blog_posts  for select using (true);
  create policy "public read legal_pages" on legal_pages for select using (true);
exception when duplicate_object then null; end $$;

-- Seed two dummy published blog posts + the two legal pages.
insert into blog_posts (slug, title, excerpt, published, published_at, sort_order, blocks) values
  ('welcome-to-zenspace', 'Welcome to Zenspace', 'A quick look at how we approach custom tattoo and piercing work.', true, now(), 1,
   '[{"type":"heading","level":"h2","text":"Our approach"},{"type":"paragraph","text":"At Zenspace we treat every piece as a collaboration. This is placeholder copy you can edit from the admin panel."},{"type":"paragraph","text":"Add headings, paragraphs and images to build out each post."}]'::jsonb),
  ('aftercare-basics', 'Piercing aftercare basics', 'Simple, studio-tested steps to heal cleanly.', true, now(), 2,
   '[{"type":"heading","level":"h2","text":"The first two weeks"},{"type":"paragraph","text":"Placeholder aftercare guidance. Edit this from the admin panel."}]'::jsonb)
on conflict (slug) do nothing;

insert into legal_pages (slug, title, blocks) values
  ('terms', 'Terms & Conditions',
   '[{"type":"paragraph","text":"These are placeholder Terms & Conditions. Replace this text from the admin panel."}]'::jsonb),
  ('privacy', 'Privacy Policy',
   '[{"type":"paragraph","text":"This is a placeholder Privacy Policy. Replace this text from the admin panel."}]'::jsonb)
on conflict (slug) do nothing;

-- Raise the media bucket file size limit to 200 MB for large photos + videos.
update storage.buckets set file_size_limit = 209715200 where id = 'media';
```

- [ ] **Step 5: Apply the SQL to Supabase** — Open the Supabase SQL editor for the project (dashboard URL in `README.md`) and run the two new `supabase/schema.sql` sections (the revamp block + confirm the bucket update). This creates the columns/tables/policies/seeds on the live DB. **Also (owner action):** in Dashboard → Storage → Settings, ensure the global upload size limit is ≥ the largest video you expect (default is 50 MB).

- [ ] **Step 6: Regenerate the Prisma client** — Run: `npx prisma generate`
Expected: "Generated Prisma Client" with no errors; `BlogPost`, `LegalPage` now available on the client.

- [ ] **Step 7: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS (no new errors).

- [ ] **Step 8: Commit**

```bash
git add prisma/schema.prisma prisma/migrations/20260724000000_admin_media_revamp lib/blocks.ts supabase/schema.sql
git commit -m "feat(db): add hero_video, piercing audience, blog_posts, legal_pages"
```

---

### Task 2: Signed-upload route + `uploadMedia` helper

**Files:**
- Create: `app/api/admin/upload-url/route.ts`
- Create: `lib/uploadMedia.ts`

**Interfaces:**
- Consumes: `createServiceClient` from `lib/supabase/server.ts`; `createClient` from `lib/supabase/client.ts`.
- Produces: `POST /api/admin/upload-url` → `{ path, token, publicUrl }`; `uploadMedia(file: File): Promise<string>` (returns the public URL).

- [ ] **Step 1: Create the signed-URL route** — `app/api/admin/upload-url/route.ts`:

```ts
import { NextResponse } from "next/server";
import { cookies } from "next/headers";
import { createServiceClient } from "@/lib/supabase/server";

// Mints a short-lived signed upload URL so the browser can PUT the file
// straight to Supabase Storage — bypassing the ~4.5MB serverless body limit
// that broke large photo + video uploads.
export async function POST(req: Request) {
  const c = await cookies();
  if (c.get("admin")?.value !== "1") {
    return NextResponse.json({ error: "unauthorized" }, { status: 401 });
  }
  const { filename } = await req.json().catch(() => ({}));
  if (!filename || typeof filename !== "string") {
    return NextResponse.json({ error: "filename required" }, { status: 400 });
  }
  const safe = filename.replace(/[^a-zA-Z0-9.\-_]/g, "_");
  const path = `${Date.now()}-${safe}`;
  const sb = createServiceClient();
  const { data, error } = await sb.storage.from("media").createSignedUploadUrl(path);
  if (error || !data) {
    return NextResponse.json({ error: error?.message || "could not sign upload" }, { status: 500 });
  }
  const { data: pub } = sb.storage.from("media").getPublicUrl(path);
  return NextResponse.json({ path: data.path, token: data.token, publicUrl: pub.publicUrl });
}
```

- [ ] **Step 2: Create the client helper** — `lib/uploadMedia.ts`:

```ts
import { createClient } from "@/lib/supabase/client";

/**
 * Uploads a file directly to Supabase Storage via a server-signed URL and
 * returns its public URL. Used by every admin uploader so large photos and
 * videos no longer hit the serverless request-body cap.
 */
export async function uploadMedia(file: File): Promise<string> {
  const r = await fetch("/api/admin/upload-url", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ filename: file.name }),
  });
  const j = await r.json().catch(() => ({}));
  if (!r.ok || !j.token || !j.path) {
    throw new Error(j.error || "Could not start upload");
  }
  const supabase = createClient();
  const { error } = await supabase.storage
    .from("media")
    .uploadToSignedUrl(j.path, j.token, file, { contentType: file.type || undefined });
  if (error) throw new Error(error.message);
  return j.publicUrl as string;
}
```

- [ ] **Step 3: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 4: Commit**

```bash
git add app/api/admin/upload-url/route.ts lib/uploadMedia.ts
git commit -m "feat(upload): signed direct-to-Supabase upload route + helper"
```

---

### Task 3: Migrate the three uploaders to `uploadMedia`

**Files:**
- Modify: `app/admin/ImageUpload.tsx`
- Modify: `app/admin/_components/FileUpload.tsx`
- Modify: `app/admin/_components/MultiImageUpload.tsx`
- Delete: `app/api/admin/upload/route.ts`

**Interfaces:**
- Consumes: `uploadMedia` from `lib/uploadMedia.ts`.

- [ ] **Step 1: Update `ImageUpload.tsx`** — Replace the `upload` function body. New file:

```tsx
"use client";
import { useState } from "react";
import { uploadMedia } from "@/lib/uploadMedia";

export function ImageUpload({ value, onChange }: { value?: string | null; onChange: (url: string) => void }) {
  const [busy, setBusy] = useState(false);
  async function upload(e: React.ChangeEvent<HTMLInputElement>) {
    const f = e.target.files?.[0];
    if (!f) return;
    setBusy(true);
    try {
      const url = await uploadMedia(f);
      onChange(url);
    } catch (err: any) {
      alert(err?.message || "Upload failed");
    } finally {
      setBusy(false);
    }
  }
  return (
    <div className="flex items-center gap-3">
      {value && <img src={value} alt="" className="w-16 h-16 rounded object-cover" />}
      <label className="px-3 py-2 bg-stone-200 rounded cursor-pointer text-sm">
        {busy ? "Uploading…" : "Upload"}
        <input type="file" accept="image/*" onChange={upload} className="hidden" />
      </label>
      {value && <button type="button" onClick={() => onChange("")} className="text-xs text-red-600">Remove</button>}
    </div>
  );
}
```

- [ ] **Step 2: Update `FileUpload.tsx`** — Replace the `upload` function to use `uploadMedia`. Change the imports and the function:

Replace `import { useState } from "react";` with:

```tsx
import { useState } from "react";
import { uploadMedia } from "@/lib/uploadMedia";
```

Replace the `async function upload(...)` body with:

```tsx
  async function upload(e: React.ChangeEvent<HTMLInputElement>) {
    const f = e.target.files?.[0];
    if (!f) return;
    setBusy(true);
    try {
      const url = await uploadMedia(f);
      onChange(url);
    } catch (err: any) {
      alert(err?.message || "Upload failed");
    } finally {
      setBusy(false);
    }
  }
```

- [ ] **Step 3: Update `MultiImageUpload.tsx`** — In `startUploads`, replace the fetch-to-`/api/admin/upload` block. Change the top import line `import { useDropzone } from "react-dropzone";` region to also import the helper:

```tsx
import { useDropzone } from "react-dropzone";
import { uploadMedia } from "@/lib/uploadMedia";
```

Replace these lines inside the `queued.map` callback:

```tsx
          const fd = new FormData();
          fd.append("file", state.file);
          const r = await fetch("/api/admin/upload", { method: "POST", body: fd });
          const j = await r.json();
          if (!r.ok || !j.url) throw new Error(j.error || "Upload failed");

          // Insert the row in the target table.
          const create = await fetch(`/api/admin/${table}`, {
            method: "POST",
            body: JSON.stringify({ ...(extraFields || {}), [photoField]: j.url }),
          });
```

with:

```tsx
          const url = await uploadMedia(state.file);

          // Insert the row in the target table.
          const create = await fetch(`/api/admin/${table}`, {
            method: "POST",
            body: JSON.stringify({ ...(extraFields || {}), [photoField]: url }),
          });
```

And update the success state a few lines down from `...done", url: j.url }` to `...done", url }`:

```tsx
          setFiles((prev) => prev.map((f) => (f.id === state.id ? { ...f, status: "done", url } : f)));
```

- [ ] **Step 4: Delete the old proxy route** — Run: `git rm app/api/admin/upload/route.ts`
(Confirm no code still calls it: `grep -rn 'fetch("/api/admin/upload"' app` must return **nothing**. Stale doc-comments mentioning the endpoint in `FileUpload.tsx`/`MultiImageUpload.tsx` are harmless, but update them to say "signed direct upload via `uploadMedia`" while you're in those files.)

- [ ] **Step 5: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 6: Manual verification** — Run `npm run dev`, sign into `/admin`, and in **About page** upload a **> 5 MB** photo for Photo 1, and in **Short-form videos** upload a **> 10 MB** video. Both must save (thumbnail/preview appears) and, after Save, show on the public `/about` and home page. This is the direct fix for #3, #4 (About/Studio), and #8.

- [ ] **Step 7: Commit**

```bash
git add app/admin/ImageUpload.tsx app/admin/_components/FileUpload.tsx app/admin/_components/MultiImageUpload.tsx
git commit -m "feat(upload): route all admin uploaders through signed direct upload"
```

---

## Phase 2 — Hero video (#9) + homepage piercing-card images (#4)

### Task 4: Hero video

**Files:**
- Modify: `lib/data.ts` (add `hero_video` to `SiteSettings` type)
- Modify: `components/PageContent.tsx` (hero render)
- Modify: `app/admin/page.tsx` (admin field)

**Interfaces:**
- Consumes: `settings.hero_video` (string URL or null).

- [ ] **Step 1: Extend the `SiteSettings` type** — In `lib/data.ts`, add after `hero_image: string | null;`:

```ts
  hero_image: string | null;
  hero_video: string | null;
  home_piercing_kids_image: string | null;
  home_piercing_adults_image: string | null;
```

(Adding all three now avoids a second edit in Task 5.)

- [ ] **Step 2: Render video-or-image in the hero** — In `components/PageContent.tsx`, replace the `<Image ... src={settings?.hero_image || pickLocal(0)} ... />` block (inside the hero `motion.div`, currently the `<Image>` with `alt="Featured tattoo"`) with:

```tsx
          {settings?.hero_video ? (
            <video
              src={settings.hero_video}
              poster={settings?.hero_image || pickLocal(0)}
              autoPlay
              muted
              loop
              playsInline
              className="absolute inset-0 w-full h-full object-cover"
            />
          ) : (
            <Image
              src={settings?.hero_image || pickLocal(0)}
              alt="Featured tattoo"
              fill
              className="object-cover"
              priority
              sizes="(min-width: 768px) 50vw, 100vw"
            />
          )}
```

(The surrounding `motion.div` container and its gradient overlay stay unchanged.)

- [ ] **Step 3: Add the admin hero-video field** — In `app/admin/page.tsx`, add the `FileUpload` import at the top:

```tsx
import { ImageUpload } from "./ImageUpload";
import { FileUpload } from "./_components/FileUpload";
```

Then, directly after the existing "Hero image" `<div>` block, add:

```tsx
      <div>
        <span className="text-sm font-medium">Hero video (optional)</span>
        <span className="block text-xs text-stone-500 mb-1">Home → hero. Plays muted & looping in place of the hero image. Leave empty to show the image.</span>
        <div className="mt-1"><FileUpload value={s.hero_video} onChange={(url) => setS({ ...s, hero_video: url })} kind="video" accept="video/*" /></div>
      </div>
```

- [ ] **Step 4: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 5: Manual verification** — In admin Home settings, upload a short mp4 as the hero video, Save. On `/` the hero shows the autoplaying muted looping video; clear it and the static image returns. Fixes #9.

- [ ] **Step 6: Commit**

```bash
git add lib/data.ts components/PageContent.tsx app/admin/page.tsx
git commit -m "feat(hero): support an autoplaying hero video with image fallback"
```

---

### Task 5: Homepage piercing-card images

**Files:**
- Modify: `components/PageContent.tsx` (two hard-coded `<Image src>`)
- Modify: `app/admin/page.tsx` (two admin fields)

- [ ] **Step 1: Wire the kids card image** — In `components/PageContent.tsx`, in the "Little Stars (children)" card, replace:

```tsx
                src="/assets/photos/tattoo-7.jpeg"
```

with:

```tsx
                src={settings?.home_piercing_kids_image || "/assets/photos/tattoo-7.jpeg"}
```

- [ ] **Step 2: Wire the adults card image** — In the "For Every You (adults)" card, replace:

```tsx
                src="/assets/photos/tattoo-4.jpeg"
```

with:

```tsx
                src={settings?.home_piercing_adults_image || "/assets/photos/tattoo-4.jpeg"}
```

- [ ] **Step 3: Add admin fields** — In `app/admin/page.tsx`, add a new subsection after the Closing CTA fields (after `{field("cta_subtitle", ...)}`), before the `<hr />` that starts Contact:

```tsx
      <hr className="my-2" />
      <h2 className="font-serif text-xl text-stone-700">Homepage "Choose Your Piercing Experience" cards</h2>
      <div>
        <span className="text-sm font-medium">Kids card image (Little Stars)</span>
        <div className="mt-1"><ImageUpload value={s.home_piercing_kids_image} onChange={(url) => setS({ ...s, home_piercing_kids_image: url })} /></div>
      </div>
      <div>
        <span className="text-sm font-medium">Adults card image (For everyone)</span>
        <div className="mt-1"><ImageUpload value={s.home_piercing_adults_image} onChange={(url) => setS({ ...s, home_piercing_adults_image: url })} /></div>
      </div>
```

- [ ] **Step 4: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 5: Manual verification** — In admin Home settings, upload distinct images for the two piercing cards, Save. On `/` the "Choose Your Piercing Experience" cards show the new images. Fixes the hard-coded part of #4.

- [ ] **Step 6: Commit**

```bash
git add components/PageContent.tsx app/admin/page.tsx
git commit -m "feat(home): make the two piercing-experience card images editable"
```

---

## Phase 3 — Piercing audience split (#6/#7) + audience bulk upload (#2)

### Task 6: Separate kids vs adults piercing photos

**Files:**
- Modify: `lib/data.ts` (`getPiercingPhotos` → audience param; `PiercingPhoto` type)
- Modify: `app/(site)/piercing/kids/page.tsx`
- Modify: `app/(site)/piercing/adults/page.tsx`
- Modify: `app/admin/piercing/page.tsx`
- Modify: `app/api/admin/[table]/route.ts` (`searchFilter` for `piercing_photos`)

**Interfaces:**
- Consumes: `piercing_photos.audience` (from Task 1).
- Produces: `getPiercingPhotos(audience: "kids" | "adults"): Promise<PiercingPhoto[]>`.

- [ ] **Step 1: Add `audience` to the `PiercingPhoto` type** — In `lib/data.ts`:

```ts
export type PiercingPhoto = { id: string; photo: string; caption: string | null; audience: string };
```

- [ ] **Step 2: Parametrize `getPiercingPhotos`** — Replace the existing `getPiercingPhotos` export in `lib/data.ts` with an audience-scoped cached function (mirrors `getSafetyItems`):

```ts
const _piercingPhotos = unstable_cache(
  async (audience: "kids" | "adults"): Promise<PiercingPhoto[]> => {
    return withTimeout<PiercingPhoto[]>(
      async () =>
        (await db.piercingPhoto.findMany({
          where: { audience },
          orderBy: { sort_order: "asc" },
        })) as PiercingPhoto[],
      [],
    );
  },
  ["piercing_photos_by_audience"],
  { tags: [TAGS.piercing], revalidate: 3600 }
);
export const getPiercingPhotos = (audience: "kids" | "adults") => _piercingPhotos(audience);
```

- [ ] **Step 3: Pass audience from the kids page** — In `app/(site)/piercing/kids/page.tsx`, change `getPiercingPhotos(),` to `getPiercingPhotos("kids"),`.

- [ ] **Step 4: Pass audience from the adults page** — In `app/(site)/piercing/adults/page.tsx`, change `getPiercingPhotos(),` to `getPiercingPhotos("adults"),`.

- [ ] **Step 5: Split the admin piercing gallery** — Replace `app/admin/piercing/page.tsx` entirely:

```tsx
"use client";
import { useState } from "react";
import { CrudList } from "../CrudList";
import { MultiImageUpload } from "../_components/MultiImageUpload";

function Gallery({ audience, label }: { audience: "kids" | "adults"; label: string }) {
  const [reloadKey, setReloadKey] = useState(0);
  return (
    <section className="mb-14">
      <h2 className="font-serif text-2xl mb-1">{label}</h2>
      <p className="text-stone-500 text-sm mb-4">
        Shown only on the <code>/piercing/{audience}</code> page. Photos here never appear on the other page.
      </p>
      <div className="mb-6">
        <h3 className="text-sm font-medium mb-2">Bulk upload</h3>
        <MultiImageUpload
          table="piercing_photos"
          extraFields={{ audience }}
          onUploaded={() => setReloadKey((k) => k + 1)}
        />
      </div>
      <CrudList
        table="piercing_photos"
        title=""
        disableSearch
        reloadKey={reloadKey}
        filter={{ key: "audience", value: audience }}
        fields={[
          { key: "photo", label: "Photo", type: "image" },
          { key: "caption", label: "Caption (optional)" },
        ]}
      />
    </section>
  );
}

export default function Page() {
  return (
    <div className="max-w-5xl">
      <h1 className="font-serif text-3xl mb-2">Piercing photos</h1>
      <p className="text-stone-600 mb-8">
        Kids and adults galleries are kept completely separate. Upload each set below.
      </p>
      <Gallery audience="kids" label="Kids gallery (Little Stars)" />
      <Gallery audience="adults" label="Adults gallery" />
    </div>
  );
}
```

> Note: `CrudList`'s `filter` prop already both scopes the visible list AND stamps `[filter.key]: filter.value` on new rows created via "Add new" — so single-add rows also get the right audience.

- [ ] **Step 6: Add `audience` to piercing search fields** — In `app/api/admin/[table]/route.ts`, in `searchFilter`, change the `piercing_photos` line:

```ts
    piercing_photos: ["caption", "audience"],
```

- [ ] **Step 7: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 8: Manual verification** — In admin → Piercing gallery, bulk-upload one photo to **Kids** and one to **Adults**. Confirm `/piercing/kids` shows only the kids photo and `/piercing/adults` shows only the adults photo — no cross-leak. Fixes #6 and #7.

- [ ] **Step 9: Commit**

```bash
git add lib/data.ts "app/(site)/piercing/kids/page.tsx" "app/(site)/piercing/adults/page.tsx" app/admin/piercing/page.tsx app/api/admin/[table]/route.ts
git commit -m "feat(piercing): separate kids and adults galleries by audience"
```

---

## Phase 4 — Admin information architecture (#5)

### Task 7: Page-first admin navigation + location labels

**Files:**
- Modify: `app/admin/_components/AdminShell.tsx` (`NAV_GROUPS`)
- Modify: `app/admin/studio/page.tsx` (relabel to on-page heading)
- Modify: `app/admin/videos/page.tsx` (relabel heading)

- [ ] **Step 1: Reorganize `NAV_GROUPS`** — In `app/admin/_components/AdminShell.tsx`, replace the whole `NAV_GROUPS` array with (Blog + Legal groups are added here; their pages are built in Phase 5 — the links 404 until then, which is fine mid-plan):

```tsx
const NAV_GROUPS: { group: string; items: { href: string; label: string; exact?: boolean }[] }[] = [
  {
    group: "Home page",
    items: [
      { href: "/admin", label: "Hero, CTA & piercing cards", exact: true },
      { href: "/admin/studio", label: "‘Create your story’ strip" },
      { href: "/admin/videos", label: "‘Watch us at work’ videos" },
    ],
  },
  {
    group: "Piercing",
    items: [
      { href: "/admin/piercing-content", label: "Kids & Adults copy" },
      { href: "/admin/piercing", label: "Kids & Adults galleries" },
      { href: "/admin/earrings", label: "Earring categories" },
      { href: "/admin/safety-items", label: "What makes us safe" },
    ],
  },
  {
    group: "About page",
    items: [{ href: "/admin/about", label: "About page" }],
  },
  {
    group: "Blog & legal",
    items: [
      { href: "/admin/blog", label: "Blog posts" },
      { href: "/admin/legal", label: "Terms & Privacy" },
    ],
  },
  {
    group: "Work & people",
    items: [
      { href: "/admin/artists", label: "Artists" },
      { href: "/admin/categories", label: "Categories" },
    ],
  },
  {
    group: "Reviews",
    items: [
      { href: "/admin/reviews", label: "Reviews" },
      { href: "/admin/custom-requests", label: "Custom requests" },
    ],
  },
  {
    group: "Booking forms",
    items: [
      { href: "/admin/service-forms", label: "Forms & fields" },
      { href: "/admin/submissions", label: "Submissions" },
    ],
  },
  {
    group: "Site-wide",
    items: [{ href: "/admin", label: "Contact, social & password", exact: true }],
  },
];
```

- [ ] **Step 2: Relabel the studio admin page** — In `app/admin/studio/page.tsx`, change the `<h1>` text from `Studio photos` to `Home → ‘A place where we create your story’` and keep the rest.

- [ ] **Step 3: Relabel the videos admin page** — In `app/admin/videos/page.tsx`, change the `<h1>` text from `Short-form videos` to `Home → ‘Watch us at work’`.

- [ ] **Step 4: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 5: Manual verification** — Load `/admin`. The sidebar reads page-first (Home page → Piercing → About → Blog & legal → …). Each image screen's heading names the page/section it controls. (Blog/Legal links will 404 until Phase 5.)

- [ ] **Step 6: Commit**

```bash
git add app/admin/_components/AdminShell.tsx app/admin/studio/page.tsx app/admin/videos/page.tsx
git commit -m "feat(admin): page-first navigation and location-labeled media screens"
```

---

## Phase 5 — Blog + Terms + Privacy (#1)

### Task 8: Register blog_posts & legal_pages in the admin API + data layer

**Files:**
- Modify: `app/api/admin/[table]/route.ts`
- Modify: `app/api/admin/[table]/[id]/route.ts`
- Modify: `lib/data.ts`

**Interfaces:**
- Produces: admin CRUD for `blog_posts` / `legal_pages`; `getBlogPosts()`, `getBlogPost(slug)`, `getLegalPage(slug)`; types `BlogPostRow`, `LegalPageRow`.

- [ ] **Step 1: Add cache tags** — In `lib/data.ts` `TAGS`, add:

```ts
  safety: "safety",
  blog: "blog_posts",
  legal: "legal_pages",
} as const;
```

- [ ] **Step 2: Register the two tables in the list/CRUD route** — In `app/api/admin/[table]/route.ts`:

Add to `TABLE_TAGS`:

```ts
  safety_items: TAGS.safety,
  blog_posts: TAGS.blog,
  legal_pages: TAGS.legal,
};
```

Add to the `ModelKey` union: `| "blog_posts" | "legal_pages"`.

Add to `MODELS`:

```ts
  safety_items:       { delegate: "safetyItem",       orderBy: { sort_order: "asc" } },
  blog_posts:         { delegate: "blogPost",         orderBy: [{ sort_order: "asc" }, { published_at: "desc" }] },
  legal_pages:        { delegate: "legalPage",        orderBy: { slug: "asc" } },
};
```

Add to `searchFilter`'s `fields` map:

```ts
    safety_items: ["title"],
    blog_posts: ["title", "slug", "excerpt"],
    legal_pages: ["title", "slug"],
  };
```

In `normalizeBody`, extend the slug auto-derive condition to include blog posts, and coerce blog fields. Replace the slug block and add coercion:

```ts
  if ((table === "categories" || table === "artists" || table === "earring_categories" || table === "blog_posts") && !out.slug && typeof out.name === "string") {
    out.slug = slugify(out.name);
  }
  if (table === "blog_posts" && !out.slug && typeof out.title === "string") {
    out.slug = slugify(out.title);
  }
  if (table === "blog_posts") {
    if (typeof out.published === "string") out.published = out.published === "true";
    if (out.published === null) out.published = false;
    if (typeof out.published_at === "string" && out.published_at) out.published_at = new Date(out.published_at);
    if (typeof out.sort_order === "string") {
      const n = Number(out.sort_order);
      out.sort_order = Number.isFinite(n) ? n : 0;
    }
  }
```

In `bust()`, add path revalidation before the closing brace:

```ts
  if (table === "blog_posts") {
    revalidateTag("blog_posts", { expire: 0 });
    revalidatePath("/blog");
    revalidatePath("/blog/[slug]", "page");
  }
  if (table === "legal_pages") {
    revalidateTag("legal_pages", { expire: 0 });
    revalidatePath("/terms");
    revalidatePath("/privacy");
  }
}
```

- [ ] **Step 3: Register in the by-id route** — In `app/api/admin/[table]/[id]/route.ts`, add to `MODELS`:

```ts
  safety_items: "safetyItem",
  blog_posts: "blogPost",
  legal_pages: "legalPage",
};
```

- [ ] **Step 4: Add public getters + types** — In `lib/data.ts`, append:

```ts
export type BlogPostRow = {
  id: string;
  slug: string;
  title: string;
  excerpt: string | null;
  cover_image: string | null;
  blocks: unknown;
  published: boolean;
  published_at: string | null;
  sort_order: number | null;
};
export type LegalPageRow = { id: string; slug: string; title: string; blocks: unknown };

export const getBlogPosts = unstable_cache(
  async (): Promise<BlogPostRow[]> => {
    return withTimeout<BlogPostRow[]>(
      async () =>
        (await db.blogPost.findMany({
          where: { published: true },
          orderBy: [{ published_at: "desc" }, { sort_order: "asc" }],
        })) as BlogPostRow[],
      [],
    );
  },
  ["blog_posts_published"],
  { tags: [TAGS.blog], revalidate: 3600 },
);

const _blogPost = unstable_cache(
  async (slug: string): Promise<BlogPostRow | null> => {
    return withTimeout<BlogPostRow | null>(
      async () =>
        (await db.blogPost.findFirst({ where: { slug, published: true } })) as BlogPostRow | null,
      null,
    );
  },
  ["blog_post_by_slug"],
  { tags: [TAGS.blog], revalidate: 3600 },
);
export const getBlogPost = (slug: string) => _blogPost(slug);

const _legalPage = unstable_cache(
  async (slug: string): Promise<LegalPageRow | null> => {
    return withTimeout<LegalPageRow | null>(
      async () => (await db.legalPage.findUnique({ where: { slug } })) as LegalPageRow | null,
      null,
    );
  },
  ["legal_page_by_slug"],
  { tags: [TAGS.legal], revalidate: 3600 },
);
export const getLegalPage = (slug: string) => _legalPage(slug);
```

- [ ] **Step 5: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add app/api/admin/[table]/route.ts app/api/admin/[table]/[id]/route.ts lib/data.ts
git commit -m "feat(api): wire blog_posts and legal_pages into admin CRUD + data layer"
```

---

### Task 9: Shared block renderer (public) + block editor (admin)

**Files:**
- Create: `components/BlockRenderer.tsx`
- Create: `app/admin/_components/BlockEditor.tsx`

**Interfaces:**
- Consumes: `Block` from `lib/blocks.ts`; `ImageUpload` from `app/admin/ImageUpload.tsx`.
- Produces: `<BlockRenderer blocks={Block[]} />`; `<BlockEditor value={Block[]} onChange={(b: Block[]) => void} />`.

- [ ] **Step 1: Create `BlockRenderer.tsx`** (public, server-compatible):

```tsx
import Image from "next/image";
import type { Block } from "@/lib/blocks";

export function BlockRenderer({ blocks }: { blocks: Block[] }) {
  return (
    <div className="max-w-2xl mx-auto">
      {(blocks || []).map((b, i) => {
        if (b.type === "heading") {
          return b.level === "h3" ? (
            <h3 key={i} className="font-serif text-2xl mt-8 mb-3 text-stone-900">{b.text}</h3>
          ) : (
            <h2 key={i} className="font-serif text-3xl mt-10 mb-4 text-stone-900">{b.text}</h2>
          );
        }
        if (b.type === "paragraph") {
          return <p key={i} className="text-lg text-stone-700 leading-relaxed mb-5 whitespace-pre-wrap">{b.text}</p>;
        }
        if (b.type === "image") {
          return (
            <figure key={i} className="my-8">
              <div className="relative w-full aspect-[16/10] rounded-2xl overflow-hidden bg-stone-100">
                <Image src={b.url} alt={b.caption || ""} fill className="object-cover" sizes="(min-width: 768px) 672px, 100vw" />
              </div>
              {b.caption && <figcaption className="mt-2 text-sm text-stone-500 text-center">{b.caption}</figcaption>}
            </figure>
          );
        }
        return null;
      })}
    </div>
  );
}
```

- [ ] **Step 2: Create `BlockEditor.tsx`** (admin, client):

```tsx
"use client";
import { ImageUpload } from "../ImageUpload";
import { ChevronUp, ChevronDown, Trash2, Heading, Type, Image as ImageIcon } from "lucide-react";
import type { Block } from "@/lib/blocks";

export function BlockEditor({ value, onChange }: { value: Block[]; onChange: (b: Block[]) => void }) {
  const blocks = value || [];
  const setBlock = (i: number, patch: Partial<Block>) =>
    onChange(blocks.map((b, j) => (j === i ? ({ ...b, ...patch } as Block) : b)));
  const add = (type: Block["type"]) => {
    const nb: Block =
      type === "heading" ? { type: "heading", level: "h2", text: "" }
      : type === "paragraph" ? { type: "paragraph", text: "" }
      : { type: "image", url: "", caption: "" };
    onChange([...blocks, nb]);
  };
  const remove = (i: number) => onChange(blocks.filter((_, j) => j !== i));
  const move = (i: number, d: -1 | 1) => {
    const j = i + d;
    if (j < 0 || j >= blocks.length) return;
    const next = [...blocks];
    [next[i], next[j]] = [next[j], next[i]];
    onChange(next);
  };

  return (
    <div className="space-y-3">
      {blocks.map((b, i) => (
        <div key={i} className="bg-white border rounded-xl p-4">
          <div className="flex items-center justify-between mb-3">
            <span className="text-xs uppercase tracking-wide text-stone-500">{b.type}</span>
            <div className="flex items-center gap-1">
              <button type="button" onClick={() => move(i, -1)} disabled={i === 0} className="p-1.5 rounded hover:bg-stone-100 disabled:opacity-30" aria-label="Move up"><ChevronUp size={16} /></button>
              <button type="button" onClick={() => move(i, 1)} disabled={i === blocks.length - 1} className="p-1.5 rounded hover:bg-stone-100 disabled:opacity-30" aria-label="Move down"><ChevronDown size={16} /></button>
              <button type="button" onClick={() => remove(i)} className="p-1.5 rounded hover:bg-red-50 text-red-600" aria-label="Delete block"><Trash2 size={16} /></button>
            </div>
          </div>

          {b.type === "heading" && (
            <div className="space-y-2">
              <select value={b.level} onChange={(e) => setBlock(i, { level: e.target.value as "h2" | "h3" })} className="px-3 py-2 rounded-lg border bg-white text-sm">
                <option value="h2">Large heading (H2)</option>
                <option value="h3">Small heading (H3)</option>
              </select>
              <input value={b.text} onChange={(e) => setBlock(i, { text: e.target.value })} placeholder="Heading text" className="w-full px-3 py-2 rounded-lg border bg-white" />
            </div>
          )}
          {b.type === "paragraph" && (
            <textarea value={b.text} onChange={(e) => setBlock(i, { text: e.target.value })} rows={4} placeholder="Paragraph text" className="w-full px-3 py-2 rounded-lg border bg-white" />
          )}
          {b.type === "image" && (
            <div className="space-y-2">
              <ImageUpload value={b.url} onChange={(url) => setBlock(i, { url })} />
              <input value={b.caption ?? ""} onChange={(e) => setBlock(i, { caption: e.target.value })} placeholder="Caption (optional)" className="w-full px-3 py-2 rounded-lg border bg-white text-sm" />
            </div>
          )}
        </div>
      ))}

      <div className="flex flex-wrap gap-2">
        <button type="button" onClick={() => add("heading")} className="inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-stone-100 hover:bg-stone-200 text-sm"><Heading size={14} /> Heading</button>
        <button type="button" onClick={() => add("paragraph")} className="inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-stone-100 hover:bg-stone-200 text-sm"><Type size={14} /> Paragraph</button>
        <button type="button" onClick={() => add("image")} className="inline-flex items-center gap-1.5 px-3 py-2 rounded-full bg-stone-100 hover:bg-stone-200 text-sm"><ImageIcon size={14} /> Image</button>
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 4: Commit**

```bash
git add components/BlockRenderer.tsx app/admin/_components/BlockEditor.tsx
git commit -m "feat(blocks): shared block renderer (public) and block editor (admin)"
```

---

### Task 10: Blog admin (list + create/edit editor)

**Files:**
- Create: `app/admin/blog/page.tsx` (list)
- Create: `app/admin/blog/BlogForm.tsx` (shared editor)
- Create: `app/admin/blog/new/page.tsx`
- Create: `app/admin/blog/[id]/page.tsx`

**Interfaces:**
- Consumes: `BlockEditor`; `Block` type; the generic `/api/admin/blog_posts` endpoints.

- [ ] **Step 1: Create the blog list page** — `app/admin/blog/page.tsx`:

```tsx
"use client";
import { useEffect, useState } from "react";
import Link from "next/link";
import { useToast } from "../_components/Toast";
import { useConfirm } from "../_components/ConfirmDialog";

export default function Page() {
  const [posts, setPosts] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  const toast = useToast();
  const { confirm } = useConfirm();

  async function load() {
    setLoading(true);
    const r = await fetch("/api/admin/blog_posts", { cache: "no-store" });
    const d = await r.json().catch(() => []);
    setPosts(Array.isArray(d) ? d : []);
    setLoading(false);
  }
  useEffect(() => { load(); }, []);

  async function remove(id: string) {
    const ok = await confirm({ title: "Delete this post?", message: "This cannot be undone.", destructive: true, confirmLabel: "Delete" });
    if (!ok) return;
    const r = await fetch("/api/admin/blog_posts", { method: "DELETE", body: JSON.stringify({ id }) });
    if (!r.ok) { toast.push("error", "Delete failed"); return; }
    toast.push("success", "Deleted");
    setPosts((p) => p.filter((x) => x.id !== id));
  }

  return (
    <div className="max-w-4xl">
      <div className="flex items-center justify-between mb-6">
        <h1 className="font-serif text-3xl">Blog posts</h1>
        <Link href="/admin/blog/new" className="px-5 py-2 rounded-full bg-stone-900 text-white text-sm hover:bg-stone-800">New post</Link>
      </div>
      {loading ? <p className="text-stone-500">Loading…</p> : posts.length === 0 ? <p className="text-stone-500">No posts yet.</p> : (
        <div className="space-y-3">
          {posts.map((p) => (
            <div key={p.id} className="bg-white rounded-xl shadow-sm p-4 flex items-center justify-between gap-4">
              <div className="min-w-0">
                <p className="font-medium truncate">{p.title}</p>
                <p className="text-xs text-stone-500">/{p.slug} · {p.published ? "Published" : "Draft"}</p>
              </div>
              <div className="flex items-center gap-3 shrink-0">
                <Link href={`/admin/blog/${p.id}`} className="text-sm text-stone-700 underline">Edit</Link>
                <button onClick={() => remove(p.id)} className="text-sm text-red-600 hover:underline">Delete</button>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Create the shared editor `BlogForm.tsx`** — `app/admin/blog/BlogForm.tsx`:

```tsx
"use client";
import { useRouter } from "next/navigation";
import { useState } from "react";
import { ImageUpload } from "../ImageUpload";
import { BlockEditor } from "../_components/BlockEditor";
import { useToast } from "../_components/Toast";
import type { Block } from "@/lib/blocks";

type Post = {
  id?: string;
  title: string;
  slug: string;
  excerpt: string;
  cover_image: string;
  published: boolean;
  published_at: string;
  blocks: Block[];
};

const EMPTY: Post = { title: "", slug: "", excerpt: "", cover_image: "", published: false, published_at: "", blocks: [] };

export function BlogForm({ initial }: { initial?: Partial<Post> }) {
  const router = useRouter();
  const toast = useToast();
  const [p, setP] = useState<Post>({ ...EMPTY, ...initial, blocks: (initial?.blocks as Block[]) || [] });
  const [saving, setSaving] = useState(false);
  const set = (patch: Partial<Post>) => setP((prev) => ({ ...prev, ...patch }));

  async function save() {
    if (!p.title.trim()) { toast.push("error", "Title is required"); return; }
    setSaving(true);
    const method = p.id ? "PATCH" : "POST";
    const body: any = {
      title: p.title,
      slug: p.slug || undefined,
      excerpt: p.excerpt,
      cover_image: p.cover_image,
      published: p.published,
      published_at: p.published_at || (p.published ? new Date().toISOString() : null),
      blocks: p.blocks,
    };
    if (p.id) body.id = p.id;
    const r = await fetch("/api/admin/blog_posts", { method, body: JSON.stringify(body) });
    setSaving(false);
    if (!r.ok) { const j = await r.json().catch(() => ({})); toast.push("error", j.error || "Save failed"); return; }
    toast.push("success", "Saved");
    router.push("/admin/blog");
  }

  return (
    <div className="max-w-3xl space-y-5">
      <label className="block">
        <span className="text-sm font-medium">Title</span>
        <input value={p.title} onChange={(e) => set({ title: e.target.value })} className="w-full mt-1 px-3 py-2 rounded-lg border bg-white" />
      </label>
      <label className="block">
        <span className="text-sm font-medium">Slug</span>
        <span className="block text-xs text-stone-500 mb-1">Leave blank to auto-generate from the title.</span>
        <input value={p.slug} onChange={(e) => set({ slug: e.target.value })} placeholder="auto" className="w-full px-3 py-2 rounded-lg border bg-white" />
      </label>
      <label className="block">
        <span className="text-sm font-medium">Excerpt</span>
        <textarea value={p.excerpt} onChange={(e) => set({ excerpt: e.target.value })} rows={2} className="w-full mt-1 px-3 py-2 rounded-lg border bg-white" />
      </label>
      <div>
        <span className="text-sm font-medium">Cover image</span>
        <div className="mt-1"><ImageUpload value={p.cover_image} onChange={(url) => set({ cover_image: url })} /></div>
      </div>
      <div>
        <span className="text-sm font-medium">Content</span>
        <div className="mt-2"><BlockEditor value={p.blocks} onChange={(blocks) => set({ blocks })} /></div>
      </div>
      <label className="flex items-center gap-2">
        <input type="checkbox" checked={p.published} onChange={(e) => set({ published: e.target.checked })} />
        <span className="text-sm font-medium">Published</span>
      </label>
      <div className="flex items-center gap-3 pt-2">
        <button onClick={save} disabled={saving} className="px-6 py-2.5 rounded-full bg-stone-900 text-white hover:bg-stone-800 disabled:opacity-50">{saving ? "Saving…" : "Save"}</button>
        <button onClick={() => router.push("/admin/blog")} className="text-sm text-stone-500">Cancel</button>
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Create the "new post" page** — `app/admin/blog/new/page.tsx`:

```tsx
import { BlogForm } from "../BlogForm";

export default function Page() {
  return (
    <div className="max-w-3xl">
      <h1 className="font-serif text-3xl mb-6">New blog post</h1>
      <BlogForm />
    </div>
  );
}
```

- [ ] **Step 4: Create the "edit post" page** — `app/admin/blog/[id]/page.tsx` (client component that loads the row by id):

```tsx
"use client";
import { use, useEffect, useState } from "react";
import { BlogForm } from "../BlogForm";

export default function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = use(params);
  const [post, setPost] = useState<any | null>(null);
  const [notFound, setNotFound] = useState(false);

  useEffect(() => {
    (async () => {
      const r = await fetch(`/api/admin/blog_posts/${id}`, { cache: "no-store" });
      if (!r.ok) { setNotFound(true); return; }
      setPost(await r.json());
    })();
  }, [id]);

  if (notFound) return <p className="text-stone-500">Post not found.</p>;
  if (!post) return <p className="text-stone-500">Loading…</p>;
  return (
    <div className="max-w-3xl">
      <h1 className="font-serif text-3xl mb-6">Edit blog post</h1>
      <BlogForm initial={{
        id: post.id,
        title: post.title ?? "",
        slug: post.slug ?? "",
        excerpt: post.excerpt ?? "",
        cover_image: post.cover_image ?? "",
        published: !!post.published,
        published_at: post.published_at ? String(post.published_at).slice(0, 10) : "",
        blocks: Array.isArray(post.blocks) ? post.blocks : [],
      }} />
    </div>
  );
}
```

- [ ] **Step 5: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 6: Manual verification** — At `/admin/blog`, create a post with a heading, a paragraph, and an image block; toggle Published; Save. It appears in the list; editing it reloads all fields and blocks.

- [ ] **Step 7: Commit**

```bash
git add app/admin/blog
git commit -m "feat(admin): blog post list + block-based editor"
```

---

### Task 11: Public blog pages

**Files:**
- Create: `app/(site)/blog/page.tsx` (list)
- Create: `app/(site)/blog/[slug]/page.tsx` (detail)
- Create: `app/(site)/blog/[slug]/not-found.tsx`

**Interfaces:**
- Consumes: `getBlogPosts`, `getBlogPost`, `BlockRenderer`, `Block`.

- [ ] **Step 1: Create the blog list page** — `app/(site)/blog/page.tsx`:

```tsx
import Image from "next/image";
import Link from "next/link";
import { getBlogPosts } from "@/lib/data";

export const revalidate = 3600;
export const metadata = { title: "Blog | Zenspace" };

export default async function BlogPage() {
  const posts = await getBlogPosts();
  return (
    <div className="bg-paper-texture min-h-screen pt-32 pb-24 px-6">
      <div className="max-w-6xl mx-auto">
        <h1 className="font-serif text-5xl md:text-7xl text-stone-900 tracking-tight text-center mb-16">Journal</h1>
        {posts.length === 0 ? (
          <p className="text-center text-stone-500">No posts yet. Check back soon.</p>
        ) : (
          <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            {posts.map((p) => (
              <Link key={p.id} href={`/blog/${p.slug}`} className="group block bg-white rounded-[1.5rem] overflow-hidden shadow-sm hover:shadow-lg transition-shadow">
                <div className="relative aspect-[16/10] bg-stone-100">
                  {p.cover_image && <Image src={p.cover_image} alt={p.title} fill className="object-cover group-hover:scale-105 transition-transform duration-500" sizes="(min-width: 1024px) 30vw, 100vw" />}
                </div>
                <div className="p-6">
                  <h2 className="font-serif text-2xl text-stone-900 mb-2">{p.title}</h2>
                  {p.excerpt && <p className="text-stone-600 text-sm leading-relaxed">{p.excerpt}</p>}
                </div>
              </Link>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
```

- [ ] **Step 2: Create the blog detail page** — `app/(site)/blog/[slug]/page.tsx`:

```tsx
import Image from "next/image";
import { notFound } from "next/navigation";
import { getBlogPost } from "@/lib/data";
import { BlockRenderer } from "@/components/BlockRenderer";
import type { Block } from "@/lib/blocks";

export const revalidate = 3600;

export async function generateMetadata({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getBlogPost(slug);
  return { title: post ? `${post.title} | Zenspace` : "Blog | Zenspace" };
}

export default async function BlogDetail({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getBlogPost(slug);
  if (!post) notFound();
  const blocks = (Array.isArray(post.blocks) ? post.blocks : []) as Block[];
  return (
    <article className="bg-paper-texture min-h-screen pt-32 pb-24 px-6">
      <div className="max-w-3xl mx-auto">
        <h1 className="font-serif text-4xl md:text-6xl text-stone-900 tracking-tight mb-6 text-center">{post.title}</h1>
        {post.cover_image && (
          <div className="relative aspect-[16/9] rounded-[2rem] overflow-hidden bg-stone-100 mb-12">
            <Image src={post.cover_image} alt={post.title} fill className="object-cover" priority sizes="(min-width: 768px) 768px, 100vw" />
          </div>
        )}
        <BlockRenderer blocks={blocks} />
      </div>
    </article>
  );
}
```

- [ ] **Step 3: Create the not-found page** — `app/(site)/blog/[slug]/not-found.tsx`:

```tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="bg-paper-texture min-h-screen pt-40 pb-24 px-6 text-center">
      <h1 className="font-serif text-4xl text-stone-900 mb-4">Post not found</h1>
      <Link href="/blog" className="text-stone-600 underline">Back to the journal</Link>
    </div>
  );
}
```

- [ ] **Step 4: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 5: Manual verification** — Visit `/blog` (seeded posts show), click one → `/blog/[slug]` renders blocks. Visit an unpublished/unknown slug → the not-found page. Confirm the footer "Blog" link resolves.

- [ ] **Step 6: Commit**

```bash
git add "app/(site)/blog"
git commit -m "feat(blog): public blog list and post pages"
```

---

### Task 12: Legal admin (Terms & Privacy editor)

**Files:**
- Create: `app/admin/legal/page.tsx` (list of the two pages)
- Create: `app/admin/legal/LegalForm.tsx`
- Create: `app/admin/legal/[id]/page.tsx`

**Interfaces:**
- Consumes: `BlockEditor`, `Block`, `/api/admin/legal_pages`.

- [ ] **Step 1: Create the legal list page** — `app/admin/legal/page.tsx`:

```tsx
"use client";
import { useEffect, useState } from "react";
import Link from "next/link";

export default function Page() {
  const [pages, setPages] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    (async () => {
      const r = await fetch("/api/admin/legal_pages", { cache: "no-store" });
      const d = await r.json().catch(() => []);
      setPages(Array.isArray(d) ? d : []);
      setLoading(false);
    })();
  }, []);
  return (
    <div className="max-w-3xl">
      <h1 className="font-serif text-3xl mb-2">Terms &amp; Privacy</h1>
      <p className="text-stone-600 mb-6">Edit the two legal pages shown in the footer.</p>
      {loading ? <p className="text-stone-500">Loading…</p> : (
        <div className="space-y-3">
          {pages.map((p) => (
            <div key={p.id} className="bg-white rounded-xl shadow-sm p-4 flex items-center justify-between">
              <div>
                <p className="font-medium">{p.title}</p>
                <p className="text-xs text-stone-500">/{p.slug}</p>
              </div>
              <Link href={`/admin/legal/${p.id}`} className="text-sm text-stone-700 underline">Edit</Link>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Create `LegalForm.tsx`** — `app/admin/legal/LegalForm.tsx`:

```tsx
"use client";
import { useRouter } from "next/navigation";
import { useState } from "react";
import { BlockEditor } from "../_components/BlockEditor";
import { useToast } from "../_components/Toast";
import type { Block } from "@/lib/blocks";

export function LegalForm({ initial }: { initial: { id: string; title: string; blocks: Block[] } }) {
  const router = useRouter();
  const toast = useToast();
  const [title, setTitle] = useState(initial.title);
  const [blocks, setBlocks] = useState<Block[]>(initial.blocks);
  const [saving, setSaving] = useState(false);

  async function save() {
    setSaving(true);
    const r = await fetch("/api/admin/legal_pages", {
      method: "PATCH",
      body: JSON.stringify({ id: initial.id, title, blocks }),
    });
    setSaving(false);
    if (!r.ok) { const j = await r.json().catch(() => ({})); toast.push("error", j.error || "Save failed"); return; }
    toast.push("success", "Saved");
    router.push("/admin/legal");
  }

  return (
    <div className="max-w-3xl space-y-5">
      <label className="block">
        <span className="text-sm font-medium">Page title</span>
        <input value={title} onChange={(e) => setTitle(e.target.value)} className="w-full mt-1 px-3 py-2 rounded-lg border bg-white" />
      </label>
      <div>
        <span className="text-sm font-medium">Content</span>
        <div className="mt-2"><BlockEditor value={blocks} onChange={setBlocks} /></div>
      </div>
      <div className="flex items-center gap-3 pt-2">
        <button onClick={save} disabled={saving} className="px-6 py-2.5 rounded-full bg-stone-900 text-white hover:bg-stone-800 disabled:opacity-50">{saving ? "Saving…" : "Save"}</button>
        <button onClick={() => router.push("/admin/legal")} className="text-sm text-stone-500">Cancel</button>
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Create the edit page** — `app/admin/legal/[id]/page.tsx`:

```tsx
"use client";
import { use, useEffect, useState } from "react";
import { LegalForm } from "../LegalForm";
import type { Block } from "@/lib/blocks";

export default function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = use(params);
  const [page, setPage] = useState<any | null>(null);
  const [missing, setMissing] = useState(false);
  useEffect(() => {
    (async () => {
      const r = await fetch(`/api/admin/legal_pages/${id}`, { cache: "no-store" });
      if (!r.ok) { setMissing(true); return; }
      setPage(await r.json());
    })();
  }, [id]);
  if (missing) return <p className="text-stone-500">Page not found.</p>;
  if (!page) return <p className="text-stone-500">Loading…</p>;
  return (
    <div className="max-w-3xl">
      <h1 className="font-serif text-3xl mb-6">Edit {page.title}</h1>
      <LegalForm initial={{ id: page.id, title: page.title ?? "", blocks: (Array.isArray(page.blocks) ? page.blocks : []) as Block[] }} />
    </div>
  );
}
```

- [ ] **Step 4: Typecheck** — Run: `npx tsc --noEmit`
Expected: PASS.

- [ ] **Step 5: Manual verification** — At `/admin/legal`, both Terms and Privacy list. Edit each (title + blocks), Save; reopening shows the saved content.

- [ ] **Step 6: Commit**

```bash
git add app/admin/legal
git commit -m "feat(admin): Terms & Privacy block editor"
```

---

### Task 13: Public Terms & Privacy pages + footer verification

**Files:**
- Create: `app/(site)/terms/page.tsx`
- Create: `app/(site)/privacy/page.tsx`

**Interfaces:**
- Consumes: `getLegalPage`, `BlockRenderer`, `Block`.

- [ ] **Step 1: Create the Terms page** — `app/(site)/terms/page.tsx`:

```tsx
import { getLegalPage } from "@/lib/data";
import { BlockRenderer } from "@/components/BlockRenderer";
import type { Block } from "@/lib/blocks";

export const revalidate = 3600;
export const metadata = { title: "Terms & Conditions | Zenspace" };

export default async function TermsPage() {
  const page = await getLegalPage("terms");
  const blocks = (Array.isArray(page?.blocks) ? page!.blocks : []) as Block[];
  return (
    <div className="bg-paper-texture min-h-screen pt-32 pb-24 px-6">
      <div className="max-w-3xl mx-auto">
        <h1 className="font-serif text-4xl md:text-6xl text-stone-900 tracking-tight mb-10 text-center">{page?.title || "Terms & Conditions"}</h1>
        {blocks.length > 0 ? <BlockRenderer blocks={blocks} /> : <p className="text-stone-600 text-center">Coming soon.</p>}
      </div>
    </div>
  );
}
```

- [ ] **Step 2: Create the Privacy page** — `app/(site)/privacy/page.tsx`:

```tsx
import { getLegalPage } from "@/lib/data";
import { BlockRenderer } from "@/components/BlockRenderer";
import type { Block } from "@/lib/blocks";

export const revalidate = 3600;
export const metadata = { title: "Privacy Policy | Zenspace" };

export default async function PrivacyPage() {
  const page = await getLegalPage("privacy");
  const blocks = (Array.isArray(page?.blocks) ? page!.blocks : []) as Block[];
  return (
    <div className="bg-paper-texture min-h-screen pt-32 pb-24 px-6">
      <div className="max-w-3xl mx-auto">
        <h1 className="font-serif text-4xl md:text-6xl text-stone-900 tracking-tight mb-10 text-center">{page?.title || "Privacy Policy"}</h1>
        {blocks.length > 0 ? <BlockRenderer blocks={blocks} /> : <p className="text-stone-600 text-center">Coming soon.</p>}
      </div>
    </div>
  );
}
```

- [ ] **Step 3: Verify footer links** — Confirm `components/Footer.tsx` Quick Links already point to `/terms`, `/privacy`, `/blog` (they do). No change needed unless a link is missing; if the "About" duplicate in Quick Links is undesired, that is a copy tweak the owner can request separately.

- [ ] **Step 4: Full build** — Run: `npm run build`
Expected: `prisma generate` + `next build` complete with no type or build errors; `/blog`, `/blog/[slug]`, `/terms`, `/privacy` appear in the route output.

- [ ] **Step 5: Manual verification** — From the site footer, click **Terms**, **Privacy Policy**, and **Blog** — all resolve (no 404) and render seeded/edited content. Fixes #1.

- [ ] **Step 6: Commit**

```bash
git add "app/(site)/terms" "app/(site)/privacy"
git commit -m "feat(legal): public Terms and Privacy pages"
```

---

## Final verification (whole plan)

- [ ] Upload a > 5 MB image (About Photo 1) and a > 10 MB video (short videos) — both save and render. **(#3, #4, #8)**
- [ ] Set a hero video — it autoplays/loops; clearing it restores the image. **(#9)**
- [ ] Set both homepage piercing-card images — they update on `/`. **(#4)**
- [ ] Tag piercing photos kids vs adults — each page shows only its own. **(#6, #7)**
- [ ] Admin sidebar is page-first; each media screen names its page/section. **(#5)**
- [ ] Bulk-upload kids and adults photos separately. **(#2)**
- [ ] `/blog`, `/blog/[slug]`, `/terms`, `/privacy` render and are admin-editable; footer links resolve. **(#1)**
- [ ] `npm run build` passes.

## Notes / owner actions (not code)

- **Supabase global storage limit:** for videos > 50 MB, raise Dashboard → Storage → Settings global upload limit (bucket limit is set to 200 MB in Task 1).
- **Existing piercing photos** default to `audience = 'adults'`; re-tag any kids photos in the admin gallery.
- After merging into the app repo, bump the `app` submodule pointer in the outer repo (matches the existing `chore: bump app submodule …` commit pattern).
