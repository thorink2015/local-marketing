# Build Instructions for Claude Code

Read this first. It has the full context and everything you need to build the rest of the site.

---

## What this is
A static marketing website for a local marketing agency. The business model:

1. We pre-build a website for a local business before they ask.
2. A postcard tells them to claim it.
3. They claim it by starting a $497 a month plan.
4. We then run their whole local presence: website, Google Business Profile, reviews, and local SEO.

The website's job is to sell that offer. Every page points to one action: claim the site, start the plan.

The audience is local business owners, contractors first, often in their 50s and 60s, often burned by an agency before. The whole brand is honest, plain, no pressure, proof over promises.

---

## Your job
The Home page is already built. It lives at `site/index.html` and `site/styles.css`, and it locks the design system. Build the remaining pages on the exact same system, reusing the shared CSS, header, and footer. Then prep the repo for GitHub and Vercel.

Do not rewrite the copy. It is finished and written in the brand voice. Implement each page from its copy deck in `/copy`.

---

## Repo structure
```
local-marketing-site/
  CLAUDE.md                 <- this file
  README.md
  reference/                <- read all of these before building
    voice-tone.md
    voice-vocabulary.md
    voice-humor.md
    voice-beliefs.md
    business-context.md
    design-system.md        <- the locked design tokens and rules
    master-plan.md          <- the overall plan and the improvement loop
    local-seo-playbook.md   <- the services and SEO method (informs content + technical SEO)
  copy/                     <- finished page copy, build each page from these
    home.md  how-it-works.md  what-you-get.md  pricing.md
    results.md  about.md  faq.md  claim.md  contact.md
  site/                     <- the build
    index.html              <- Home, the pattern for all pages
    styles.css              <- shared design system, reuse on every page
```

---

## Pages to build
Each page is its own file in `/site`, built from its copy deck, reusing `styles.css`, the header, and the footer from `index.html`.

| File | Build from | Notes |
|---|---|---|
| how-it-works.html | copy/how-it-works.md | Process page |
| what-you-get.html | copy/what-you-get.md | Value of each deliverable |
| pricing.html | copy/pricing.md | One price card, comparison table |
| our-work.html | copy/results.md | Title it "Our Work," not "Results." Asset-dependent, needs real screenshots |
| about.html | copy/about.md | Personal, fill bracketed bio |
| faq.html | copy/faq.md | Add FAQPage JSON-LD schema |
| claim.html | copy/claim.md | Per-business TEMPLATE with merge fields. Set noindex |
| contact.html | copy/contact.md | 4-field form to a Make.com webhook or email service |
| privacy.html, terms.html | user's ProClean A2P templates | Adapt the user's existing A2P-passed templates. Swap business identifiers only, preserve structure. Not in this bundle, user provides |

---

## Build rules (match index.html exactly)
- Reuse `styles.css`. Do not invent new tokens or colors. If a page needs new CSS, add it to `styles.css` under a clearly commented section.
- Reuse the exact header and footer markup from `index.html` on every page. Set the active nav link per page.
- Reuse the components already in the Home page: `.btn-primary` / `.btn-secondary`, `.card`, `.step`, sections (`.sec-off` / `.sec-ink` / `.sec-tint`), the `.reveal` scroll animation, the FAQ accordion, the mobile menu. Reuse the same JS.
- Fonts: Cabinet Grotesk (display) + Satoshi (body). The Home page loads them from the Fontshare CDN. For production, self-host them as woff2, add `font-display: swap`, and preload Cabinet Grotesk. Replace the CDN link.
- One accent color: green `#059669`, dark `#047857`. One icon set: Lucide, 1.5px stroke, `currentColor`, inline SVG.
- Mobile-first responsive. Generous spacing. Soft shadows. Subtle motion. Keep the `prefers-reduced-motion` fallback.
- Accessibility: AA contrast, visible focus states, aria on the accordion and menu, real alt text on images.

---

