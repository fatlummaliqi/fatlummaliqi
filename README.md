# Fatlum Maliqi — personal site

A single static HTML page. No build step, no dependencies.

## Edit

Everything lives in `index.html`. Open it in a browser to preview, or run:

```bash
python3 -m http.server 8000
```

## Deploy (Cloudflare Pages)

1. Push this repo to GitHub.
2. In Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**, pick this repo.
3. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
4. Deploy. Every push to `main` redeploys automatically; other branches get preview URLs.
5. Optional: **Custom domains** tab → add your domain.
