# Ratchet

**The Body Fights Back**: a data essay on weight, willpower, and biology.

A single self-contained HTML page (inline CSS, hand-built SVG charts, no build step,
no dependencies beyond Google Fonts loaded at runtime).

## Local preview
Just open `index.html` in a browser, or serve it:

    python3 -m http.server 8080
    # then visit http://localhost:8080

## Deploy
Cloudflare Workers static assets at https://ratchet.doyled-it.com, built from `main` by
Workers Builds. There is no build step. `wrangler.jsonc` points at the repo root, so
`.assetsignore` decides what is public: it ignores everything and then allows
`index.html`. To publish another file, add a `!/name` line for it. Do not delete
`.assetsignore`, or the whole folder is served, including `.git`.

`_headers` adds a few baseline security headers. Wrangler reads it even though it is
ignored; listing it in `.assetsignore` with `!` would publish it as a file.

## Sources
All research citations are listed at the bottom of the page (DIETFITS, POUNDS LOST,
Hall et al. on ultra-processed food, Fothergill et al. on metabolic adaptation,
Sumithran et al. on hunger hormones, Spalding et al. on fat-cell number, the STEP and
SURMOUNT GLP-1 trials, and set-point literature).
