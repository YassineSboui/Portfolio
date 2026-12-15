# Yassine Sboui — Portfolio

My personal portfolio: ten products, each with a demo film recorded from the running app, a case
study per project, and an archive of everything else. Plain HTML, CSS and JavaScript — no
framework, nothing to build in the browser — generated from verified project data by a Python script.

Live: <https://yassinesboui.vercel.app/> — also served at <https://yassinesboui.github.io/Portfolio/>

## Highlights

- A blueprint identity: a prussian-night plate, drafting-blue line, one highlighter yellow for
  whatever is active, wide Archivo for titles and IBM Plex for reading; a cool "whiteprint" light theme
- The hero draws the real request path of Elise.Studio — the tenant checked four times — as a
  blueprint, beside the name as the output of `whoami`
- Four selected projects in a carousel; all ten in an archive with category filters and a search
  that lives in the URL (`projects.html?cat=ai&q=vue`)
- A case study per project: problem, an interactive architecture diagram, decisions, stack,
  contribution, screens and results — every figure checked against the source
- An engineering pipeline, nine defended Decisions, a stack constellation linking each technology
  to the projects that ship it, and a commit-activity chart built from the GitHub API
- Films are `preload="none"`, one decodes at a time, and a film you pause stays paused
- Keyboard-operable throughout (ARIA tabs, carousel, diagram), `prefers-reduced-motion` respected,
  and every enhancement degrades to plain content without JavaScript

## Projects

| Project | Stack | Demo | Source |
| --- | --- | --- | --- |
| [Tachkilti](https://yassinesboui.vercel.app/work/tachkilti) — Football & Padel App | Nuxt 4 · Vue 3 · TypeScript · Drizzle ORM | film · [live](https://tachkilti.vercel.app) | private |
| [Clinic AI](https://yassinesboui.vercel.app/work/clinic-ai) — WhatsApp Assistant | Node.js 22 · Express · better-sqlite3 · WhatsApp Cloud API | film · [live](https://novadigital-clinic.onrender.com) | private |
| [Elise.Studio](https://yassinesboui.vercel.app/work/elise-studio) — Multi-Tenant Platform | .NET 10 · Vue 3 · PostgreSQL RLS · YARP | film | private |
| [TripMate](https://yassinesboui.vercel.app/work/tripmate) — Travel Planner PWA | Next.js 16 · React 19 · TypeScript · MongoDB | film · [live](https://tripmate-tn.vercel.app) | private |
| [NeoLibrary](https://yassinesboui.vercel.app/work/neolibrary) — Design System | Vue 3 · TypeScript · PrimeVue 4 · Tailwind CSS | film | private |
| [WarraChain](https://yassinesboui.vercel.app/work/warrachain) — Blockchain Warranty Platform | Solidity · Ethereum · Hardhat · OpenZeppelin | film · [live](https://warrachain.onrender.com) | private |
| [Auto-École](https://yassinesboui.vercel.app/work/auto-ecole) — Driving-School App, Web & Android | Flutter · Dart · Spring Boot 4.1 · Java 17 | film · [live](https://auto-ecole-tn.vercel.app) | private |
| [MRAYAQ](https://yassinesboui.vercel.app/work/mrayaq) — Menswear Brand Site | Vue 3 · TypeScript · .NET 8 · Minimal API | film | [GitHub](https://github.com/YassineSboui/Mrayaq-Commerce-Platform) |
| [Talent Bridge](https://yassinesboui.vercel.app/work/talent-bridge) — Matching Engine | Python · FastAPI · PyTorch · sentence-transformers | film | [GitHub](https://github.com/YassineSboui/Talent-Bridge) |
| [Symptom Triage Console](https://yassinesboui.vercel.app/work/medical-nlp) — Medical NLP | Python · FastAPI · scikit-learn · Streamlit | film | [GitHub](https://github.com/YassineSboui/Medical-Prescription-NLP-System) |

## Structure

```text
index.html              # home: hero, selected work, pipeline, decisions, stack, journey, contact
projects.html           # the archive: all ten, filters, search, earlier work
work/<project>.html     # one case study per project
404.html                # self-contained, so it renders even when a stylesheet is what went missing
assets/css/styles.css   # the whole design system
assets/js/main.js       # shared: theme, nav, reveals, the film lifecycle
assets/js/home.js       # hero figure, carousel, pipeline, constellation
assets/js/archive.js    # filters and search
assets/js/case.js       # architecture diagrams, "on this page"
assets/video/           # demo films (web encodes) and posters
assets/img/work/        # archive thumbnails, film stills, phone screens
```

The pages are generated from verified project data; they are not edited by hand.

## Run locally

Links are extensionless (`work/tachkilti`, `projects`), so opening `index.html` from disk breaks
them. Serve the folder with clean URLs instead:

```bash
npx serve .
```

## Deploy

Vercel is the primary host (<https://yassinesboui.vercel.app/>): every push to `main` deploys, and
`vercel.json` sets clean URLs, caching and the security headers. GitHub Pages mirrors the same
files at <https://yassinesboui.github.io/Portfolio/>; paths are relative, so the site also works
under the `/Portfolio/` subpath.

---

© Yassine Sboui — Designed & built from scratch.
