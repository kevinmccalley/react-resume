# Kevin McCalley

Senior Full-Stack / Product Engineer

React · TypeScript · AI Applications · Node.js · PostgreSQL

- Location: Portugal — remote, US business hours
- Availability: Remote roles with US companies that hire internationally
- Email: kevin@designcodeship.com
- LinkedIn: linkedin.com/in/kevin-mccalley
- GitHub: github.com/kevinmccalley
- Portfolio: kevinmccalley.com

---

## Summary

Senior full-stack engineer who ships and operates production web products end to end: React and TypeScript interfaces, Node.js APIs, PostgreSQL data models, authentication, payments, background jobs, and deployment. Builds AI applications on the Anthropic API. Currently runs several live products, including Groundswell (global surf forecasting) and GoodStockPress (18 browser-based personalization apps sold on Etsy).

Specialized second track in accessibility engineering: built and operates AccessBridge, an automated WCAG / ADA auditing platform using real-browser axe-core + Playwright scans. Also runs Design Code Ship (designcodeship.com), an independent studio that makes React and AI-built apps launch-ready (secure, accessible, fast) and offers fixed-price WCAG 2.2 AA audits. Background in product and interface design; designs and prototypes in Figma and in self-hosted Penpot, with either one connected to Claude through MCP, so design and code iterate together.

---

## AI Engineering

AI-native product development using Claude Code to build, OpenAI Codex to review, and MCP-connected tooling. I use AI-assisted development extensively while retaining architectural ownership, code review, testing, and production accountability.

- AI in the product, not just the workflow: AccessBridge uses the Anthropic API in production to explain each accessibility violation in plain English and write a copy-paste code fix.
- Agentic coding with gates: every build runs in Claude Code against a scoped checklist, Codex reviews the changes as an independent second model, and test suites (Vitest, Playwright + axe-core) decide what ships — not the model.
- AI-in-the-loop design: a design tool connected to Claude via MCP, producing token-based design systems and clickable prototypes that stay synchronized with production code. Runs in self-hosted Penpot (Docker) on own products; the same workflow applies through Figma's MCP server.

---

## Skills

- Languages & Frameworks: React, Redux, TypeScript, JavaScript (ES6+), Node.js, HTML5, CSS3, SCSS, Next.js, Hono, Express
- Back End & Data: PostgreSQL (Neon), Drizzle ORM, SQLite, REST API design, background jobs and scheduled tasks
- AI Applications & Tooling: Anthropic API (Claude) in production features, Claude Code, OpenAI Codex (code review), AI-driven design iteration (Figma or Penpot via MCP)
- Platform & Tooling: Vercel, Railway, Docker, Git, Vite, npm / pnpm, Stripe, Clerk / OAuth, Postman, Jira, Confluence
- Accessibility Engineering: WCAG 2.1 AA / AAA, Section 508, ADA, automated auditing with axe-core + Playwright
- Internationalization: i18n / l10n, custom locale systems in Next.js (5 locales) and React (9 locales), locale detection, server + client rendering, multilingual SEO (hreflang)
- UI & Design: Figma, Penpot, Adobe XD, Photoshop, Illustrator, Tailwind CSS, Material UI, Framer Motion, design systems, responsive design, usability testing
- Ways of working: Agile, technical writing

---

## Experience

### Independent - Senior Full-Stack / Product Engineer

Remote | 2025 - Present

- Design, build, and operate production web applications end to end: interface, API, database, authentication, billing, and deployment.
- Built and operate AccessBridge (accessbridge.app), a production accessibility-auditing SaaS: real-browser scanning (Playwright + axe-core), a Hono API on Neon Postgres / Drizzle, Clerk authentication, Stripe subscription billing with plan-based usage limits, a background job queue (Upstash QStash), transactional email and alerts (Resend), and AI-written explanations and code fixes (Anthropic API).
- Shipped Groundswell (groundswell.surf), a global surf-forecasting service, as a live subscription product, alongside several smaller tools, each maintained in production.
- Built Groundswell's internationalization (i18n) layer from scratch: five locales (English, Spanish, French, Brazilian and European Portuguese), ~670 keys each, loaded on demand with English fallback; locale detection from URL, saved preference, and browser; server and client rendering kept in sync via cookie; hreflang for multilingual SEO; per-language blog content in the Sanity CMS.
- Launched Design Code Ship (designcodeship.com), an independent studio for launch-readiness work: fixed-price MVP rescue for React and AI-built apps (security, accessibility, performance), WCAG 2.2 AA audits with plain-language reports and draft accessibility statements, and white-label React development for agencies. Designed and built the site, plus a public teardown of an AI-built booking app.
- Adopted AI-assisted development (Claude Code to build, OpenAI Codex to review) to compress delivery time while keeping architectural decisions and code review in-house.
- Stack: React, TypeScript, Next.js, Hono, Node.js, PostgreSQL / Drizzle, Stripe, Clerk, Vercel, Railway.

