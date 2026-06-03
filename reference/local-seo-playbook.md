# Local SEO Playbook — Claude Code Workflow

A condensed reference for ranking local businesses on Google. Covers Google Business Profile, reviews, service pages, localized blog posts, and the automation skills that tie it all together.

---

## The Four Pillars

1. **Google Business Profile (GBP)** — the map pack and listing optimization
2. **GBP Posting** — converts existing views into clicks and calls
3. **Reviews** — quantity, velocity, and a filtering gate
4. **Localized Pages** — service pages (money keywords) + blog posts (intent-adjacent keywords)

General SEO competes globally. Local SEO competes with the business down the street. The barrier is far lower. GBP alone averages 1,200 free views per month per profile.

---

## Pillar 1: Google Business Profile

### What you cannot control
Proximity. Google shows the searcher whatever business is closest. No optimization fixes distance. Service-area businesses (plumbers, photographers) get more reach than fixed-location ones (barbers) because the customer does not care how far the provider drives.

### What you can control (the 4 levers)
These four fields decide roughly 80% of local ranking.

| Lever | Detail | Max |
|---|---|---|
| Primary category | Most important single ranking field. Pick wrong and SEO tanks. | 1 |
| Secondary categories | Add the relevant ones competitors use | 9 |
| Services | Each service is a separate exposure surface | 30 to 50 |
| Service areas | Cities reachable within ~2 hours drive | 20 |
| Reviews | Volume + velocity (covered in Pillar 3) | no cap |

### How to populate (Claude Code)
1. Open a folder for the project. Create `gbp-setup.md` with the GBP setup prompt template.
2. Prompt Claude: read `@gbp-setup.md` and reference the client URL. Claude scrapes the site, finds top competitors, and outputs a full categories + services + service areas brief.
3. Validate winning service keywords in Semrush. Search each as `{service} {primary city}`. Drop any that return zero volume. Keep the ones with real search demand.

### Other profile fields
- **Products**: do not increase impressions. They increase click-through and conversion. Worth filling in for the conversion lift.
- **Hours**: Google deprioritizes profiles outside listed open hours. If you have AI receptionist coverage, set 24/7.
- **Photos**: 100+ photos can lift call volume by ~520%. Genuine photos only. Stock kills trust.
- **Identity attributes**: woman-owned, LGBTQ+ friendly, etc. Small click lift.

### The BS test (suspension risk)
Google bans profiles aggressively. Do not:
- Fake the address (UPS box, PO box, coworking, shared office)
- Stack multiple GBPs at the same address
- Pass a home office as a visible storefront
- Add categories or service areas you cannot actually service
- Pick random cities you do not serve

When in doubt, leave it out. Play the long game.

### Citations
Third-party listings (Yelp, Facebook, Bing, BBB, Yellow Pages) that mirror your name, address, phone. Google cross-references these as trust signals. Manual setup takes a day or two. Semrush has a Local Listings tool that automates it.

### Multiple GBPs
More profiles = more reach, but each must be high-quality with real reviews. Diluting reviews across thin profiles backfires. Only scale GBPs if you can also scale review velocity.

---

## Pillar 2: GBP Posting (Automated)

### What posting actually does
Posts do not directly add impressions. They:
- Lift CTR on existing views (more calls, more clicks to site)
- Signal active business (no posts in 3 months = Google assumes closed)
- Can surface in Google AI overview feeds
- Trigger the yellow keyword-match badge on Maps when a post matches the searcher's query

### The automation flow
Claude Code → Make.com webhook → Google Business Profile (post auto-publishes)

Make.com is the bridge because the official GBP API has a 10 to 14 day approval wait. Make connects instantly.

### Voice references (critical)
Default AI posts read as slop. Fix this by adding a `reference/` folder with:
- `humor.md`
- `tone.md`
- `vocabulary.md`
- `beliefs.md`
- `business-context.md`

