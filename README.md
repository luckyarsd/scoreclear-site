# ScoreClear website

A lightweight, frontend-only static website for Cloudflare Pages. No framework build, server, database, API, analytics script or third-party runtime dependency is required.

## Before publishing

1. Open `index.html`.
2. Find `const WHATSAPP_NUMBER = "91XXXXXXXXXX";` near the bottom.
3. Replace it with your WhatsApp number including country code, digits only. Example format: `919876543210`.
4. Check the wording, contact details and partner product terms before launch.
5. The supplied artwork is preserved in `logo-full.jpg`; `logo-mark.jpg` is a cropped shield mark used in the header and footer lockup. `logo.jpg` is also retained as the original full image. Replace these only if you approve a revised final logo. `favicon.svg` is a matching shield/check favicon.

## Deploy with GitHub + Cloudflare Pages

1. Create a GitHub repository, for example `scoreclear-site`.
2. Upload all files in this folder to the repository root (not inside an extra nested folder).
3. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the repository.
5. Framework preset: **None**.
6. Build command: leave blank (or use `exit 0` if the dashboard requires a command).
7. Build output directory: `/` (repository root).
8. Deploy. Add `scoreclear.in` and `www.scoreclear.in` under **Custom domains** and follow Cloudflare's DNS instructions.

## Important configuration

- The quiz runs in the visitor's browser. It does not send answers to a ScoreClear server.
- Only the explicit WhatsApp button opens WhatsApp with the selected answers in a pre-filled message. Visitors can review/edit before sending.
- The WhatsApp number is intentionally a placeholder and must be replaced.
- This site does not fetch a real CIBIL score. It is an educational self-check.
- Review current partner/issuer terms before publishing any minimum-FD or product claims.
- `_headers` adds browser security headers on Cloudflare Pages. These reduce some risks but cannot guarantee absolute security.
- No backend means no server-side lead capture, form storage, CRM, email notification or analytics.
