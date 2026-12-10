# AGENTS.md

Instructions for any AI assistant working in this repo. For a human-facing overview, preview command and design direction, read [`README.md`](README.md) first.

## This repo is public

GitHub Pages serves every file in this repo at `https://90milescloser.org/<path>`, including this one. Write nothing here that should not be public:

- No secrets, tokens, API keys, or passwords.
- No donor names, gift amounts, bank or account details, or internal finances.
- No personal contact details beyond the published `hello@` address.
- Keep drafts, notes, and anything else internal out of the repo. It is published as soon as it is pushed.

## What this is

The landing page for 90 Miles Closer, a non-profit bringing the Gospel to Cuba. It is one static page, with no build step, no framework, and no dependencies.

```
index.html              the page
css/site.css            all styles; design tokens in :root at the top
assets/                 images (hero art, favicon, link-preview card, Zelle QR)
tools/og-card.html      source for assets/og-image.jpg
CNAME                   custom domain for GitHub Pages; do not delete
```

## Rules

1. **Keep it dependency-free.** No npm, bundlers, or JS frameworks. Plain HTML and CSS; inline script only when it is a few lines.
2. **Pushing to `main` deploys.** GitHub Pages publishes within a minute or two. Preview locally (see README) before you push.
3. **Use the design tokens.** Colors, fonts, and the rule weight live in `:root` in `css/site.css`. Use ink and paper for most things, and hibiscus and marigold only as accents.
4. **Accessibility is not optional.** Every image needs real `alt` text. Keep the skip link, keep visible focus styles, and respect `prefers-reduced-motion`.
5. **Regenerate the link preview** (`assets/og-image.jpg`) whenever the headline or hero art changes. The steps are in the README.
6. **Scripture quotes use the WEB translation** (public domain) and carry their reference.

## Give section

`#give` gives two ways to send: the Zelle tag `@90milescloser` (for bank apps that cannot scan or upload a code), and the organization's Zelle QR code (`assets/zelle-qr.png`), cropped from the bank-issued QR card. Both must point to the same recipient. If one changes, change the other. If the bank issues a new code, replace the image and make sure the new one still scans before you push. Do not hand-edit the QR image or regenerate it from a decoded payload.
