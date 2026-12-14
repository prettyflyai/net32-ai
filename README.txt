Net32 Agentic Commerce Benchmark - static website (PraxisIQ)

Contents
  index.html        the whole site (styles and scripts inline)
  future-state.jpg  future-state diagram used in the "Future state" section

Hosting
  Static files only: no build step, server code or database.
  Upload both files to the same folder on any static host
  (Netlify, Vercel, Cloudflare Pages, GitHub Pages, AWS S3 + CloudFront, Azure Static Web Apps).
  Keep index.html as the entry page and future-state.jpg beside it.

External dependency
  Figtree font loads from Google Fonts (fonts.googleapis.com). The page falls back to the
  system font if that is blocked.

Privacy
  Confidential client report. Host it behind access control (password or SSO)
  or at an unlisted URL, and add a noindex rule if it should not appear in search engines.