## Navigation and links
The Home page currently uses anchor links (`#how`, `#what`, etc.) for its teaser sections. As the site becomes multi-page:
- Point the header and footer nav to the dedicated pages: `how-it-works.html`, `what-you-get.html`, `pricing.html`, `our-work.html`, `about.html`, `faq.html`, `contact.html`.
- Keep the Home teaser sections, but their "learn more" links go to the matching deep page.
- The primary CTA everywhere (`Claim My Site`) points to the claim flow. `Book a free call` points to the calendar link.
- Use relative paths. Add a canonical tag to every page.

---

## SEO and technical
- Static site generation. Fast. Target Lighthouse mobile 90+ (same bar as the SEO playbook).
- Per-page SEO title and description are inside each copy deck. Implement them.
- `claim.html`: set `noindex`. These pages are per-business and near-identical across thousands of contacts. Indexing them risks a thin and duplicate content penalty.
- `faq.html`: add FAQPage JSON-LD.
- Add Organization JSON-LD on the Home page for the agency.
- Images: AVIF or WebP, lazy-load below the fold. Budgets: hero under 250KB, above the fold under 300KB, page under 1.5MB.
- Add `sitemap.xml` (exclude claim pages) and `robots.txt`.

---

## Claim-page batch build (the growth engine)
`claim.html` is a template with merge fields: `{{business_name}}`, `{{city}}`, `{{trade}}`, `{{site_url}}`, `{{site_screenshot}}`. Populate one per business via a script. This is the same model as the existing groundworkers.pages.dev pages. Validate the merge data before any batch, a wrong city or trade kills trust on sight. noindex all of them.

---

## The voice (non-negotiable)
Read `reference/voice-tone.md`, `voice-vocabulary.md`, `voice-humor.md`, `voice-beliefs.md`, and `business-context.md` before writing or adjusting any copy.
- Plain, owner to owner, honest, numbers over adjectives, no pressure.
- No em-dashes, no double hyphens. Use commas and periods.
- Sentences 20 words max. Active voice.
- Honor the banned-words list in `voice-vocabulary.md`.

## Honesty rules (new brand)
- No fake longevity, reviews, client counts, or "voted number one."
- No guarantees of rankings or lead numbers. Nobody honest can promise those.
- Do not publicly advertise review filtering or "catching bad reviews." The public copy says we ask for reviews, reply to them, and route unhappy customers to the owner privately. The internal gate workflow stays internal.

---

## Open decisions (use the defaults, swap when the user confirms)
- **Brand name and .com:** placeholder `[BRAND]`. Recommended pick: "On The Map." Alternates: Found Local, Curb, Main Street Marketing.
- **Fonts:** Cabinet Grotesk + Satoshi (default) or Geist (neutral alternate).
- **Accent color:** green (default), blue, or amber.
All three tie to the eventual logo.

---

## Fill before launch (the [VERIFY] checklist)
Search the copy for `[VERIFY]`, `[CONFIRM]`, `[BRAND]`, `[PHONE]`, `[EMAIL]`. Nothing ships until these are real.

- [ ] Brand name and .com domain
- [ ] Phone and brand email
- [ ] Price confirmed (default $497)
- [ ] Founder name, location, bio, and the real "why I started this" story
- [ ] Logo (light and dark versions)
- [ ] Font choice and accent color locked
- [ ] Groundwork proof: real screenshot, live link, before and after if possible
- [ ] Any other shareable builds for the Our Work gallery
- [ ] Billing setup (how they pay, the checkout link)
- [ ] Calendar link for "Book a call"
- [ ] Make.com webhook or email service for the contact form
- [ ] Business hours and service area
- [ ] Turnaround claim "usually the same week," confirm or soften
- [ ] Ads add-on: confirm it is offered and how it is priced
- [ ] Privacy and Terms: adapt the ProClean A2P templates

---

## Deploy (GitHub then Vercel)
1. Push this repo to GitHub (private).
2. Vercel: import the repo. Framework preset: Other or Static (or port to Next.js or Astro if you prefer components). Deploy.
3. Custom domain through Vercel or Namecheap, point DNS.
4. Confirm claim pages are noindex. Confirm sitemap and robots are live.
5. Run Lighthouse on mobile for each page, iterate to 90+.
