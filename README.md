# GBP Suspension Triage Tool

**Live demo: [maplineops-gbp-triage.pages.dev](https://maplineops-gbp-triage.pages.dev)**

A free, browser-based pre-appeal diagnostic for businesses whose **Google Business Profile** has been suspended. It walks the owner through a 4-step check (business model, common risk triggers, evidence readiness, and a pre-appeal action plan) and produces a printable action plan, so they don't burn an appeal before they're ready.

No Google login, no account, no backend. Every answer stays in the browser tab.

![GBP Suspension Triage Tool, step 1: business model](docs/desktop-step1.png)

## What it does

1. **Business Model**: pick one of 6 models (storefront, service-area, home-based/hybrid, licensed trades, multi-location/franchise, newly registered/DBA) and your prior appeal history. The evidence checklist is tailored to that combination.
2. **Risk Triggers**: check the common issues behind suspensions and see which ones apply to you.
3. **Evidence Check**: a tiered checklist (primary and supporting evidence) with suggested file names for staging documents before an appeal.
4. **Action Plan**: a generated pre-appeal assessment with a readiness status, trigger diagnosis, fix steps, and evidence packet list. Copy it as a summary, download it as `.txt`, or print/save it as PDF.

A **Live Readiness** panel with an animated score ring (0–100%) updates as answers change and flags holds such as the 60-minute upload window before submitting an appeal.

## Screenshots

**Pre-appeal action plan (desktop)**

![Generated pre-appeal action plan](docs/desktop-report.png)

**Step 1 on mobile (390 px wide)**

<img src="docs/mobile.png" alt="GBP Suspension Triage Tool, step 1 on a mobile phone" width="320">

## Engineering highlights

- **Zero backend, single file.** Plain HTML, CSS, and vanilla JavaScript in one `index.html`. No framework, no build step, no database.
- **Private by design.** Answers are processed in the browser; the app has no backend and uploads nothing to a server.
- **Deterministic rules engine.** Business model + appeal history + triggers map to evidence requirements and a readiness score, so the same inputs always produce the same plan.
- **Modern Precision UI.** Shared Mapline Ops design system: Plus Jakarta Sans + JetBrains Mono, rounded elevated cards, custom inline SVG icons for each business model, and an animated SVG readiness ring.
- **Accessible.** WCAG 2.1 AA color contrast, a skip link, labeled controls, `aria-live` status updates, keyboard-operable navigation, visible `:focus-visible` rings, and 44px+ touch targets on mobile.
- **Responsive.** A desktop workbench with a sticky readiness rail; on phones the rail collapses into a compact progress strip so step 1 sits above the fold.
- **Export options.** Copy summary, download `.txt`, and a print stylesheet for Print / PDF.
- **Tested.** Checked with automated browser (Playwright) runs across input combinations for logic, console errors, mobile overflow, and touch targets.

## Run locally

```bash
git clone https://github.com/bkeiffer/gbp-suspension-triage.git
cd gbp-suspension-triage
python3 -m http.server 8000
# open http://localhost:8000
```

No dependencies to install. Any static file server works.

## Project structure

```
.
├── index.html      # The complete app (markup, styles, logic)
├── robots.txt
├── docs/           # Screenshots used in this README
├── LICENSE
└── README.md
```

## Deployment

Hosted on Cloudflare Pages as a static site. Any static host (GitHub Pages, Netlify, and similar) works the same way.

## More Mapline Ops tools

- [Progress Billing & Retainage Calculator](https://github.com/bkeiffer/progress-billing-calculator) ([live demo](https://maplineops-progress-billing.pages.dev))
- [PDF Bank Statement to CSV & QuickBooks QBO Converter](https://github.com/bkeiffer/pdf-statement-converter) ([live demo](https://maplineops-statement-converter.pages.dev))

## Disclaimer

Mapline Ops is independent and is not affiliated with, endorsed by, or sponsored by Google LLC. Google Business Profile is a trademark of Google LLC. This tool is educational self-serve preparation material, not legal advice, and does not guarantee any appeal outcome. Google's appeal process itself is free.

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
