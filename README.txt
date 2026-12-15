Net32 Agentic Commerce Benchmark - static website (PraxisIQ), password protected

Contents
  index.html   the whole site in one file. The report, including the future-state diagram,
               is encrypted (AES-256-GCM, key derived from the password with PBKDF2-SHA256,
               600,000 iterations). Nothing in the report is readable without the password.

Hosting
  Upload index.html to any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages,
  AWS S3 + CloudFront, Azure Static Web Apps). No build step, server code or database.
  The page must be served over HTTPS: browsers only allow the decryption code on secure pages.

Password
  Shared separately by PraxisIQ. To change it, ask PraxisIQ to re-encrypt the page.
  Once someone has the password and the file they can read the report, so send the
  password through a different channel than the link.

External dependency
  Figtree font from Google Fonts; falls back to the system font if blocked.
