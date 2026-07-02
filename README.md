# TKH Landing Page

**The Knowledge Hub Universities** — Full-Stack (Frontend Focused) Technical Assessment.

## Quick start

```bash
# 1. Install dependencies
npm install --legacy-peer-deps

# 2. Set up environment
cp .env.example .env.local

# 3. Start dev server (Payload generates the DB schema on first run)
npm run dev

# 4. In a second terminal — seed the CMS with realistic content
npx ts-node --esm seed.ts

# 5. Visit the landing page
open http://localhost:3000

# 6. Visit the CMS admin
open http://localhost:3000/admin
```

> **Fonts:** Futura is a licensed typeface. Drop `futura-bold.woff2`,
> `futura-medium.woff2`, and `futura-book.woff2` into `/public/fonts/` before
> pixel review. Until then, Century Gothic is used as a stand-in — layout and
> spacing remain correct but glyph shapes won't match 100%.

---

## Architecture decisions

**1. Payload v3 inside the Next.js App Router**
Payload v3 runs natively inside the Next.js process — no separate CMS server.
The admin UI is served at `/app/(payload)/admin`, and the Local API is called
directly in Server Components via `getPayload({ config })`. Zero HTTP overhead.

**2. Server Components by default**
Every landing section is an `async` Server Component. `"use client"` is added
only where browser APIs are needed — Header (mega-menu state), sliders, contact
form. This keeps the JS bundle minimal and Core Web Vitals strong.

**3. Data layer isolation (`lib/cms/`)**
Components never call Payload or `fetch()` inline. All CMS access lives in
`lib/cms/*.ts` and returns strongly-typed interfaces from `types/cms.ts`.
Swapping the data source (seed → Local API → REST) touches one file per section.

**4. ISR with revalidateTag**
Pages export `export const revalidate = 60`. When an editor saves in the Payload
admin, an `afterChange` hook calls `revalidateTag('header')` (or whichever
slug changed), purging only that segment's cache instantly — stale content
never persists past 60 s in the worst case.

**5. SQLite for the assessment, Postgres for production**
`@payloadcms/db-sqlite` requires zero infrastructure. Swapping to
`@payloadcms/db-postgres` in `payload.config.ts` is a one-line change.

**6. Co-located components**
Section components live in `app/_components/sections/` (underscore = private
to the `app/` directory, not a route). The CMS data layer and shared types live
outside `app/` because they're route-agnostic and would be shared across
sub-pages as the site grows.

---

## Payload CMS content model

| Type | Slug | Description |
|------|------|-------------|
| Global | `header` | Logo, utility links, nav links, CTA |
| Global | `hero` | Headline, subheading, background image, CTA pair |
| Global | `footer` | Logo, link columns, contact info, social links |
| Collection | `programs` | 5 core major cards (carousel) |
| Collection | `events` | Upcoming events (slider) |
| Collection | `testimonials` | Graduate success stories (coverflow) |
| Collection | `admission-steps` | 5 numbered admission steps |
| Collection | `partners` | University partner panels + marquee labels |
| Collection | `news` | News article cards (carousel) |
| Collection | `media` | All uploaded images (never hardcoded paths) |

---

## Tradeoffs & what I'd improve with more time

- Wire `revalidateTag()` calls in Payload `afterChange` hooks for instant cache purge.
- Add Framer Motion for the Graduate Success coverflow, marquee ribbons, and
  the 3D partner panel transitions per the Figma prototype.
- Add Playwright + Percy visual regression tests to lock in pixel accuracy.
- Full i18n (EN / AR) driven from Payload using a locale field on every collection.
- Swap SQLite for Postgres and deploy Payload admin to a protected subdomain.
# coventry
