[🇬🇧 English](README.md) | 🇨🇿 Česky

# cristianb.cz

Osobní portfolio web pro freelance full-stack developera. Postavený tak, aby prezentoval projekty, služby a technické dovednosti — se stejnou pozorností k detailu jako práce pro klienty.

**Live:** [cristianb.cz](https://cristianb.cz)

## Funkce

- **Scroll animace** — GSAP + ScrollTrigger s Lenis smooth scroll, ScrollReveal wrapper systém
- **GitHub contribution heatmap** — vizuální přehled aktivity s animovanými počítadly
- **Showcase služeb** — crossfade animace mezi službami při scrollu na desktopu
- **Portfolio** — bento grid s detail stránkami projektů, galeriemi screenshotů a karusely
- **5kroková procesní sekce** — interaktivní vizuály pro každý krok vývoje
- **Kontaktní formulář** — App Check (reCAPTCHA Enterprise), Upstash Redis rate limiting, Zod validace, honeypot, doručení emailu přes Resend
- **Blog** — technické články s obsahem, bloky kódu, SVG diagramy, terminálové komponenty
- **Cookie consent** — GDPR kompatibilní s granulárním souhlasem (analytika, marketing)
- **PWA** — Serwist service worker, offline podpora
- **View transitions** — crossfade přechody mezi stránkami (View Transitions API)
- **Particle canvas** — animované pozadí na hero, pozastavené mimo viewport

## Výkon a bezpečnost

- **Bezpečnostní hlavičky** — HSTS (preload), CSP, X-Frame-Options, X-Content-Type-Options
- **Rate limiting** — Upstash Redis, 3 req/60s per IP na API routes
- **App Check** — ověření reCAPTCHA Enterprise tokenu
- **Optimalizace obrázků** — Next.js Image s immutable cachováním (1 rok)
- **Reduced motion** — všechny animace respektují `prefers-reduced-motion`

## Design

- **Tmavý motiv** — vlastní systém barev s akcentovou oranžovou (#E8712A)
- **Fonty** — Poppins (nadpisy), Lora (text), JetBrains Mono (kód)
- **Mobile-first** — plně responzivní, `md:` breakpoint na 768px
- **Statické glow efekty** — akcentové bordery a stíny na kartách

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase&theme=dark&perline=5" />
</p>

Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · GSAP · Lenis · Firebase App Hosting · Upstash Redis · Resend · reCAPTCHA Enterprise

## Deployment

Push do `main` → automatický build a deploy na Firebase App Hosting (europe-west4).

## Autor

**Cristian Bucioaca** — [cristianb.cz](https://cristianb.cz)
