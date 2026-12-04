
# AlignSupply

![AlignSupply](public/HERO.webp)

Marketing website and lead-generation platform for AlignSupply — OEM clear
aligner manufacturing in Shenzhen (aligners, retainers, attachment templates,
treatment planning, private label).

Live: https://alignsupply.com

## Stack

- **Next.js 15** (App Router, Turbopack dev) + React 19 + TypeScript
- **Tailwind CSS 4** + shadcn/ui (Radix) components
- **Supabase** — database for enquiries, factory-call bookings, blog posts
- **DeepSeek** — AI chat assistant (`/api/chat`)
- **MDX** for the privacy page, Embla carousels, Motion animations

## Development

```bash
npm install
npm run dev        # http://localhost:3000
```

## Build & run

```bash
npm run build
npm start          # production server
```

> **Important:** this site is NOT a static export. The AI chat and the
> enquiry / factory-call forms are API routes (`src/app/api/*`) and require
> the Next.js server to be running. Do not add `output: "export"` back.

## Environment variables

Copy `.env.example` / use `.env.local` (gitignored):

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase browser key |
| `SUPABASE_SECRET_KEY` | Supabase server-only key |
| `DEEPSEEK_API_KEY` | AI chat assistant |

Without `DEEPSEEK_API_KEY` the chat returns 503; without the Supabase vars
the forms and blog fall back to empty states.

## Project layout

- `src/app/` — pages (home, products, oem-manufacturing, quality-materials,
  treatment-planning, about, guides, news, contact, privacy) + API routes
- `src/components/blocks/` — homepage/section components
- `src/components/` — shared widgets (chat, navbar, footer, modals…)
- `public/` — images, certificate scans, animation frame sequences
  (`aligners3-d*` aligner rotation, `materials/laminated` laminate loop)
- `supabase/schema.sql` — database schema

## Credits

Developed by [Kreaticx](https://kreaticx.com) · [github.com/kreajaes](https://github.com/kreajaes)

Originally based on the [mainline](https://github.com/themewagon/mainline)
template by shadcnblocks / ThemeWagon (MIT), heavily customized.
