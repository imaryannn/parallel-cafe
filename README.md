# Parallel Café

**Good coffee. Better company.**

A café concept landing page built with Next.js, React, and TypeScript. Forest green and cream colours, oversized typography, paper textures, and a scroll-driven 3D coffee journey bring the Parallel brand to life.

## Screenshots

### Home

![Parallel Café homepage with oversized branding and a 3D takeaway cup](docs/screenshots/desktop-hero.jpg)

### Menu

![Parallel Café menu with category filters, sample prices, and saved favourites](docs/screenshots/desktop-menu.jpg)

## Features

- **Bean-to-cup journey:** scroll through whole beans, grinding, espresso extraction, milk pouring, and the finished cup, with procedural Three.js models and chapter navigation.
- **Interactive sample menu:** explore 16 coffee, matcha, and bakery items with category filters and product detail dialogs.
- **Saved favourites:** save menu items locally in the browser and filter the menu to your saved list.
- **Drink finder:** choose a moment—“A bold start”, “A slow morning”, or “An afternoon pause”—for a drink suggestion.
- **Responsive layout:** mobile navigation, smooth scrolling, animated headings, and reduced-motion support.
- **Café story and FAQs:** brand storytelling, expandable answers, and navigation between sections.

This is a frontend concept. Menu items and prices are samples; ordering, a confirmed address, and opening hours are not available yet. Favourites are stored on the current browser, without an account or backend.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Next.js 16 | App Router and static export |
| React 19 + TypeScript | Components, state, and type checking |
| Three.js | Procedural 3D coffee scenes and models |
| GSAP + ScrollTrigger | Scroll-driven animation and page motion |
| Lenis | Smooth scrolling and anchor navigation |
| Lucide React | Interface icons |
| CSS | Responsive styling, textures, and locally hosted fonts |

## Run locally

Install **Node.js 20.9 or newer** and npm, then run these commands from the project directory:

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). If that port is occupied, Next.js prints the selected port in the terminal. To choose one explicitly:

```bash
npm run dev -- --port 3100
```

No environment variables, API keys, or database setup are required. Product detail photographs load from Unsplash and Pexels and require internet access. The animated 3D scenes require WebGL; reduced-motion preferences disable or simplify motion.

## Build and preview

```bash
npm run build
```

The project uses `output: 'export'` in `next.config.ts`. The build produces an `out/` directory containing the static site, ready for a static web host.

To preview the exported site locally, use any static HTTP server. For example, with Python 3 installed:

```bash
python3 -m http.server 8080 --directory out
```

Then open [http://localhost:8080](http://localhost:8080).

The `npm start` script runs `next start`, which is not compatible with the current static-export configuration. Serve `out/` for a production preview.

## Project structure

```text
app/
├── components/
│   ├── ScrollExperience.tsx    # Scroll-driven bean-to-cup scene
│   ├── PageMotion.tsx          # Page transitions and reveal effects
│   ├── CafeAtmosphere.tsx      # Background atmosphere and textures
│   ├── CafeTable.tsx           # 3D café table component
│   ├── CoffeeBag.tsx           # 3D coffee bag component
│   └── coffee-*.ts             # Coffee models and motion helpers
├── globals.css                # Base styles and responsive layouts
├── refinement.css             # Visual refinements
├── layout.tsx                 # Root layout and page metadata
└── page.tsx                   # Landing page, sample menu, and interactions
docs/screenshots/              # README screenshots
public/                        # Local fonts and paper texture
next.config.ts                 # Static-export configuration
```

## Customisation

- Edit the `drinks` and `faqs` arrays in `app/page.tsx` to update the sample menu and café information.
- Update the page copy and sections in `app/page.tsx`, and the title and description in `app/layout.tsx`.
- Adjust colours, typography, spacing, and responsive layouts in `app/globals.css` and `app/refinement.css`.
- Modify the coffee journey in `app/components/ScrollExperience.tsx` and the model helpers in `app/components/`.

Product photographs are referenced from Unsplash and Pexels. Fonts and the paper texture are bundled in `public/`.
