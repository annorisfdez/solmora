<div align="center">
  <img src="./assets/images/favicon.svg" alt="SOLMORA Botanical Emblem" width="76" />

  <h1>SOLMORA — Mediterranean Orchard Preserves Showcase</h1>

  <p>
    <strong>An editorial concept storefront for small-batch Mediterranean marmalades and preserves featuring a spring-physics inclined jar orbit, fullscreen product story dialogs, scroll parallax, and zero runtime dependencies.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/solmora/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fsolmora-e94e1b?style=for-the-badge&labelColor=2b1014" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/solmora">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fsolmora-f39200?style=for-the-badge&labelColor=2b1014" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-Semantic%20%26%20Dialog-2b1014?style=for-the-badge&logo=html5&logoColor=e94e1b" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-Art%20Direction-762530?style=for-the-badge&logo=css3&logoColor=fdf3eb" alt="CSS3" />
    <img src="https://img.shields.io/badge/Vanilla%20JS-Zero%20Dependencies-f39200?style=for-the-badge&labelColor=2b1014" alt="Vanilla JS" />
    <img src="https://img.shields.io/badge/License-MIT-762530?style=for-the-badge&labelColor=2b1014" alt="MIT License" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/solmora/">
    <img src="./docs/screenshots/solmora-demo.gif" alt="SOLMORA live UI tour — inclined jar orbit, pantry collection, and product modal" width="100%" />
  </a>
  <br />
  <sub><em>Live walkthrough captured from the running site — <a href="https://annorisfdez.github.io/solmora/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**SOLMORA** is a sunlit editorial concept showcase celebrating five fictional Mediterranean orchard preserves (*Golden orange*, *Lemon & vanilla*, *Wild fig*, *Blood orange*, and *Apricot & rosemary*). Engineered with **buildless HTML5, CSS3, and vanilla JavaScript**, it opens onto an inclined spring-damper **jar orbit carousel**, flows into an asymmetric pantry grid, arched orchard photography, and breakfast/cheeseboard ritual stories, and launches deep-linked fullscreen `<dialog>` product journals (`#product=<slug>`).

---

## What Problem It Solves

Small-batch food and specialty retail sites frequently feel generic, slow, or overloaded with heavy e-commerce scripts and tracking popups. **SOLMORA** demonstrates how high-contrast serif typography, original studio cutouts, tactile spring physics, and accessible native HTML dialogs can deliver a warm, gallery-grade product showcase with **zero npm dependencies** and **zero build step**.

---

## Who It's For

- **Artisan food makers, bakeries, cafés, and boutique grocers** seeking warm editorial art direction for seasonal collections.
- **Frontend developers and designers** studying custom `requestAnimationFrame` carousel physics, native `<dialog>` routing, and accessible motion fallbacks.
- **Creative studios** looking for a clean MIT-licensed buildless starter with automated static validation scripts.

---

## Key Features

- **Inclined Spring-Damper Jar Orbit:** A seamless 10-slot `-10deg` carousel supporting pointer dragging, horizontal trackpad wheel scrolling, arrow-key navigation, `prev` / `next` buttons, and depth parallax.
- **Native `<dialog>` Product Journals:** Fullscreen editorial modals with oversized serif backdrop typography, scroll-linked jar parallax, tasting notes, pairing rituals, related flavor switching, and URL hash deep-linking (`#product=wild-fig`).
- **Clipped-Character Ink Reveals:** Splits display headlines into staggered masked characters triggered via `IntersectionObserver`.
- **Arched Orchard & Ritual Storytelling:** Sunlit photography set over warm cream (`#fdf3eb`) and sand (`#f3e5d6`) surfaces with subtle vertical scroll parallax and an endless terracotta marquee band.
- **Accessibility & Reduced-Motion First:** Includes skip links, `inert` background locking on the fullscreen burgundy menu drawer, `44px` minimum touch targets, high-contrast `:focus-visible` rings, and a clean no-JS fallback.
- **Built-in Integrity Checks & Screenshot Tooling:** Includes `npm run check` static validation and headless Chrome CDP screenshot automation (`npm run screenshots`).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Markup & Modals** | Semantic HTML5 + native `<dialog>` elements |
| **Styling & Motion** | Layered CSS3 (`styles`, `art-direction`, `motion`, `accessibility`) |
| **Interactivity** | Vanilla JavaScript ES Modules (`app.js`, `motion.js`) |
| **Typography** | `Italiana` display serif paired with `DM Sans` |
| **Tooling & QA** | Zero-dependency Node.js scripts (`serve.mjs`, `validate.mjs`, `capture-screenshots.mjs`) |
| **Hosting** | GitHub Pages (`main` branch direct static hosting) |