### 365 Retail Markets / FullCount - Senior UI/UX Designer & React Developer

Remote | 2022 - 2025

- Designed and built touchscreen and support applications for senior living facilities using React and Material UI.
- Created detailed Figma prototypes and implemented accessible, inclusive interfaces for diverse user groups.
- Ensured WCAG-compliant layouts, optimized asset delivery, and improved performance across browsers.
- Refactored application state management to Redux as part of the front-end team.
- Authored internal documentation and onboarding guides, reducing developer ramp-up time.
- Led UI reviews and design-consistency efforts within Agile sprints.

### Gaine Solutions - UI Developer / Technical Writer

Remote | 2020 - 2022

- Designed and developed Angular and TypeScript web tools for enterprise data governance.
- Built the Coperor Console application with reusable UI components and accessible layouts.
- Produced Adobe XD prototypes and front-end style guidelines for engineering teams.
- Recognized for leadership in UX accessibility and design-standardization initiatives.
- Stack: Angular, TypeScript, Material UI, Adobe XD, Jira, Confluence, Agile.

---

## Earlier Experience

### Independent Consultant - Web Developer & Designer

Central Coast / Southern California | 2008 - 2020

- Designed and developed websites and brand assets for clients including PSSC Labs, Ribbon, and Artizen HPC.
- Delivered full-stack projects blending front-end design with custom CMS implementations.

### First American Title - Website Developer

Santa Ana, CA | 2008

- Developed and maintained the eTree website for First American Document Solutions using HTML, CSS, JavaScript, and ASP.

### Bear Stearns / Encore Credit - Website Developer & Technical Writer

Irvine, CA | 2002 - 2007

- Built and maintained corporate intranet and public-facing websites supporting multiple departments.
- Authored technical documentation, internal guides, and marketing materials to unify branding and product messaging.

---

## Selected Projects

### AccessBridge - accessbridge.app

Automated WCAG / ADA accessibility audits for small-business sites. Real-browser scanner (axe-core + Playwright) that renders every page and returns a prioritized, plain-language fix guide. Full SaaS: authentication, subscription billing, usage metering, background job queue. Sole developer.
Stack: React 18, Vite, Hono, Neon PostgreSQL, Drizzle, Clerk, Stripe, Playwright, Vercel.

### Groundswell - groundswell.surf

Global surf-forecasting service for 600+ spots, refreshed every few hours, with a public scorecard that grades its own past predictions. Installable PWA, five languages, tiered subscriptions. Sole developer.
Stack: Next.js, TypeScript, Tailwind, Clerk, Stripe, Vercel KV, Leaflet, Recharts.

### S&P Daily - sp-daily-five.vercel.app

Deterministic, self-grading daily S&P 500 forecast. A scheduled job scores market data with pure math, classifies a regime, and stores a probabilistic next-day forecast; a second job grades it after the close. Sole developer.
Stack: Hono, Neon PostgreSQL, Drizzle, React, Vite, Vercel Cron.

### GoodStockPress - goodstockpress.com

An 18-product line of personalized, print-at-home digital download card decks, each its own browser-based personalization wizard that renders a print-ready multi-page PDF client-side. A full-bleed editorial hub site adds a live product carousel and a reader-tunable colour theme. Built deliberately dependency-light (no framework, no build step). Sole developer.
Stack: Vanilla JS, jsPDF, Vercel Serverless Functions, Cron.

Additional shipped projects: LunchLanguage (kids' language-learning game; React 19, nine locales) and Translate App (personal translation workspace).

---

## Education

Bachelor of Arts, English - University of California, Berkeley

---

## Accessibility Commitment

Builds applications that meet WCAG 2.1, Section 508, and ADA standards, so that every product is usable regardless of ability or device.
