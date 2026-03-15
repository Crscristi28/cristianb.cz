🇬🇧 English | [🇨🇿 Česky](README.cs.md)

# cristianb.cz

Personal portfolio website for a freelance full-stack developer. Built to showcase projects, services, and technical skills — with the same attention to detail as the client work it presents.

**Live:** [cristianb.cz](https://cristianb.cz)

## Features

- **Scroll animations** — GSAP + ScrollTrigger with Lenis smooth scroll, ScrollReveal wrapper system
- **GitHub contribution heatmap** — visual activity overview with animated counters
- **Service showcase** — crossfade animation between services on desktop scroll
- **Portfolio** — bento grid with project detail pages, screenshot galleries, and image carousels
- **5-step process section** — interactive visuals for each development step
- **Contact form** — App Check (reCAPTCHA Enterprise), Upstash Redis rate limiting, Zod validation, honeypot, email delivery via Resend
- **Blog** — technical articles with TOC, code blocks, SVG diagrams, terminal components
- **Cookie consent** — GDPR compliant with granular consent (analytics, marketing)
- **PWA** — Serwist service worker, offline support
- **View transitions** — crossfade between pages (View Transitions API)
- **Particle canvas** — animated background on hero, paused when out of viewport

## Performance & Security

- **Security headers** — HSTS (preload), CSP, X-Frame-Options, X-Content-Type-Options
- **Rate limiting** — Upstash Redis, 3 req/60s per IP on API routes
- **App Check** — reCAPTCHA Enterprise token verification
- **Image optimization** — Next.js Image with immutable caching (1 year)
- **Reduced motion** — all animations respect `prefers-reduced-motion`

## Design

- **Dark theme** — custom color system with accent orange (#E8712A)
- **Fonts** — Poppins (headings), Lora (body), JetBrains Mono (code)
- **Mobile-first** — fully responsive, `md:` breakpoint at 768px
- **Static glow effects** — accent borders and shadows on cards

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,firebase&theme=dark&perline=5" />
</p>

Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · GSAP · Lenis · Firebase App Hosting · Upstash Redis · Resend · reCAPTCHA Enterprise

## Deployment

Push to `main` → automatic build & deploy on Firebase App Hosting (europe-west4).

## Author

**Cristian Bucioaca** — [cristianb.cz](https://cristianb.cz)
