# [BRAND] — Design System

Lock this before any build. Refined minimalism, Apple-like restraint. Distinctive through precision, not decoration.

Placeholders: `[BRAND]`. Two taste calls for you at the end.

---

## Aesthetic direction (one line)
Lots of space. One confident accent. Precise type. Real work shown in clean device frames. Nothing on the page that doesn't earn its spot.

---

## 1. Typography

**Recommended pairing (self-host woff2 from Fontshare, free):**
- **Display / headings:** Cabinet Grotesk, weight 700
- **Body / UI:** Satoshi, weights 400, 500, 700

Why not Inter, Roboto, or Space Grotesk: they read clean but generic, and Space Grotesk is already on your Revolt build. This pairing stays clean and Apple-like while looking deliberately designed.

**Neutral alternate (if you want maximum Apple-plain):** Geist for both display and body.

**Type scale (desktop, 16px base):**
| Use | Size | Weight | Line height | Letter spacing |
|---|---|---|---|---|
| Hero H1 | 56px | 700 | 1.05 | -0.02em |
| H1 | 44px | 700 | 1.10 | -0.02em |
| H2 | 32px | 700 | 1.15 | -0.01em |
| H3 | 24px | 500 | 1.20 | 0 |
| Lead | 20px | 400 | 1.50 | 0 |
| Body | 17px | 400 | 1.60 | 0 |
| Small | 15px | 400 | 1.50 | 0 |
| Eyebrow | 13px | 500 | 1.40 | 0.08em, uppercase |

Mobile: hero 38px, H1 32px, H2 26px, body 17px. Max 4 font weights total across the site.

---

## 2. Color

Dominant neutral, one sharp accent used decisively. No second accent.

| Token | Hex | Use |
|---|---|---|
| Ink | #0B0B0C | Headings, primary text, dark surfaces |
| Paper | #FFFFFF | Default background |
| Off-white | #F6F6F4 | Alternating section background |
| Grey 700 | #4A4A4F | Secondary text |
| Grey 400 | #9A9AA0 | Muted text, captions |
| Line | #E7E7E4 | Borders, hairlines |
| Accent | #059669 | Buttons, fills, large accent text (white label) |
| Accent Dark | #047857 | Links and small accent text on Paper |
| Accent Tint | #ECFDF5 | Subtle accent backgrounds |

**Contrast rule (same discipline as your other brands):** white bold text on Accent passes AA at button sizes. For small accent text or links on Paper, use Accent Dark (passes AA normal). Never put small green text on white with the lighter Accent.

**Accent alternates (ties to your logo, pick one):**
- Green (recommended): #059669 / #047857. Reads growth, go, calls.
- Blue: #2563EB / #1D4ED8. More conservative, trust.
- Amber: #D97706 / #B45309. More energy, warmth.

---

## 3. Spacing and layout

- **Grid:** 8px. Scale: 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 120, 160.
- **Section padding:** 120px top and bottom desktop (hero up to 160), 64 to 80 mobile.
- **Container max width:** 1120px.
- **Text measure:** 680px max for readable paragraphs.
- Generous whitespace is the rule, not the exception.

---

## 4. Icons

- **Set:** Lucide. One set, one style, no mixing.
- Line icons, 1.5px stroke, `currentColor`, inline SVG.
- Sizes: 20, 24, 32.

---

## 5. Components

**Buttons**
- Primary: Accent fill, white 500 label, radius 12px, height 52px, padding 0 24px. Hover: darken to Accent Dark, lift 1px, soft shadow. Focus: 2px Accent ring.
- Secondary: transparent fill, 1.5px Ink border, Ink label. Hover: Off-white background.
- Text link: Accent Dark, underline on hover.

**Cards**
- Background Paper, 1px Line border, radius 16px, padding 32px.
- Soft shadow (see Depth). Apple-like lift, not the flat industrial look from Groundwork.

**Inputs**
- 1px Line border, radius 12px, padding 14px 16px, Body size.
- Focus: 2px Accent ring, border goes Ink.

**Header**
- Sticky, translucent white with blur (Apple-like glass), 1px bottom Line.
- Logo left. Four links plus one Accent "Claim My Site" button right. Mobile hamburger.

**Footer**
- Paper or Ink. Logo, short links, contact, muted small text.

---

## 6. Depth and detail (the Apple feel)

Soft, low, diffuse shadows. Hairline borders. Rounded corners. Subtle layering.
- shadow-sm: 0 1px 2px rgba(11,11,12,0.04)
- shadow-md: 0 4px 16px rgba(11,11,12,0.06)
- shadow-lg: 0 12px 40px rgba(11,11,12,0.08)

No harsh drop shadows. No heavy gradients. Section separation comes from the Paper / Off-white alternation, not loud color blocks.

---

## 7. Motion

Subtle and purposeful. Easing cubic-bezier(0.22, 1, 0.36, 1). Durations 200ms micro, 300 to 350ms entrances.
- Hero: one staggered fade-up on load (opacity 0 to 1, translateY 12px to 0), delays 0, 80, 160ms.
- Scroll: gentle reveal once per element.
- Hover: subtle lift on cards and buttons.
- No bounce, no parallax overload, no autoplay.

---

## 8. Imagery

- **Show the work.** Screenshots of sites you built, in clean laptop and phone frames.
- Real photos of you and real businesses. No cheesy stock people.
- AVIF or WebP, sized per use, lazy-loaded below the fold.
- Budgets: hero under 250KB, above-the-fold total under 300KB, page under 1.5MB.

---

## 9. Performance (non-negotiable)

- Static site generation. Minimal JavaScript.
- Self-host fonts as woff2, `font-display: swap`, preload the display font.
- Lazy-load below-fold images.
- Target: Lighthouse mobile 90+, same bar as your SEO playbook.

---

## 10. The don't list

- No Inter, Roboto, Arial, or system fonts as the brand face.
- No purple-on-white or rainbow gradients.
- No more than one accent color.
- No more than 4 font weights total.
- No carousels or sliders.
- No autoplay video or audio.
- No harsh shadows or shadow overload.
- No clip-art or mixed icon styles.
- No clutter. If a section doesn't earn its space, cut it.

---

## Decisions for you
1. **Font pairing:** Cabinet Grotesk + Satoshi (recommended, distinctive but clean) or Geist (maximum Apple-plain).
2. **Accent color:** Green (recommended), Blue, or Amber. This should match your eventual logo.

Both tie to the brand name and logo, still open. We can build with the recommended defaults and swap later, same as we've done with `[BRAND]`.
