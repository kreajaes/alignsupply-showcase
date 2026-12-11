# AlignSupply — OEM Clear Aligner Manufacturing Platform

**Live:** [https://alignsupply.com](https://alignsupply.com)

![AlignSupply homepage hero](./public/alignsupply.webp)

Marketing website and lead-generation platform for **AlignSupply**, a
Shenzhen-based OEM manufacturer of clear aligners, retainers, attachment
templates, and digital treatment planning (LingOral) for dental clinics,
laboratories, and private-label aligner brands.

Built with **Next.js 15 (App Router)**, **React 19**, and **TypeScript**, with
server-side lead capture, an AI sales assistant, and a fully responsive
mobile experience.

---

## Pages

| Route | Purpose |
|---|---|
| `/` | Home — interactive hero, product panels, OEM & private label, Treatment Planning banner, How it works, Inside the factory, Quality & Materials, How to order, About, certifications marquee, testimonials, FAQ, contact & quote form, latest news |
| `/products` | Clear Aligners, Retainers, and Attachment Templates — MOLEKUR material specs, checklists, photo galleries, and digital planning workflow |
| `/oem-manufacturing` | OEM capabilities, desktop bento Production workflow, scroll-stacked factory step deck with photo/video media, quality checks, and document gallery |
| `/treatment-planning` | Video hero, LingOral planning workflow, photo carousel, 48-hour turnaround, and FAQs |
| `/quality-materials` | Layer-by-layer frame animation, Material system cards (Pro, Pro S+, Express, Template E, Express Template), pre-dispatch QC inspection record |
| `/about` | Company story, factory stats, workspace mosaic, certificates & reports gallery, and booking/quote CTAs |
| `/contact` | Direct contact channels, live working-hours status, and the full enquiry/quote form |
| `/guides` | Buyer guides and FAQ accordions for clinics, labs, and aligner brands |
| `/news` & `/news/[slug]` | Supabase-backed articles with categories, hero images, related-post carousel, and share actions |
| `/privacy` | Privacy policy and data-handling details |
| `/sitemap.xml`, `/robots.txt` | Dynamic sitemap (static pages + published articles) and crawler rules |

---

## Key Features

### 1. AI Chat Assistant (`/api/chat`)
- Powered by **DeepSeek** via a server-side route (the API key never reaches the browser).
- Domain-scoped system prompt covering AlignSupply products, **MOLEKUR** materials and thicknesses, OEM/private-label services, **LingOral** treatment planning, STL file requirements, certifications, production capacity, and DHL shipping timelines.
- **Conversational actions:** answers exact buyer questions concisely, provides clickable **Request a quote** links (`#contact`), and can launch the **Book a factory video call** modal directly from the chat.
- Floating chat card with quick-start suggestions, key factory metrics, typing/loading states, and automatic pausing of background media / hiding of the mobile tab bar while open.

### 2. Free Quote & Enquiry Flow (`/api/enquiry/confirm`)
- Shared enquiry form on the Home and Contact pages with:
  - Searchable country selector (with flags and keyboard/Esc support)
  - Seven enquiry topics (pricing, STL manufacturing, planning + manufacturing, planning only, OEM partnership, video call, other)
  - Estimated monthly volume and message fields
- Server-side validation, then **stores the enquiry in Supabase first** before sending:
  - Confirmation email to the prospect
  - Optional admin email copy
  - Instant **Telegram** notification to the sales team

### 3. Factory Video Tour Booking (`/api/factory-call/confirm`)
- Five-step modal (`name → phone → email → date → time slot`) with country calling codes, inline validation, and Esc/outside-click handling.
- Triggered from any `#book-factory-call` link (hero "Video Tour", chat sidebar, mobile tab bar, factory sections) or programmatically via `openFactoryCall()`.
- Persists bookings to Supabase before sending confirmation emails and Telegram alerts.

### 4. Mobile-First Responsive Design
- **Mobile bottom tab bar:** floating pill with expanding active-route indicator, AI chat shortcut, navy Video Tour CTA, and a back-to-top button with a scroll-progress ring (auto-hides while scrolling, reappears when scrolling stops).
- **Full-screen mobile drawer menu** with staggered link entrances and focus/scroll locking.
- **Recomposed mobile heroes:** top-pinned photo-switcher pills, full-width frosted copy cards (no awkward text orphans), stacked CTA buttons, and pill-shaped certification strip.
- **Stacked content layouts:** single-row factory workflow items (circular photo + number badge on the left, copy on the right), full-width cards, and touch-friendly carousels.

### 5. Interactive Galleries & Media
- **Product photo carousels** (`ProductGallery`) for Clear Aligners, Retainers, and Attachment Templates, plus related-content carousels.
- **Scroll-stacked factory step deck** (`StepDeck`): 7 stages with thumbnail switchers for photos and `.mov`/`.mp4` videos, sticky card headers, and dynamic `clip-path` overlap clipping.
- **Hero media:** crossfading photo tabs on the Home hero, autoplaying/muted/looping video hero on Treatment Planning (with `prefers-reduced-motion` pause), and subtle entrance zooms.

### 6. Desktop Bento Layouts
- **Production workflow (OEM):** sticky intro column with a tall photo card beside a 3-column bento grid (`2+1 / 1+1+1 / 2+1` spans) pairing step copy with rounded inner photos.
- **Unified sub-page heroes:** consistent `520px` border-box title cards sized to the longest copy, and an expanded uppercase desktop navigation bar with optically centered links.

### 7. Certifications, Materials & Quality
- **Home certifications marquee** and **4-column certificate grids** (About & OEM): ISO 13485 (TÜV SÜD), FDA Facility Registration, NMPA Production Licence & Registration Certificate, and the 4-page EU Declaration of Conformity (CE).
- **Material system cards** with animated 3D layer-stack graphics showing material, application, and layer structure.
- **Pre-dispatch QC record** (4-point inspection checklist with PASS badges) paired with inspection photography.

### 8. Content, SEO, Privacy & Motion
- **Blog / news:** Supabase REST + Storage (`image-blog`) integration with fallback sample content, per-article metadata, related articles, and share buttons.
- **SEO:** per-route titles/descriptions/canonicals, Open Graph support, JSON-LD-ready structure, and an hourly-revalidated dynamic `sitemap.xml`.
- **Cookie consent:** granular necessary/analytics/marketing preferences stored in 180-day cookies + `localStorage`, auto-dismissing banner, and a global `alignsupply:open-cookies` event to reopen settings.
- **Live working-hours status** (`WorkingHoursStatus`) and a floating **WhatsApp** contact pill.
- **Scroll-reveal system:** `IntersectionObserver`-driven fade/rise animations, staggered card cascades, and per-character heading swings using `cubic-bezier(0.16, 0.84, 0.3, 1)`.

---

## Tech Stack

- **Framework:** Next.js 15 (App Router) + React 19 + TypeScript
- **Styling:** Plain CSS in `src/app/globals.css` (`lml-*` landing, `lmlprod-*` shared sub-pages, `lmloem-*` OEM, `lmlqm-*` quality, `lmtp-*` treatment planning, `lmlabout-*` about, `lmlfc-*` booking modal) — no Tailwind
- **Database & storage:** Supabase (`@supabase/supabase-js` + REST) for enquiries, bookings, and blog posts/images
- **AI:** DeepSeek chat completions (`/api/chat`)
- **Email:** Nodemailer (SMTP password or Microsoft 365 OAuth2 XOAUTH2)
- **Notifications:** Telegram Bot API for instant admin alerts

---

## Development

```bash
npm install
npm run dev        # http://localhost:4701
```

## Build & Run

```bash
npm run build
npm start          # production server on port 4701
```

> **Important:** This site is **not** a static export. The AI chat, quote
> submissions, and factory-call bookings run through Next.js API routes
> (`src/app/api/*`). Do not add `output: "export"` to `next.config.ts`.

---

## Environment Variables

Create a local `.env.local` file (already gitignored — **never commit real
credentials**). Only variable names are listed below:

| Variable | Scope | Purpose |
|---|---|---|
| `DEEPSEEK_API_KEY` | Server | AI chat assistant |
| `NEXT_PUBLIC_SUPABASE_URL` | Public/Server | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (or `NEXT_PUBLIC_SUPABASE_ANON_KEY`) | Public/Server | Read-only access for blog posts |
| `SUPABASE_SECRET_KEY` (or `SUPABASE_SERVICE_ROLE_KEY`) | Server | Server-only writes for enquiries & bookings |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Server | Outgoing SMTP mail |
| `SMTP_OAUTH_CLIENT_ID`, `SMTP_OAUTH_CLIENT_SECRET`, `SMTP_OAUTH_REFRESH_TOKEN` | Server | Optional Microsoft 365 OAuth2 (used when `SMTP_PASS` is unset) |
| `SMTP_REPLY_TO`, `MAIL_FROM` | Server | Reply-to and sender addresses |
| `ADMIN_NOTIFICATION_EMAIL` | Server | Optional admin copy recipient |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Server | Instant admin booking/enquiry alerts |
| `HTTPS_PROXY` | Server | Optional outbound proxy for Telegram API |

**Graceful degradation:** without `DEEPSEEK_API_KEY` the chat returns `503`;
without Supabase or SMTP/Telegram credentials, optional notifications are
skipped cleanly while the UI remains usable.

---

## Project Layout

```text
src/
├── app/
│   ├── page.tsx                     # Home page
│   ├── products/                    # Products & galleries
│   ├── oem-manufacturing/           # OEM bento workflow + step deck
│   ├── treatment-planning/          # Video hero + LingOral workflow
│   ├── quality-materials/           # Material system + QC record
│   ├── about/                       # Workspace mosaic + certificates
│   ├── contact/                     # Contact card + quote form
│   ├── guides/                      # Buyer guides & FAQs
│   ├── news/[slug]/                 # Blog index & dynamic articles
│   ├── privacy/                     # Privacy policy
│   ├── api/                         # chat, enquiry/confirm, factory-call/confirm
│   ├── globals.css                  # Site-wide styles
│   ├── sitemap.ts & robots.ts       # SEO routes
├── components/ui/
│   ├── lilac-meadow-landing.tsx     # Home page sections & animations
│   ├── lml-chat.tsx                 # AI chat widget
│   ├── factory-call-modal.tsx       # 5-step video call booking modal
│   ├── contact-section.tsx          # Shared quote/enquiry form
│   ├── step-deck.tsx                # Scroll-stacked factory media deck
│   ├── product-gallery.tsx          # Product photo carousel
│   ├── mobile-tabbar.tsx            # Mobile bottom navigation pill
│   ├── mobile-menu.tsx              # Mobile drawer navigation
│   ├── cookie-banner.tsx            # Granular cookie consent
│   ├── whatsapp-pill.tsx            # Floating WhatsApp CTA
│   └── working-hours.tsx            # Live working-hours status
└── lib/                             # Supabase, blog, mailer, telegram, templates, countries
public/                              # Brand hero, product/factory photos, certificates, fonts
```

---

## Git Remotes — Dual Push

This repository is mirrored to a second GitHub account. Always push with:

```bash
git push origin main
```

A single push updates both configured remotes. See [PUSH-RULE.md](./PUSH-RULE.md) for details.

## Credits

Developed by [Kreaticx](https://kreaticx.com) · [github.com/kreajaes](https://github.com/kreajaes)

Landing design based on the MIT-licensed `lilac-meadow-landing` component by
Kedhareswer Naidu (https://kedhar.pages.dev), heavily customized.
