# RŌHÉ by Saleha — landing page

Static site served by the Cloudflare Worker `welcome-page`, live at
`https://rohebysaleha.com` and `https://www.rohebysaleha.com`.

## Add the logo

1. Save your logo as **`public/logo.png`** (exact filename, lowercase).
2. Deploy.

The page looks for `/logo.png` and swaps it in for the typographic lockup
automatically. If the file is missing, the serif `RŌHÉ` + `by Saleha` text
lockup is shown instead, so the page never breaks.

**Use a transparent PNG.** The page applies `mix-blend-mode: multiply`, which
drops a white background into the beige silk nicely, but a transparent export
looks cleanest. Export at roughly 1600px wide for retina screens.

## Deploy

```bash
npm install -g wrangler   # once
wrangler login            # once
wrangler deploy
```

`wrangler.jsonc` already points at the existing `welcome-page` Worker, so
deploying replaces the live assets — no DNS or domain changes needed.

## Files

- `public/index.html` — the whole page (styles and script inline)
- `wrangler.jsonc` — Worker name and assets directory

## Still to fill in

- WhatsApp link in the footer is a placeholder: `https://wa.me/`
- Nav links `#collections`, `#story`, `#contact` have no sections yet
