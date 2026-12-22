<div align="center">

<a href="https://group-trips-india.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.svg">
    <img src="assets/logo-dark.svg" alt="Logo: a mountain, an orange sun arc and a plane" width="120">
  </picture>
</a>

# Group trips across India

**Organised group travel for college students and young travellers.**<br>
One clear price · a trip leader beside you · a group worth meeting.

<br>

[![Live site](https://img.shields.io/badge/Live%20site-group--trips--india.vercel.app-112921?style=for-the-badge&logo=vercel&logoColor=white)](https://group-trips-india.vercel.app)

![Three.js](https://img.shields.io/badge/Three.js-r149-E58A23?style=flat-square&logo=threedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-single%20file-E58A23?style=flat-square&logo=html5&logoColor=white)
![No build](https://img.shields.io/badge/build-none-1F4A3A?style=flat-square)
![Responsive](https://img.shields.io/badge/responsive-320px%20→%201440px-1F4A3A?style=flat-square)
![Hosted on Vercel](https://img.shields.io/badge/hosted%20on-Vercel-112921?style=flat-square&logo=vercel&logoColor=white)
![Status](https://img.shields.io/badge/status-pre--launch-8A3B6E?style=flat-square)

<br>

<a href="https://group-trips-india.vercel.app">
  <img src="assets/hero.gif" alt="The live 3D hero: a low-poly Himalayan range at dusk, pine forests, drifting snow and the logo's orange sun arc, with the headline 'Go further. Go together.'" width="100%">
</a>

<sub>The hero is live Three.js, not a video. The capture above was taken from the deployed site.</sub>

<br><br>

[**Open the live site →**](https://group-trips-india.vercel.app)

[Overview](#overview) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [The 3D hero](#the-3d-hero) &nbsp;·&nbsp; [Design](#design) &nbsp;·&nbsp; [Run locally](#run-locally) &nbsp;·&nbsp; [Before launch](#before-launch)

</div>

<br>

## Overview

This repository holds the landing page for a college-first group travel company. A traveller discovers an organised departure, sees exactly what's included and what it costs, and registers interest. Bookings open only once every hostel, vehicle and guide is confirmed in writing.

<table>
  <tr>
    <td align="center" width="25%"><b>8</b><br><sub>destinations across<br>north, south, east &amp; west</sub></td>
    <td align="center" width="25%"><b>1</b><br><sub>self-contained<br><code>index.html</code></sub></td>
    <td align="center" width="25%"><b>0</b><br><sub>build steps or<br>dependencies to install</sub></td>
    <td align="center" width="25%"><b>6</b><br><sub>screen widths tested,<br>320 px to 1440 px</sub></td>
  </tr>
</table>

The page needs no framework and no bundler. It loads Three.js and Google Fonts from public CDNs, and streams photography and footage from Pexels.

<br>

## Screenshots

<table>
  <tr>
    <td width="72%"><img src="assets/destinations.jpg" alt="Eight destination cards: Ladakh, Manali, Rishikesh, Jaipur, Varanasi, Goa, Kerala and Meghalaya"></td>
    <td width="28%"><img src="assets/hero-mobile.jpg" alt="The hero on a phone"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Destinations</b> — every card says <i>Registering interest</i> until suppliers are confirmed</sub></td>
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
<summary><b>View the full page, top to bottom</b></summary>
<br>
<p align="center"><img src="assets/full-page.jpg" alt="The full landing page, top to bottom" width="520"></p>
</details>

<br>

## What's on the page

| | Section | What it does |
| :-: | :-- | :-- |
| 🏔️ | **Hero** | Live Three.js scene, the headline, and two paths: explore destinations or women-only trips |
| 🎒 | **One price covers** | Transport, inspected stays, buffet meals, a local guide and a trip leader |
| 🗺️ | **Destinations** | Ladakh, Manali, Rishikesh, Jaipur, Varanasi, Goa, Kerala and Meghalaya |
| 🎬 | **Footage band** | Full-bleed drone footage over the Himalaya |
| 🧭 | **How it works** | Discover → register interest → book &amp; verify → travel together |
| 💜 | **Women-only** | Separate departures with their own staffing, room checks and private reporting |
| 🛡️ | **Safety** | Adult-only verification, opt-in live location, SOS to a named responder, house rules |
| 🧾 | **Honest pricing** | An itemised per-person breakdown shown before payment |
| ❓ | **FAQs** | Interest vs. booking, minimum group size, travelling solo, college affiliation |
| ✉️ | **Register interest** | A contact form, clearly labelled as interest, not a booking |

### From interest to departure

```mermaid
flowchart LR
    A([Discover a trip]) --> B[Register interest<br/><sub>no payment · no seat held</sub>]
    B --> C{Suppliers confirmed<br/>in writing?}
    C -- not yet --> B
    C -- yes --> D[Booking opens]
    D --> E[Pay · verify 18+ ·<br/>emergency contact]
    E --> F{Minimum group<br/>reached?}
    F -- yes --> G([Travel together])
    F -- no --> H[Options per trip policy,<br/>including a refund]

    style A fill:#F6F3EC,stroke:#112921,color:#112921
    style G fill:#E58A23,stroke:#112921,color:#112921
    style D fill:#112921,stroke:#112921,color:#F6F3EC
```

<br>

## The 3D hero

An original Three.js scene built from the logo: the mountain, the orange sun arc and the plane, brought to life.

| Element | How it's made |
| :-- | :-- |
| **Himalayan range** | Ridged fractal-noise terrain, flat-shaded and vertex-coloured from forest green through rock to snow |
| **Pine forest** | Hundreds of instanced cones scattered across the lower slopes in a single draw call |
| **Sun arc** | An orange torus rising behind the peaks with a soft additive glow, echoing the logo |
| **Plane and contrail** | A small low-poly plane on a Catmull-Rom path, trailing a fading line |
| **Atmosphere** | Warm dusk fog, drifting snow and gentle pointer parallax |

**Built to behave on real devices**

- ⚡ Lighter geometry and a capped pixel ratio on narrow screens
- 💤 Rendering **pauses** whenever the hero scrolls out of view
- 🧘 Honours **`prefers-reduced-motion`** with a single still frame
- 🛟 Falls back to a CSS dusk-sky gradient when WebGL isn't available

<br>

## Design

<table>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20%20%20-112921?style=for-the-badge" alt=""><br><sub><b>Forest</b><br><code>#112921</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20%20%20-E58A23?style=for-the-badge" alt=""><br><sub><b>Sun</b><br><code>#E58A23</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20%20%20-F6F3EC?style=for-the-badge" alt=""><br><sub><b>Cream</b><br><code>#F6F3EC</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20%20%20-2A1630?style=for-the-badge" alt=""><br><sub><b>Plum</b><br><code>#2A1630</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%20%20%20%20%20%20%20%20%20%20%20%20-4F5D56?style=for-the-badge" alt=""><br><sub><b>Slate</b><br><code>#4F5D56</code></sub></td>
  </tr>
</table>

- **Type** — [Lexend](https://fonts.google.com/specimen/Lexend) Light for headlines, [Inter](https://fonts.google.com/specimen/Inter) for body text
- **Palette** — taken straight from the logo: forest green and sun orange on warm cream, with plum reserved for women-only departures
- **Responsive** — checked at 320, 375, 390, 412, 768 and 1440 px: no sideways scrolling, 44 px tap targets, safe-area padding for notched phones, 16 px form inputs so iOS doesn't zoom
- **Accessible** — real buttons, links and labelled fields; decorative media hidden from screen readers; text contrast checked

<br>

## Principles the page is built on

> [!NOTE]
> These come from the founders' product and safety playbook. The copy follows them everywhere.

- **Interest is not a booking.** Registering interest takes no payment and holds no seat, and the page says so wherever it asks.
- **No fake scarcity.** No "only 2 seats left", no invented reviews, no fake verification badges.
- **Total price before payment.** Inclusions, exclusions and the cancellation schedule are shown up front.
- **Safety is specific.** Named practices instead of "100% safe". SOS alerts reach a real, named person.
- **Privacy by default.** Location sharing is off until the traveller turns it on, and phone numbers aren't shared with the group.
- **Independent.** The company doesn't present itself as run, sponsored or endorsed by any college.

<br>

## Run locally

No install and no build. Clone, serve, open:

```bash
git clone https://github.com/prabindersinghh/group-trips-india.git
cd group-trips-india
npx serve .            # or: python -m http.server 8000
```

> [!TIP]
> Opening `index.html` straight from disk works too, but a local server mirrors production more closely.

## Deployment

Hosted on **Vercel** as a static site at **[group-trips-india.vercel.app](https://group-trips-india.vercel.app)**. There's no build command and no output directory: Vercel serves `index.html` as is, and `.vercelignore` keeps the README and its screenshots out of the deployment.

## Project structure

```text
group-trips-india/
├── index.html       # the whole site: markup, styles and the Three.js scene
├── assets/          # logo and README media (not used by the site)
├── .vercelignore    # keeps README files out of the deployment
└── README.md
```

<br>

## Before launch

> [!IMPORTANT]
> This is a pre-launch build. These still need real values or professional sign-off.

- [ ] **Brand name and domain** — every `[Brand]` placeholder
- [ ] **Prices** — every `₹[PRICE]` and the itemised breakdown
- [ ] **Contact details** — support email, grievance officer, trip emergency number
- [ ] **Legal entity** — name and registered office in the footer
- [ ] **Interest form backend** — the form is presentational and doesn't store submissions yet
- [ ] **Policy pages** — terms, privacy, cancellation &amp; refunds, code of conduct (lawyer-reviewed)
- [ ] **Own photography** — replace stock images with photos from real departures, used with permission

<br>

## Credits

- Photography and footage from [Pexels](https://www.pexels.com), used under the [Pexels License](https://www.pexels.com/license/)
- [Three.js](https://threejs.org) — MIT License
- [Lexend](https://fonts.google.com/specimen/Lexend) and [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts — SIL Open Font License

## Team

<table>
  <tr>
    <td align="center"><a href="https://github.com/prabindersinghh"><img src="https://github.com/prabindersinghh.png?size=120" width="72" alt=""><br><sub><b>Prabinder Singh</b></sub></a></td>
    <td align="center"><a href="https://github.com/anish-grover"><img src="https://github.com/anish-grover.png?size=120" width="72" alt=""><br><sub><b>Anish Grover</b></sub></a></td>
  </tr>
</table>

## License

© 2026. All rights reserved. The source is public to read, but it isn't licensed for reuse, and the brand, logo and copy may not be reproduced.

<br>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.svg">
    <img src="assets/logo-dark.svg" alt="" width="48">
  </picture>
  <br>
  <sub><b>Go further. Go together.</b></sub>
</div>