---

## Live Demo

Explore the live interactive showcase here: **[https://annorisfdez.github.io/solmora/](https://annorisfdez.github.io/solmora/)**

**What to try:**
1. Drag horizontally (or use **arrow keys / `prev`–`next`**) across the **inclined hero jar orbit** to feel the spring-damper physics.
2. Click the centered jar (or any card in **The Pantry Collection**) to open its **fullscreen product story dialog** and notice the URL update to `#product=<slug>`.
3. Open the **`MENU`** overlay to experience the deep-burgundy fullscreen drawer with keyboard focus trapping and scroll locking.

---

## How to Install & Run Locally

Requires **Node.js 18+** (zero `npm install` needed — zero external dependencies):

```bash
git clone https://github.com/annorisfdez/solmora.git
cd solmora
npm start
```

Open **`http://127.0.0.1:4175`** in your browser. To run the built-in static integrity checks:

```bash
npm run check
```

---

## Key Screenshots

### Hero Orbit, Pantry Grid & Editorial Stories

| Hero Stage & Inclined Jar Orbit | The Pantry Collection |
| :---: | :---: |
| <img src="./docs/screenshots/01-hero-orbit.png" alt="SOLMORA Hero Stage with inclined jar orbit" width="420" /> | <img src="./docs/screenshots/02-pantry-collection.png" alt="SOLMORA Pantry Collection Grid" width="420" /> |

| Our Orchard Editorial & Marquee | Little Rituals Stories |
| :---: | :---: |
| <img src="./docs/screenshots/03-orchard-editorial.png" alt="SOLMORA Our Orchard Editorial Section" width="420" /> | <img src="./docs/screenshots/04-rituals-editorial.png" alt="SOLMORA Little Rituals Editorial" width="420" /> |

### Product Dialog & Mobile View

| Fullscreen Product Story Dialog | Mobile Responsive Layout (`390×844`) |
| :---: | :---: |
| <img src="./docs/screenshots/06-product-detail.png" alt="SOLMORA Wild Fig Fullscreen Product Dialog" width="420" /> | <img src="./docs/screenshots/08-mobile-responsive.png" alt="SOLMORA Mobile Responsive View" width="240" /> |

---

## What I Learned Building It

- **Tuning spring-damper carousel physics:** Combining subtle ambient drift with pointer capture and exponential focus scaling gave the inclined jar ribbon a calm, weighted feel on both mouse and trackpad.
- **Native `<dialog>` with hash routing:** Pairing native browser modals with `history.replaceState` delivered shareable product deep-links and reliable `Escape` handling without a router library.
- **Automated asset verification:** Writing a tiny zero-dependency `validate.mjs` script caught broken IDs, stale CSS/README paths, and syntax errors automatically in CI.
- **Warm editorial contrast:** Carefully balancing cream (`#fdf3eb`), deep wine (`#762530`), and terracotta orange (`#e94e1b`) kept typography crisp inside mobile domes and dark overlays.

---

## Project Status & Future Improvements

**Current status:** Complete, MIT-licensed, CI-validated, and live on GitHub Pages (`main`) with zero runtime dependencies and full desktop/mobile screenshots.

**Planned improvements:**
- Seasonal **harvest filter chips** (*Citrus*, *Stone Fruit*, *Late Summer*) inside The Pantry Collection.
- Printable **pairing & recipe cards** inside each product detail journal.
- Smooth **shared-element transitions** (View Transitions API) when stepping from grid cards into the product dialog.
- Optional **tasting-notes comparison table** across all five preserves.