Populate by pasting LinkedIn posts, emails, sales call transcripts, or any existing writing. Prompt Claude to extract patterns into each file. Future prompts reference these so output sounds like the owner, not GPT.

### The post prompt
"Read `@gbp-posts.md` and reference `@reference/*.md`. Generate one post and send it to the make.com webhook at `{url}`."

Stock images are last resort. Better: client-supplied photos, or generate via fal.ai or similar.

---

## Pillar 3: Reviews Engine

### The two thresholds
1. **10 reviews minimum** before Google shows your profile with any consistency
2. **Velocity** — roughly 8 new reviews per month signals active business

A 4.7 to 4.9 star average outperforms a perfect 5.0 because users distrust perfection.

### The three-part engine

**Part 1: Ask.** Most owners never ask. Automate via CRM after job completion (email + text).

**Part 2: Gate.** Never send unhappy clients to Google. Build a 2-question Next.js form (Claude Code prompt):
- "1 to 5, how likely are you to refer us?"
- "Any feedback?"

Routing logic in the Claude prompt:
- 1 to 3 stars → send to a Make.com webhook → Slack alert to owner (handle privately, offer refund, recover the relationship)
- 4 to 5 stars → redirect to the GBP review link (`Get more reviews` button in GBP gives you the URL)

**Part 3: Reply.** Make.com scenario watches for new GBP reviews:
- 4 to 5 star reviews → AI drafts reply → auto-post back to GBP
- 1 to 3 star reviews → notify owner, do not auto-reply (AI replies to angry customers escalates)

---

## Pillar 4: Localized Pages

Two page types. Different intent. Different keyword strategy.

### Service pages (money keywords)
Transactional intent. Searcher wants to buy. Example: "emergency plumbing Toronto".

**The matrix strategy.** Zip services × cities:
- emergency plumbing Toronto, emergency plumbing Mississauga, emergency plumbing Brampton...
- drain cleaning Toronto, drain cleaning Mississauga...

Aim for 10 to 400 pages. Higher = more risk of thin content penalty. Each page needs unique content, not just a city name swap.

### Localized blog posts (intent-adjacent keywords)
Informational intent. Searcher is researching. Example: "best wedding venues in Toronto" for a wedding photographer.

Reach customers earlier in the buying cycle. Even if they do not convert, Facebook Pixel + Google Tag track them for remarketing.

### Keyword research in Semrush
Tool: **Keyword Magic Tool**.

For service pages: sort by **Cost per Click descending**. Keywords people pay for are keywords with buyer intent.

For blog posts: sort by **Volume**, then append the city. "wedding venues Toronto" not "wedding venues."

Avoid **keyword cannibalization**. Do not build two pages for the same keyword. "Toronto wedding venues" and "wedding venues in Toronto" are the same. "Garden wedding venues Toronto" is different.

Export keyword lists to CSV. Drop into Claude Code as the build queue.

### Keyword clusters (double-dip)
Every page should target one primary + 4 to 5 secondary keywords. Example: a page on "how to unclog a drain" should also rank for "unclog kitchen sink," "unclog bathroom sink," "slow draining sink."

Prompt: "Create a keyword cluster for this service page. Target 4 to 5 secondary keywords alongside the primary."

### The build prompt (service page)
1. Drop CSV of target keywords into the Claude Code folder
2. Pick one keyword
3. Provide a design reference: screenshot from dribbble.com of a layout you like
4. Prompt: "Create a service page for `{keyword}`. Copy the layout of this screenshot. Use static site generation."

**Critical**: always specify **static site generation (SSG)**. Not SSR (server-side rendering), not CSR (client-side rendering). Google indexes SSG fast and reliably. CSR pages will not rank, period.

### Tone
Always reference the voice files (`humor.md`, `tone.md`, etc.). Generic AI copy is the biggest reason AI-written blogs never rank. Humor and personality keep readers on page, which signals quality back to Google.

### Competitor research
Prompt: "Research the top 3 ranking pages for `{keyword}`. Pull average word count, H2 count, image count. Use those averages as targets."

---

