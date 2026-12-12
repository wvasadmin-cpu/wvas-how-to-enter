# WVAS Exhibition — How to Enter

The exhibition guidelines and conditions of entry: a single static page,
`public/index.html`, with no build step, no backend and no personal data.

Originally drag-and-dropped into Netlify for the Autumn 2026 exhibition;
put under version control in October 2026 so it lives with the other
exhibition sites in the `wvas-exhibition-sites` organisation.

## Updating for a new exhibition

The exhibition name, venue line and key dates are written directly into
`public/index.html` (search for the previous exhibition's name and dates).
Update them, check the page in a browser, then commit and push — Netlify
redeploys automatically.

This page is linked **only** from the Exhibition Home page, so there is
one up-to-date copy of the guidelines.

## Deploying

Netlify site settings: no build command, publish directory `public`
(both already set in `netlify.toml`).

The repository is public on purpose: Netlify's free plan only builds private
repos from the owner's own GitHub account, and this page holds nothing private
(it is the same text as the live site).
