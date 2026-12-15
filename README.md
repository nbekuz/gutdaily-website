# GutDaily website

Vue 3 + Vite marketing and legal site for [gutdaily.app](https://gutdaily.app).

## Pages

| Path | Purpose |
| --- | --- |
| `/` | Landing |
| `/privacy` | Privacy Policy (store listing URL) |
| `/terms` | Terms of Service |
| `/support` | Support / contact |

## Develop

```bash
cd website
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

Static output is in `dist/`. Deploy that folder to your host (Cloudflare Pages, Netlify, nginx, etc.) and point `gutdaily.app` at it.

For SPA routing on static hosts, ensure all paths fall back to `index.html`.

## Store URLs

Use these after DNS is live:

- Privacy: `https://gutdaily.app/privacy`
- Terms: `https://gutdaily.app/terms`
- Support: `https://gutdaily.app/support`
- Contact email: `support@gutdaily.app`
