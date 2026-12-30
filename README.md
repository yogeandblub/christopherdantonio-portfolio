# christopherdantonio.com

Figma is the design source; this folder is the website. No framework and no build step:
`site/` is plain HTML + CSS that any static host can serve.

| Path | What it is |
|---|---|
| `site/index.html` | The one-page home. Sections and class names match the Figma layers on "Home — example (reference layout)". |
| `site/css/tokens.css` | **Generated.** CSS variables from the Figma variables. Don't edit by hand. |
| `site/css/site.css` | Layout and type, written against the tokens. |
| `site/img/` | Slide snippets exported from the case-study decks (1920×1080 JPG). |
| `tools/figma-variables.json` + `tools/build-tokens.mjs` | Figma variable export and the script that turns it into `tokens.css`. |

## Figma → website loop

1. Change the design in Figma (file `Vm7WeCpBvmo1FydoxH688G`).
2. Ask Claude to "sync the site". It:
   - re-exports variables to `tools/figma-variables.json`, then runs `node tools/build-tokens.mjs`;
   - reads the changed frames and updates `index.html` / `site.css`;
   - re-exports any changed slides into `site/img/`.
3. Preview: `python3 -m http.server 8787 --directory site`, then open http://localhost:8787.
4. Deploy: `npx wrangler deploy` from this folder (uses `wrangler.jsonc`, which serves `site/` as static files on Cloudflare).
   Test address: https://christopherdantonio.cdantonio-portfolio.workers.dev
   Old Wix URLs are redirected by `site/_redirects`.

Token-only changes (a color, the margin, a font size) only touch `tokens.css`.

## Breakpoints

Figma variable modes map to media queries: Desktop is the default, Tablet = `max-width: 767px`, Mobile = `max-width: 479px`.

## Case-study links

"See case study ↗" opens the Figma prototypes in the Case Studies file (`gF6p4AMULHfWU3MxqWDSGN`).
That file must be shared as "Anyone with the link can view", or visitors get a login wall.
