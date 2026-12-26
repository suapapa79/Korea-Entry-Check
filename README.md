# Korea Entry Check — landing page (Line B only)

Free single-file landing page + quick 5-Gate checklist preview for **Korea Market Entry Gate Check** (v0.2.0).

**Status:** pushed to `main` · target URL `https://suapapa79.github.io/Korea-Entry-Check/` (GitHub Pages path is case-sensitive — use the repo's exact case)
**Target repo:** public GitHub repo `Korea-Entry-Check` → GitHub Pages (`main` / root)
**Cost:** $0 (GitHub Pages free plan)
**Self-contained:** this folder covers only Korea Market Entry Gate Check — no links or references to unrelated products or sites.

## Files

```
index.html        the landing page + quick 5-Gate preview (inline CSS + vanilla JS, zero external requests)
robots.txt        allow all + sitemap URL
sitemap.xml       single-URL sitemap
.nojekyll         serve files as-is on GitHub Pages
README.md         this file
```

## What the page does

- **Hero + CTA:** full pack **$19** → `https://suapapa.gumroad.com/l/korea-market-entry-gate-check` · free sample **$0+** → `https://suapapa.gumroad.com/l/korea-market-entry-5-gate-precheck`
- **The mistakes this catches:** 9 one-line gate failures (AC adapter, LED mask, whitening claim, MFDS facility registration, model-specific KC, USD 150 threshold, 2027-01-21 domestic agent, CE/FCC ≠ KC, machine-translated warnings).
- **The five gates:** Gate 1 who sells/imports · Gate 2 product clearance · Gate 3 Korean labelling · Gate 4 claims boundary · Gate 5 route, customs & money — each with the authority to ask.
- **Quick 5-Gate preview:** 7 selects (category, power, wireless, AC adapter, claims, functional-cosmetic question, route) → 5 gate rows with `APPLIES / CHECK / NEEDS INFO / NOT APPLICABLE`, a one-line reason and who to ask. Clearly labelled as a **simplified static preview** — not the full engine.
- **What's inside:** free vs full comparison table (10 gate families · 7 worked profiles · 18 dated sources · 127 unit tests · deterministic Python engine).
- **Pricing band:** Free `$0+` and Full `$19` cards with Gumroad buttons.
- **Honest limits + FAQ:** pre-market triage only, not legal advice; never says approved/certified/guaranteed clearance; **not yet verified in a live Claude Code / Claude.ai Skills / Codex upload session**; does not classify HS codes/duty; source date 2026-12-24 (KST) — re-verify.

## Privacy / zero-dependency check

- Single static HTML file. Inline CSS + vanilla JS only. **No external script, stylesheet, font, image, iframe, fetch/XHR, analytics or cookies.**
- The only outbound links are the two Line B Gumroad URLs:
  - `https://suapapa.gumroad.com/l/korea-market-entry-gate-check` ($19)
  - `https://suapapa.gumroad.com/l/korea-market-entry-5-gate-precheck` ($0+)
- The only thing stored locally is the light/dark preference (`localStorage` key `kec-theme`).
- No personal information anywhere: no name, email, phone, address, or account identifier was entered into the page.

## Run locally

```bash
cd <this deploy folder>
python3 -m http.server 8080
# open http://localhost:8080/
```

Or open `index.html` directly in a browser.

## Deploy to GitHub Pages ($0)

1. Create a new **public** repository named `Korea-Entry-Check` (the Pages URL path matches this case exactly).
2. Upload the contents of this `deploy/` folder to the repository root (`index.html`, `robots.txt`, `sitemap.xml`, `.nojekyll`, `README.md`).
3. Repository → **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)` → Save**.
4. After 1–2 minutes: `https://suapapa79.github.io/Korea-Entry-Check/`.
5. If the repo name differs from `Korea-Entry-Check`, replace the site URL in these 5 places (and keep the repo's exact letter case, since GitHub Pages paths are case-sensitive):
   - `index.html` → `<link rel="canonical" href="...">`
   - `index.html` → `<meta property="og:url" content="...">`
   - `index.html` → JSON-LD `"url"` (WebPage)
   - `robots.txt` → `Sitemap: ...`
   - `sitemap.xml` → `<loc>...</loc>`
6. Keep this site self-contained: do **not** add outbound links other than the two Gumroad product pages above.

## Verification (done locally, 2026-12-25)

- HTML tag balance: PASS (0 errors)
- External requests: 0 (`<script src>`, `<link rel="stylesheet">`, `@import`, `<img src="http...">`, fetch/XHR — none)
- Outbound links: only the 2 Line B Gumroad URLs
- Outbound links other than the two Gumroad product pages: 0
- PII check (email / phone / address / personal name): 0
- JS syntax check: PASS; preview logic rendered with the default example (beauty_device · USB · adapter yes · other claims · Coupang) → APPLIES/CHECK counts match the preview rules

## Disclaimer

Pre-market triage only — not legal, customs or regulatory advice. Source date 2026-12-24 (KST); fees, thresholds and rules change — re-verify with the authority named. Final decisions belong to the relevant authority, a licensed customs broker, a KC certification body or a Korean regulatory consultant.
