# teamvipul.ai — website (publish-ready)

A fast, static, $0-to-host site for the brand **@teamvipul.ai** — AI news in plain English, motivation, and bite-sized skills.

## Files
```
teamvipulai_publish/
├── index.html            # INTERACTIVE React app (filterable news, lightbox gallery, infographics)
├── index-basic.html      # simple no-JS fallback version
├── about.html            # about page
├── styles.css            # shared brand stylesheet (used by the basic + about pages)
├── assets/
│   ├── favicon.svg
│   ├── profile.jpg / profile_alt.jpg
│   ├── infographics/     # 4 SVG concept explainers
│   └── motivation/       # 10 motivational image cards
├── website_builder_prompt.md
└── README.md
```

`index.html` is a self-contained React app (React + Tailwind + Babel loaded from CDN — no build step).
It needs an internet connection to render (to pull those CDNs). Just open it in a browser, or deploy it.
`index-basic.html` is a pure HTML/CSS fallback that works fully offline if you ever want it.

## Publish it (free — pick one)

**Netlify Drop (easiest, ~2 min)**
1. Go to https://app.netlify.com/drop
2. Sign in (free).
3. Drag the whole `teamvipulai_publish` folder onto the page.
4. You get a live URL like `your-name.netlify.app` instantly. Done.

**GitHub Pages (best for auto-updating later)**
1. Create a free GitHub account + a new public repo.
2. Upload these files to the repo.
3. Repo → Settings → Pages → Source: `main` branch, root → Save.
4. Live at `https://<username>.github.io/<repo>/` in a minute.

**Vercel** — vercel.com → New Project → import the repo (or drag-drop) → Deploy.

## Before you go live (2 optional tweaks)
- **Email form:** in `index.html`, replace `https://formspree.io/f/your-endpoint` with your free Formspree endpoint (formspree.io) so the subscribe box collects real emails.
- **Instagram links** already point to `instagram.com/teamvipul.ai`.

## Keeping it fresh
The AI-news cards are hand-written now. To make the site auto-update daily (fetch news + rewrite + redeploy with zero effort), use the master build prompt in `website_builder_prompt.md` with a GitHub Pages + GitHub Actions setup.
