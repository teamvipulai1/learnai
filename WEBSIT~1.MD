# Master Prompt — Build & Auto-Publish the teamvipul.ai Website (zero-touch)

Copy everything in the box below into your coding agent. Fill the three `<<>>` placeholders first.

---

You are a senior full-stack engineer + designer. Build, deploy, and set up self-updating automation for a content website. Work autonomously end to end; only pause if you hit a step that legally requires my credentials (a hosting login), and when you do, tell me the single exact action I must take.

## 1. What the site is
A fast, modern web home for the brand **<<teamvipul.ai>>** — "AI made simple." Three content streams:
- **AI News** — the latest AI developments rewritten in plain English (what happened / why it matters to a normal person).
- **Motivation** — short daily motivational pieces tied to learning, tech, and self-improvement.
- **Skills** — bite-sized how-to lessons (prompting, AI tools, productivity).
Primary goal: grow an audience and funnel visitors to the Instagram **@teamvipul.ai** and an email list.

## 2. Design direction
Draw *inspiration* (layout patterns, clarity, pacing) from the best AI-news and motivation sites — e.g. TLDR AI, The Rundown AI, Ben's Bites, Futurepedia, and clean editorial/newsletter sites. **Do NOT copy their text, branding, logos, or scrape their articles.** Everything on my site must be original wording. Aesthetic: dark theme, deep indigo/slate background (#0f172a → #1e293b) with a cyan accent (#38bdf8), bold sans-serif headlines, generous white space, big readable type, mobile-first. Match the Instagram look so brand feels consistent.

## 3. Build requirements
- **Stack:** a static-site generator (Astro preferred, or Next.js static export) so it's free to host and fast. No paid services, no database — use Markdown/JSON content files.
- **Pages:** Home (hero + latest across all 3 streams), /ai-news, /motivation, /skills, individual post pages, /about, and a simple /subscribe.
- **Components:** sticky nav, hero with tagline, card grid for posts, a "Follow on Instagram @teamvipul.ai" CTA in the header and footer, an email-capture form (use a free provider like Buttondown or a Formspree endpoint — put the endpoint in an env var, don't hardcode secrets), social meta tags (Open Graph + Twitter cards), sitemap.xml, RSS feed, and clean SEO titles/descriptions on every page.
- **Performance/accessibility:** Lighthouse 90+ on all four scores; semantic HTML; alt text; responsive images.
- **Analytics:** add a privacy-friendly, free analytics snippet (e.g. a placeholder for Plausible/Umami or GoatCounter) behind an env var.

## 4. Content automation (the zero-touch part)
- Create a script `scripts/generate.mjs` that, on each run: (a) fetches recent AI news from **free RSS feeds / public APIs** (e.g. major AI/tech RSS feeds) — never scrape paywalled or copyrighted full text; use only headlines + a link, and **write an original 2–3 sentence plain-English summary** for each; (b) generates one original motivation post from a rotating set of themes; (c) writes them as new Markdown files with front matter (title, date, stream, source_url) into the content folders; (d) commits the changes.
- Guardrails: dedupe against existing posts, cap at ~5 news items + 1 motivation post per run, always include a source link + attribution line for news, and never reproduce more than a headline verbatim from any source.
- Add a **GitHub Actions workflow** (`.github/workflows/publish.yml`) on a **daily cron** that runs the generate script and triggers a rebuild+redeploy. This is what makes the site self-updating with zero action from me.

## 5. Deploy (free)
- Initialize a git repo and push to GitHub. Configure deployment to a free static host — **GitHub Pages, Netlify, or Vercel** (pick the simplest that supports the GitHub Actions rebuild). Wire a custom-domain slot in config but leave it optional.
- The only thing you may ask me for is a one-time login/authorization to the chosen host (and GitHub). Give me the exact click-path when you reach it. Everything else — repo, build, workflow, first deploy — you do yourself.

## 6. Deliver
When done, give me: the live URL, the repo, a 5-line "how it updates itself" explanation, and a short "what I still need from you" list (should be only the one-time host authorization + optional custom domain). Then stop.

Constraints: $0 budget, all-original text, no copyrighted content reproduced, no secrets hardcoded (use env vars / repo secrets), and the daily automation must run without me.

---
