# FunnyBuzz (Next.js 14 + Prisma + Postgres)

## Run locally
1. `npm install`
2. `cp .env.example .env` and fill it in. Make a password hash: `npm run hash -- "YourStrongPassword"` (escape each `$` as `\$` in .env). Make a secret: `openssl rand -hex 32`.
3. Create a Postgres database (Neon or Supabase free tier works) and put its URL in `DATABASE_URL`.
4. `npx prisma db push` then `npm run seed` (demo videos) then `npm run dev`.
Admin: http://localhost:3000/admin

## Deploy (Vercel)
1. Push to GitHub, then Vercel > Add New Project > import the repo.
2. Add every variable from `.env.example` under Settings > Environment Variables.
3. Deploy. Run `npx prisma db push` once against your production DATABASE_URL.

## Custom domain
Vercel > Project > Settings > Domains > Add. At your registrar add the A record (76.76.21.21) for the root and a CNAME `www` > `cname.vercel-dns.com` (use the exact values Vercel shows). HTTPS is automatic. Then set `NEXT_PUBLIC_SITE_URL` to your domain and redeploy.

## Google Search Console
Add the domain property, verify with the DNS TXT record, submit `https://your-domain.com/sitemap.xml`.

## Google AdSense (after approval)
1. Apply at adsense.google.com with your domain. You need original content plus the About, Contact, Privacy, Terms and Copyright pages.
2. When approved, set `NEXT_PUBLIC_ADSENSE_CLIENT` (ca-pub-...) and `NEXT_PUBLIC_ADSENSE_SLOT`, then redeploy. The script loads in `app/layout.js`; `components/Ad.js` renders the labelled units.
3. Add `public/ads.txt` with the line AdSense gives you (google.com, pub-XXXX, DIRECT, f08c47fec0942fa0).
4. Auto Ads can be turned on in the AdSense dashboard. Never click your own ads, ask for clicks, or style ads like buttons or video controls.

## Videos and thumbnails
The admin takes video and thumbnail URLs. Upload files to Cloudflare R2, S3 or Vercel Blob and paste the public URL. Publish only original or licensed content.

## Not included yet
File upload from the admin, articles, ad-slot toggles, categories table, rate limiting on login, and per-day analytics. Replace the placeholder policy text with reviewed legal text.
