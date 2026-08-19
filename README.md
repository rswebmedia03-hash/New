# RS Webmedia — Agency Website

A premium, responsive marketing website for RS Webmedia, built with Next.js 14
(App Router), TypeScript, Tailwind CSS, and Framer Motion.

## Tech Stack

- **Next.js 14** (App Router) + **React 18** + **TypeScript**
- **Tailwind CSS** for styling, with a custom design token system
- **Framer Motion** for scroll reveals, page transitions, and micro-interactions
- **Embla Carousel** for the testimonials slider
- **React Hook Form + Zod** for validated forms
- **next-themes** for light/dark mode
- **lucide-react** for icons

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Run the dev server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000).

### 3. Build for production

```bash
npm run build
npm run start
```

> **Note:** The build fetches Inter, Manrope, and JetBrains Mono from Google
> Fonts at build time via `next/font/google`. Make sure the build machine has
> internet access (this is true of most CI/CD and hosting providers,
> including Vercel, by default).

## Project Structure

```
app/                     Routes (App Router)
  layout.tsx             Root layout: fonts, theme, nav, footer, metadata
  page.tsx                Home page
  about/                 About page
  services/              Services page (all services, deep-linkable by #slug)
  portfolio/             Portfolio page with filters + case study modal
  pricing/               Pricing page
  process/               Process page
  testimonials/          Testimonials page
  blog/                  Blog index
  blog/[slug]/           Individual blog post (SSG)
  contact/               Contact page with validated form
  privacy-policy/        Privacy Policy
  terms-and-conditions/  Terms & Conditions
  not-found.tsx          Custom 404
  loading.tsx            Global route loading state
  sitemap.ts             Dynamic XML sitemap
  robots.ts              robots.txt
  globals.css            Design tokens & utility classes

components/
  layout/                Navbar, Footer, ThemeProvider/Toggle, ScrollToTop, CookieConsent
  home/                   Home-page-only sections (Hero, ClientLogos, etc.)
  shared/                 Sections reused across multiple pages
                          (PortfolioGrid, PricingSection, FAQSection,
                          ProcessTimeline, TestimonialsSlider, ContactForm,
                          BlogList, Icon, PortfolioCard)
  ui/                     Small primitives (Button, SectionHeading, AnimatedCounter)

lib/
  data.ts                 All site content: services, portfolio, pricing,
                          testimonials, blog posts, team, FAQs, stats
  metadata.ts             Helper for building per-page SEO metadata
  utils.ts                 `cn()` class merger, `slugify()`

types/index.ts            Shared TypeScript types
```

## Editing Content

Almost all site copy lives in **`lib/data.ts`** — services, portfolio
projects, pricing plans, testimonials, FAQs, blog posts, team members, and
site-wide details (email, phone, address, social links). Update this file to
change content without touching component code.

Company-wide settings (name, tagline, contact info, social links) are in the
`siteConfig` object at the top of that file.

## Images

This build uses CSS gradients and generated initials in place of real
photography/screenshots so there are no missing-image placeholders. To swap
in real assets:

1. Add images to `public/images/portfolio`, `public/images/team`,
   `public/images/logos`, or `public/images/blog`.
2. Reference them with Next.js's `<Image />` component for automatic
   optimization, lazy loading, and responsive sizing.
3. Add an Open Graph cover image at `public/images/og-cover.png` (1200×630)
   — it's already referenced in `app/layout.tsx` metadata.

## Contact Form

The contact form (`components/shared/ContactForm.tsx`) validates input with
Zod and currently **simulates** submission (logs to the console and shows a
success state). To send real emails, wire it up to a service such as:

- [Resend](https://resend.com) or [Postmark](https://postmarkapp.com) via a
  Next.js Route Handler (`app/api/contact/route.ts`)
- A form backend like [Formspree](https://formspree.io)

Replace the `onSubmit` handler's `console.log` with a `fetch()` call to your
chosen endpoint.

## SEO

- Per-page metadata (title, description, Open Graph, Twitter cards, canonical
  URLs) is generated via `lib/metadata.ts` / `buildMetadata()`.
- Structured data (JSON-LD) is included for the organization (root layout)
  and each blog post.
- `app/sitemap.ts` and `app/robots.ts` generate `/sitemap.xml` and
  `/robots.txt` automatically from your routes and blog posts.
- Update `siteConfig.url` in `lib/data.ts` to your real production domain
  before deploying — metadata, canonical URLs, and the sitemap all derive
  from it.

## Deploying to Vercel

1. Push this project to a GitHub/GitLab/Bitbucket repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Vercel auto-detects Next.js — no configuration needed. Click **Deploy**.
4. Once deployed, update `siteConfig.url` in `lib/data.ts` to match your
   production domain and redeploy for accurate SEO metadata.

Alternatively, from the CLI:

```bash
npm install -g vercel
vercel
```

## Accessibility & Performance Notes

- Dark mode respects system preference and is togglable via the navbar.
- `prefers-reduced-motion` is respected globally (see `globals.css`).
- All interactive elements have visible focus states and ARIA labels.
- Images should use `next/image` once real assets are added, for automatic
  lazy loading and optimization.
- Run `npm run build` and check the Vercel Analytics / Lighthouse report
  post-deploy to verify performance scores.

## License

This codebase was generated for RS Webmedia and is yours to use, modify, and
deploy as needed.
