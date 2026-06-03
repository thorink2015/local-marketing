# Project Guide: How To Read and Use These Files

Read this first. For Claude, Claude Code, or any new chat. You can paste it as project instructions or keep it as a file at the repo root.

This project is your operation hub. It holds three bodies of work:
1. **The Agency** (your own brand): the local marketing site you are building now.
2. **Reusable systems**: the SEO playbook, the master plan, the voice files.
3. **Client builds**: Groundwork Solutions and Revolt Energy. Each is a full, proven optimized-website build system you can copy from.

---

## How to use these files (rules)

- **Authority.** Client-specific files override general ones for that client. The newest "lock" or "v#" wins.
- **Reference convention (Claude Code).** Use `@path/to/file`. Read the relevant files before writing anything.
- **Workflow.** Copy first, then HTML, then verify. One page at a time. The user types "next" to advance.
- **Voice.** Load the voice files (agency) or the client's Content Style Guide (Groundwork, Revolt) before writing copy. No em-dashes, no double hyphens, sentences 20 words max, banned words honored.
- **Honesty.** New brands. No fake reviews, years, counts, or rankings. Resolve every `[VERIFY]` and `[CONFIRM]` before publish.
- **Conflicts.** Each client's Page Prompt Templates doc lists a priority order. Follow it, and flag any conflict in a note before writing code.

---

## File map

### A. The Agency (the local marketing site)
Build files. Start here for the agency.

- **CLAUDE.md** — the build brief for Claude Code. Read first for the agency build.
- **reference/business-context.md** — what the agency does, the offer, the guarantee, the audience. Source of truth for the agency's facts.
- **reference/voice-tone.md** — how the agency sounds. Load before writing any agency copy.
- **reference/voice-vocabulary.md** — words to use, banned words, repeated hooks, microcopy.
- **reference/voice-humor.md** — where humor fits and the register. Needs your real lines to finish.
- **reference/voice-beliefs.md** — the brand's opinions. Confirm them as yours.
- **reference/design-system.md** — locked design tokens, fonts, color, components. `site/styles.css` is its implementation. Match it exactly.
- **reference/master-plan.md** — the phases and the post-launch improvement loop.
- **reference/local-seo-playbook.md** — the services the agency sells and the SEO and build method. Use for content and technical SEO.
- **copy/*.md** — finished copy for each page (home, how-it-works, what-you-get, pricing, results, about, faq, claim, contact). Build verbatim. Do not rewrite.
- **site/index.html + site/styles.css** — the built Home page. The pattern every other page reuses.

### B. Reusable systems (cross-client)
- **Local_SEO_Playbook__Claude_Code_Workflow.md** — Google Business Profile, reviews, service pages, blog posts, skills, deploy. The method behind every site.
- The agency voice files — use these for the agency. For clients, use that client's Content Style Guide instead.

### C. Client: Groundwork Solutions (excavation, NorCal, GHL build)
- **groundwork-website-copy.md** — full site copy.
- **Groundwork_Solutions_GHL_Website_Build_Standards__Master_Reference_Guide.md** — the GHL HTML and CSS build standards. The build template.
- **GoHighLevel_Custom_HTML_and_CSS_Build_Standards_for_Groundwork_Solutions.md** — gw- prefix, scoped CSS rules.
- **01-URL-and-Linking-Map.md** — site map, cross-links, CTAs, breadcrumbs.
- **02-Brandbook.md** — colors, type, spacing, buttons, icons, microcopy.
- **03-Menu-and-Footer-Standards.md** — global header and footer.
- **04-Icon-Set-Spec.md** — inline SVG icon rules.
- **05-Content-Style-Guide.md** — voice, banned words, sentence patterns.
- **06-Page-Build-Roadmap.md** — build order.
- **07-SEO-Meta-and-Schema.md** — head, meta, JSON-LD per page type.
- **08-Page-Prompt-Templates.md** — the master build prompt, per-page prompts, and conflict order. The reusable master template for building pages.
- **Groundwork_Solutions__Brand_and_Website_Standards_Guide.md** — consolidated standards.

### D. Client: Revolt Energy (solar, NorCal, GHL build)
- **Revolt_Energy__Brand_Foundation.md** — brand system (colors, type, logo, positioning).
- **Revolt_Energy__01_URL_and_Linking_Map.md** — site map and links.
- **Revolt_Energy__03_Menu_and_Footer_Standards.md** — global header and footer.
- **Revolt_Energy__05_Content_Style_Guide.md** — voice and writing rules.
- **Revolt_Energy__06_Page_Build_Roadmap.md** — build order and phases.
- **Revolt_Energy__07_SEO_Meta_and_Schema.md** — head, meta, schema, per-page titles.
- **Revolt_Energy__08_Page_Prompt_Templates.md** — Copy then HTML then Verify master prompts, plus per-page templates.
- **Revolt_Energy__v3_Design_Lock.md** — the locked design.
- **Revolt_Energy__Global_Footer.html** — the footer code.
- **Revolt_Energy__Stage_3_GBP_Migration_Plan.md** — Senior Energy Group to Revolt migration.
- **Research (read before any solar claim):**
  - **Revolt_Energy_Market_Reality_Check...md** — the real 2026 numbers.
  - **Revolt_Energy__NorCal_Solar_Competitor_and_Keyword_Landscape_Analysis.md** — competitors and keywords.
  - **Revolt_Energy_Marketing_Compliance_and_Disclosures...md** — the compliance rules. This governs every solar claim. Read it first.

### E. Outbound (excavation cold email)
- **Excavation_Cold_Email_Batch_Workflow...md** — discovery, dedup, batch output.
- **Excavation_Contractor_Website_Audit_Methodology...md** — how to audit a site for the cold pitch.

---

## Where the reusable "master template" lives
You asked for the master template for optimized websites. In this project it is:
- **Page Prompt Templates** (Groundwork 08, Revolt 08): the master build prompts, per-page templates, and the priority and conflict system.
- **Build standards** (Groundwork Master Reference + GHL CSS standards): the GHL build patterns.
- **The agency design system**: `design-system.md` + `site/styles.css` + `CLAUDE.md` for the static build.

If you have a different, separate master template in another project, it is not reachable from here. See "Bringing files from another project" below.

---

## Missing or to add to this project
- **The A2P-passed Privacy and Terms template.** Not a file here. It lives in past chats. Grab `privacy.html` / `terms.html` and add it:
  - Groundwork adaptation: chat "Site clearing and removal tasks investigation"
  - Revolt rebuild to A2P standard: chat "Building website in GHL with research analysis"
- **Assets:** logo (light and dark), Groundwork proof screenshots (before and after if possible), an owner photo, any other shareable build screenshots.
- **Fonts:** self-hosted Cabinet Grotesk and Satoshi woff2 for production.
- **Config (not files):** the booking link, the checkout link, and the Make.com webhook for the contact form.

---

## Duplication to clean up
The agency files exist twice: the loose `Local_Marketing_Brand__*` files, and the organized bundle (`reference/`, `copy/`, `site/`, `CLAUDE.md`). Keep one set as canonical. The bundle is the cleaner choice. Remove the loose duplicates so Claude does not reference stale copies.

---

## Bringing files from another project
Each Claude project is a separate, sealed memory space. Claude cannot read files or chats from a different project. To move something in: open the other project, find the file, download it or copy its text, then upload or paste it into this project (or the repo). There is no automatic transfer.
