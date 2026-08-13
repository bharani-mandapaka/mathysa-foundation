# Matsya Foundation

> Shelter in Every Storm — a Chennai monsoon relief initiative.

**🌐 Live site — [project-pmhd7.vercel.app](https://project-pmhd7.vercel.app/)**

Landing page for the **Matsya Foundation**, a humanitarian foundation based in Chennai, Tamil Nadu, that provides clothing, shelter materials, and food to families affected by monsoon flooding.

Named after Matsya, Vishnu's first avatar — the great fish who guided humanity through the primordial flood.

---

## About the project

India is the world's most flood-affected country, accounting for roughly one-fifth of global flood deaths. Chennai has flooded severely in each of the last four flood cycles; the 2015 flood alone affected 4 million people and displaced 1.8 million.

**Project Matsya** is the foundation's inaugural initiative — a monsoon-season relief programme running September through November, focused on the three things flood-affected families lose first:

| Need | What the foundation does |
| --- | --- |
| 🧥 **Clothing** | Collects clothing from apartments across Chennai, sorts by gender, age, and condition, and distributes clean, ready-to-wear items |
| 🏠 **Shelter** | Distributes protective sheets and tarpaulins that shield vulnerable homes from monsoon rain |
| 🍚 **Food** | Provides rice, dal, oil, and staples to families whose livelihoods are disrupted |

---

## Repository contents

```
.
├── index.html                              # ← the live site (current version)
├── versions/
│   ├── matsya-foundation-v1.html           # v1 — mission-led draft
│   └── matsya-foundation-v2.html           # v2 — data-led rewrite (same as index.html)
├── .gitignore
└── README.md
```

`index.html` is the page you want. `versions/` keeps both design iterations for reference.

### Version history

**v1 — mission-led.** Opens with the foundation's philosophy ("Dignity Before Charity") and the Matsya mythology. Sections: Mission, Project Matsya, How We Work, Partners, Get Involved. Includes founding stats (2026 founded, Chennai first city, Sep–Nov relief period, 2030 food & shelter goal).

**v2 — data-led.** A substantial rewrite that leads with the scale of the crisis rather than the mission statement. Adds:

- **The Crisis** — animated counters for flood deaths, flood-prone land area, displacement, and annual damage, each with its source cited
- **Chennai timeline** — 2015 → 2019 → 2021 → 2023 → 2026, framing the next monsoon as a question of *when*, not *if*
- **What Floods Take Away** — the clothing / shelter / food breakdown, each paired with a concrete cost anchor (₹400 for a blanket, ₹550 feeds 50 people)
- **Donation impact calculator** — an interactive slider that converts a rupee amount into families clothed, meals provided, homes protected, and people impacted
- **Project timeline** — Jun–Aug collect, Sep deploy, Oct–Nov active relief, Dec impact report

---

## Running it locally

No build step, no package manager, no dependencies to install. Open the file directly:

```bash
start index.html
```

Or serve it over HTTP if you prefer (needed if you later add fetch calls or routing):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Deployment

Deployed on **Vercel** at **[project-pmhd7.vercel.app](https://project-pmhd7.vercel.app/)**, served straight from `main`.

No build configuration is needed — Vercel serves `index.html` from the repo root as-is, and every push to `main` redeploys automatically.

One thing to be aware of: the files in `versions/` are also publicly reachable at their own paths (`/versions/matsya-foundation-v1.html`, `/versions/matsya-foundation-v2.html`). That's harmless, but the older draft is live on the internet alongside the current site. Add a `vercel.json` rewrite if you'd rather it weren't.

---

## Tech notes

Plain HTML, CSS, and vanilla JavaScript in a single self-contained file. The only external request is to Google Fonts.

- **Fonts** — DM Serif Display (headings) and Instrument Sans (body), loaded from Google Fonts
- **Theming** — CSS custom properties on `:root` define the full palette (deep navy, ocean, teal, gold, ember, sand, cream), so a rebrand is a handful of variable edits
- **Scroll reveal** — `IntersectionObserver` at a 0.12 threshold adds a `.vis` class to `.reveal` elements
- **Animated counters** — `IntersectionObserver` at 0.5 fires a 2s `requestAnimationFrame` count-up with a cubic ease-out, formatted via `toLocaleString('en-IN')` for Indian digit grouping
- **Sticky nav** — turns solid past 60px of scroll; hamburger menu on mobile
- **Responsive** — `clamp()` typography and fluid layout throughout

### Donation calculator

The slider runs ₹200–₹25,000 in ₹100 steps (default ₹1,000), with preset buttons at ₹500 / ₹1,000 / ₹2,500 / ₹5,000 / ₹10,000. Impact figures are derived in `updateCalc()`:

| Output | Formula |
| --- | --- |
| Families clothed | `max(1, floor(amount / 500))` |
| Meals provided | `floor(amount / 11)` |
| Homes protected | `max(1, floor(amount / 800))` |
| People impacted | `max(1, floor(amount / 500)) × 4` |

These are estimates based on comparable NGO benchmarks, not audited unit costs — see the sources note below.

---

## Not yet wired up

The page is presentation-complete but not transaction-complete. Before it goes live:

- **12 `href="#"` placeholders** — every donate, clothing-pickup, and volunteer CTA currently goes nowhere. These need a real payment gateway and form endpoints.
- **No payment integration** — no Razorpay, no UPI, no donation backend of any kind
- **Footer links** — Privacy Policy, Terms of Use, Instagram, and LinkedIn are all placeholders
- **80G tax-exemption claim** — the trust badges assert registered-foundation and 80G status; confirm these are accurate before publishing
- **Contact** — `hello@matsyafoundation.org` is the only working link on the page; make sure the mailbox exists

---

## Data sources

Figures on the page are attributed to: National Disaster Management Authority (NDMA), Central Water Commission (CWC), Internal Displacement Monitoring Centre (IDMC), Tamil Nadu State Government, Greater Chennai Corporation (GCC), NIPFP Research, and Aon Benfield/Munich Re reinsurance reports.

Donation impact estimates are based on comparable NGO benchmarks (Uday Foundation, Goonj, Plan India). All figures are approximations and may vary by region and season.

---

## Contact

📧 hello@matsyafoundation.org
📍 Chennai, Tamil Nadu