## On-Page + Technical SEO

Used to require a full-time team. Now: two prompts.

### On-page SEO
1. Get an on-page SEO checklist (the standard SEO audit list: title tag, meta description, H1, H2 structure, alt text, internal links, external links, schema, keyword density, etc.)
2. Paste it into Claude Code. Prompt: "Optimize this page following this checklist."

### Technical SEO (Lighthouse)
1. Open the page in Chrome
2. F12 → More tools → Developer Tools → Lighthouse
3. Set device to **Mobile**. Run analysis.
4. Performance, Accessibility, Best Practices, SEO scores show
5. Expand all sections. Copy the entire diagnostic output.
6. Paste into Claude Code. Prompt: "Fix all technical SEO issues."
7. Re-run Lighthouse. Iterate until performance is 90+ on mobile.

This is the step most local sites fail on. Doing it well moves you up the rankings on its own.

---

## Skills (Reusable Automation)

Once a workflow works, package it as a Claude Code **skill** so it runs from a single command.

### Example: `/blog` skill
Prompt in Claude Code: "Create a skill called `/blog` that:
1. Pulls one keyword from `blog-keywords.csv` that has not been used yet
2. Researches the top 3 ranking pages for that keyword
3. Generates a blog post matching the average word count, H2s, images
4. Applies on-page SEO checklist
5. References `@reference/*.md` for voice
6. Uses static site generation
7. Logs the used keyword to `blog-keywords-used.md` so it never duplicates"

Repeat for `/service-page`, `/gbp-post`, etc.

To run: open new chat, type `/blog {keyword}`. Done.

---

## Deployment

Three-step pipeline. All free.

1. **GitHub** — create private repo. Prompt Claude: "Push this project to GitHub at `{repo-url}`."
2. **Vercel** — connect GitHub account. Click `Add New Project`. Set framework preset to **Next.js**. Click Deploy. ~60 seconds.
3. **Custom domain** — Vercel dashboard → Domains. Either buy through Vercel or buy at Namecheep and point DNS to Vercel.

---

## Quick Reference: Tools

| Tool | Purpose | Cost |
|---|---|---|
| Google Business Profile | Free local listing | Free |
| Semrush | Keyword research, citations | Paid (7-day trial) |
| Claude Code | All page + post generation | Paid sub or free agent builder in Antigravity |
| Make.com | Webhook bridge for GBP posts + review automation | Free tier works |
| Lighthouse (Chrome DevTools) | Technical SEO audit | Free |
| Dribbble | Design references | Free |
| GitHub | Code hosting | Free |
| Vercel | Static site hosting | Free |
| Namecheap | Custom domain | ~$10/year |

---

## Build Order (First-time Setup)

1. Claim and verify GBP (10 to 14 days for postcard verification)
2. Populate GBP via Claude Code prompt + Semrush validation
3. Add 100+ photos
4. Set up citations (1 to 2 days)
5. Build voice reference files (humor, tone, vocabulary, beliefs, business-context)
6. Set up Make.com scenarios (GBP posting + review automation)
7. Build review gate (Next.js form, deployed to Vercel)
8. Research keywords in Semrush (split into service-page CSV + blog-post CSV)
9. Build `/blog` and `/service-page` skills in Claude Code
10. Generate pages, deploy to Vercel
11. Run Lighthouse on each, iterate to 90+ mobile performance
12. Set CRM to request review after each completed job
13. Maintain: post to GBP weekly, publish 1 to 4 pages per week

---

## Failure Modes to Avoid

- Generic AI tone (no voice references) → blogs never rank
- Client-side rendered pages → Google cannot index, zero rankings
- Skipping Lighthouse → slow pages get buried
- Sending unhappy clients to Google → public 1-star reviews tank profile
- Adding fake categories/services/areas → GBP suspension
- Stopping posts for 3+ months → Google deprioritizes
- Stopping reviews after hitting 10 → velocity drops, ranking drops
- Building 400 near-identical service pages → thin content penalty
