# [BRAND] — Claim Page Copy

The most important page. Where the postcard lands. This is a per-business template, populated for each contact in your batch build.

Copy only. Voice per the five reference files.

**Merge fields:** `{{business_name}}`, `{{city}}`, `{{trade}}`, `{{site_url}}` (the live pre-built site), `{{site_screenshot}}` (preview image).
**Placeholders:** `[BRAND]`, `[PHONE]`, `[VERIFY]`.

---

## Technical notes (read first)
- **Set these pages to `noindex`.** They're personalized and near-identical across thousands of businesses. Letting Google index them risks a thin and duplicate content penalty, the exact thing your SEO playbook warns about. Keep them out of search.
- **The site preview is what converts.** It must be real, load fast, and look great on a phone. Everything else supports it.
- **This is the batch template.** Build it once, populate the merge fields per contact via Claude Code, deploy. Same model as your groundworkers.pages.dev pages.

---

## SEO meta
**Title:** Your New Website | [BRAND]
**Description:** (page is noindex, so this is just for the browser tab and link previews)

---

## Section 1: Hero

**H1 (recommended):** {{business_name}}, your new website is ready.

**H1 (alternate):** We built {{business_name}} a website. Here it is.

**Subhead:** We built it for your {{city}} {{trade}} business. Take a look around. Keep it for $497 a month, or don't. No catch.

---

## Section 2: The site preview

**H2:** This is your site.

**Body:** Built for {{business_name}}, ready to go live today. Look around. It's the real thing, not a mockup.

**Button:** View your full site → {{site_url}}

> Build note: show a live preview or a large `{{site_screenshot}}` right here, above the fold. The button opens the full live site in a new tab. This single element does most of the selling.

---

## Section 3: What happens when you claim

**H2:** What happens when you claim it.

**Body:** Claim it and we put this site live on your own domain, usually the same week. Then we run your Google, your reviews, and your content. $497 a month, everything included.

- **No setup fee.** It's already built.
- **No contract.** Cancel anytime.
- **First month free** if you don't love it.

---

## Section 4: The claim action

**H2:** Ready to claim it?

**Primary button:** Claim My Site
**Secondary button:** Book a 10-minute call

**Under the buttons:** Want to talk to a real person first? Call [PHONE]. We'll answer.

> Build note: many in this audience want to talk before they buy. Keep "Book a call" and the phone number as visible as the claim button, not buried.

---

## Section 5: Quick answers

**H2:** A few quick answers.

- **What's the catch?** None. We only make money if you keep it. So we built something worth keeping.
- **What if I cancel?** Cancel anytime, the site comes down, no fees. First month's free if you don't love it.
- **Do I own it?** It's yours while you're with us. Your name, your domain.
- **What do you need from me?** A few photos and twenty minutes. We do the rest.

**Links:** More questions → FAQ. Who builds it → About.

---

## Section 6: Final nudge

**H2:** Your site's ready when you are.

**Body:** Take another look, then claim it. Costs you nothing to decide.

**Primary button:** Claim My Site
**Secondary button:** Book a call

**Under the buttons:** Or call [PHONE].

---

## Notes
- **"Usually the same week"** appears again here. Same as the How It Works page, confirm you can hit it or soften it. [VERIFY]
- **Trade and city must be accurate.** A wrong `{{trade}}` or `{{city}}` on a personalized page kills trust instantly. Validate the merge data before any batch send, the same discipline as your cold email lists.
- **If the preview can't load fast,** use a sharp screenshot instead of a live embed. A slow preview on this page costs you the claim.
