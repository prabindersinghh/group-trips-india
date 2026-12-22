<div align="center">

<img src="assets/hero-desktop.jpg" alt="Landing page hero — a live 3D Himalayan scene with the headline 'Go further. Go together.'" width="100%">

<br>

# Group trips across India

**Organised group travel for college students and young travellers — one clear price, a trip leader beside you, and a group worth meeting.**

<br>

[![Live site](https://img.shields.io/badge/Live-group--trips--india.vercel.app-112921?style=for-the-badge&logo=vercel&logoColor=white)](https://group-trips-india.vercel.app)
&nbsp;
![Three.js](https://img.shields.io/badge/Three.js-r149-E58A23?style=for-the-badge&logo=threedotjs&logoColor=white)
&nbsp;
![Zero build](https://img.shields.io/badge/Build-none-1F4A3A?style=for-the-badge)
&nbsp;
![Status](https://img.shields.io/badge/Status-pre--launch-8A3B6E?style=for-the-badge)

[**Live site**](https://group-trips-india.vercel.app) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [The 3D hero](#the-3d-hero) &nbsp;·&nbsp; [Run locally](#run-locally) &nbsp;·&nbsp; [Before launch](#before-launch)

</div>

<br>

## Overview

This repository holds the marketing landing page for a college-first group travel company. Travellers discover an organised departure, see exactly what's included and what it costs, and register interest. Bookings open only once every hostel, vehicle and guide is confirmed in writing.

The page is a **single self-contained `index.html`**: no framework, no build step, no dependencies to install. It loads Three.js and Google Fonts from public CDNs, and streams photography and footage from Pexels.

<br>

## Screenshots

<table>
  <tr>
    <td width="72%"><img src="assets/destinations.jpg" alt="Eight destination cards across India: Ladakh, Manali, Rishikesh, Jaipur, Varanasi, Goa, Kerala and Meghalaya"></td>
    <td width="28%"><img src="assets/hero-mobile.jpg" alt="The hero on a phone"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Destinations</b> — north, south, east and west</sub></td>
    <td align="center"><sub><b>Mobile</b> — 390 × 844</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="assets/women-only.jpg" alt="Women-only departures section"></td>
    <td width="50%"><img src="assets/safety.jpg" alt="Safety section with the companion app preview"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Women-only departures</b> — a product line of its own</sub></td>
    <td align="center"><sub><b>Safety</b> — specific practices, not slogans</sub></td>
  </tr>
</table>

<details>
<summary><b>View the full page</b></summary>
<br>
<img src="assets/full-page.jpg" alt="The full landing page, top to bottom" width="480">
</details>

<br>

## What's on the page

| Section | Purpose |
| :-- | :-- |
| **Hero** | Live Three.js scene, headline, and the two primary paths: explore destinations or women-only trips |
| **One price covers** | Transport, inspected stays, buffet meals, local guide, trip leader |
| **Destinations** | Eight departures across India, each marked *Registering interest* until suppliers are confirmed |
| **Footage band** | Full-bleed drone footage of the Himalaya |
| **How it works** | Discover → register interest → book & verify → travel together |
| **Women-only** | Separate departures with their own staffing, room checks and private reporting |
| **Safety** | Adult-only verification, opt-in live location, SOS to a named responder, house rules, supplier checks |
| **Honest pricing** | An itemised per-person breakdown shown before payment |
| **FAQs** | Interest vs. booking, minimum group size, travelling solo, college affiliation, verification |
| **Register interest** | Contact form, clearly labelled as an expression of interest, not a booking |

### How a trip moves from idea to departure

```mermaid
flowchart LR
    A[Discover a trip] --> B[Register interest<br/><sub>no payment, no seat held</sub>]
    B --> C{Suppliers confirmed<br/>in writing?}
    C -- not yet --> B
    C -- yes --> D[Booking opens]
    D --> E[Pay · verify 18+ ·<br/>emergency contact]
    E --> F{Minimum group<br/>reached?}
    F -- yes --> G[Travel together]
    F -- no --> H[Options per trip policy,<br/>including a refund]
```

<br>

## The 3D hero

The hero is an original Three.js scene built around the logo: the mountain, the orange sun arc and the plane, brought to life.

- **Procedural Himalaya** — a ridged fractal-noise terrain, flat-shaded and vertex-coloured from forest green through rock to snow
- **Pine forest** — several hundred instanced cones scattered across the lower slopes
- **The logo's sun arc** — an orange torus rising behind the peaks, with a soft glow
- **A plane and its contrail** flying a curved path across the range
- **Drifting snow** and gentle pointer parallax

Built to behave on real devices:

- Lighter geometry and lower pixel ratio on narrow screens
- Rendering **pauses when the hero scrolls out of view**
- **Respects `prefers-reduced-motion`** with a single still frame
- **Falls back** to a CSS dusk-sky gradient if WebGL isn't available

<br>

## Design

<table>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20-112921?style=flat-square" alt=""><br><sub><b>Forest</b><br><code>#112921</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20-E58A23?style=flat-square" alt=""><br><sub><b>Sun</b><br><code>#E58A23</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20-F6F3EC?style=flat-square" alt=""><br><sub><b>Cream</b><br><code>#F6F3EC</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20-2A1630?style=flat-square" alt=""><br><sub><b>Plum</b><br><code>#2A1630</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20-4F5D56?style=flat-square" alt=""><br><sub><b>Slate</b><br><code>#4F5D56</code></sub></td>
  </tr>
</table>

- **Type** — [Lexend](https://fonts.google.com/specimen/Lexend) Light for headlines, [Inter](https://fonts.google.com/specimen/Inter) for body text
- **Palette** — taken from the logo: forest green and sun orange on warm cream, with plum reserved for women-only departures
- **Responsive** — tested at 320, 375, 390, 412, 768 and 1440 px wide, with no horizontal scrolling, 44 px tap targets and safe-area padding for notched phones
- **Accessible** — real buttons, links and labelled form fields; decorative media hidden from screen readers; text contrast checked

<br>

## Principles the page is built on

These come from the founders' product and safety playbook, and the copy follows them throughout.

- **Interest is not a booking.** Registering interest takes no payment and holds no seat, and the page says so wherever it asks.
- **No fake scarcity.** No "only 2 seats left", no invented reviews, no fake verification badges.
- **Total price before payment.** Inclusions, exclusions and the cancellation schedule are shown up front.
- **Safety is specific.** Named practices instead of claims like "100% safe". SOS alerts reach a real, named person.
- **Privacy by default.** Location sharing is off until the traveller turns it on, and phone numbers aren't shared with the group.
- **Independent.** The company doesn't present itself as run, sponsored or endorsed by any college.

<br>

## Run locally

No install and no build. Serve the folder and open it in a browser:

```bash
git clone https://github.com/prabindersinghh/group-trips-india.git
cd group-trips-india
npx serve .          # or: python -m http.server 8000
```

> Opening `index.html` directly from disk works too, but a local server mirrors production more closely.

## Deployment

Hosted on **Vercel** as a static site, at [group-trips-india.vercel.app](https://group-trips-india.vercel.app). There is no build command and no output directory: Vercel serves `index.html` as is.

## Project structure

```text
group-trips-india/
├── index.html      # the entire site: markup, styles, Three.js scene
├── assets/         # README screenshots only (not used by the site)
└── README.md
```

<br>

## Before launch

The page is a pre-launch build. These still need real values or professional sign-off:

- [ ] **Brand name and domain** — every `[Brand]` placeholder
- [ ] **Prices** — every `₹[PRICE]` and the itemised breakdown
- [ ] **Contact details** — support email, grievance officer, trip emergency number
- [ ] **Legal entity** — name and registered office in the footer
- [ ] **Interest form backend** — the form is presentational and doesn't store submissions yet
- [ ] **Policy pages** — terms, privacy, cancellation & refunds, code of conduct (lawyer-reviewed)
- [ ] **Own photography** — replace stock images with photos from real departures, shared with permission

<br>

## Credits

- Photography and footage from [Pexels](https://www.pexels.com), used under the [Pexels License](https://www.pexels.com/license/)
- [Three.js](https://threejs.org) — MIT License
- [Lexend](https://fonts.google.com/specimen/Lexend) and [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts — SIL Open Font License

## Team

| | |
| :-- | :-- |
| **Prabinder Singh** | [@prabindersinghh](https://github.com/prabindersinghh) |
| **Anish Grover** | [@anish-grover](https://github.com/anish-grover) |

## License

Proprietary. © 2026. All rights reserved. This repository is private and not licensed for reuse.

<br>

<div align="center"><sub>Go further. Go together.</sub></div>
