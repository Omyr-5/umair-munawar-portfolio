# Umair Munawar — Portfolio

Live: https://umair-munawar-portfolio.pages.dev/

Static portfolio (`index.html` + `avatar.jpg`). Every push to `main` runs
`.github/workflows/deploy.yml`, which deploys this folder to the Cloudflare
Pages project `umair-munawar-portfolio`.

## One-time setup (repository secrets)

In GitHub: **Settings → Secrets and variables → Actions → New repository secret**

- `CLOUDFLARE_API_TOKEN` — Cloudflare API token with **Account → Cloudflare Pages → Edit** permission
  (Cloudflare dashboard → My Profile → API Tokens → Create Token).
- `CLOUDFLARE_ACCOUNT_ID` — your Cloudflare account ID
  (Cloudflare dashboard → Workers & Pages → account ID shown on the right).

After both secrets are set, push to `main` (or run the workflow manually from
the Actions tab) and the site redeploys automatically. No manual deployment needed.
