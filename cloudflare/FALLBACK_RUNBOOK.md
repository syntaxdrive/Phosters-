# Phosters Cloudflare Deployment Guide ($0/mo Free Tier & $5/mo Scale Ceiling)

Phosters already includes a ready-to-deploy **Cloudflare Workers + Static Assets** target (`cloudflare/worker.ts` and `cloudflare/wrangler.jsonc`) that keeps **Supabase** untouched for database, authentication, and student records.

---

## Monthly Cost (Domain Excluded)

| Service | Choice | Monthly Cost |
|---|---|---:|
| Static PWA Assets (`dist/`) | **Cloudflare Workers Static Assets** (unlimited requests & bandwidth) | **$0.00** |
| Push API (`/api/push/*`) + Daily Cron | **Cloudflare Workers Free** (100k req/day · 5 cron triggers · 3 MB limit; Phosters is ~209 KiB gzipped) | **$0.00** |
| CDN / SSL / DDoS | **Cloudflare Free** | **$0.00** |
| Database + Auth | **Supabase Free** | **$0.00** |
| Study Files (if ever needed beyond YouTube/GitHub) | **Cloudflare R2 (10 GB Free, $0 egress)** | **$0.00** |
| **Total Right Now** | *(Upgrade to Workers Paid only if `/api/*` exceeds 100k req/day or 10 ms CPU)* | **$0.00 / mo** *(ceiling $5.00 / mo)* |

---

## Option A: Deploy via Cloudflare Dashboard (GitHub Auto-Deploy, Recommended)

1. Push your latest repo changes to GitHub.
2. Open **Cloudflare Dashboard → Workers & Pages → Create → Workers → Connect to Git** and choose your Phosters repository.
3. Configure build & deploy settings:
   - **Build command:** `npm run build`
   - **Deploy command:** `npx wrangler deploy --config cloudflare/wrangler.jsonc`
4. Add **Build Variables** (needed during `npm run build` so Vite embeds them):
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_VAPID_PUBLIC_KEY` *(if Web Push is enabled)*
5. Add **Worker Variables & Secrets** (under **Settings → Variables and Secrets** for `/api/push/*` & daily cron):
   - `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
   - `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` (e.g. `mailto:notifications@thephostersministries.com`)
   - `CRON_SECRET`
6. Click **Save and Deploy**. Cloudflare gives you a `https://phosters.<subdomain>.workers.dev` URL right away (and you can attach `thephostersministries.com` later under **Settings → Domains & Routes**).
7. **Update Supabase Auth URLs:** In **Supabase Dashboard → Authentication → URL Configuration**, set **Site URL** to your new Cloudflare URL and add `<your-url>/login` and `<your-url>/reset-password` to **Redirect URLs**.

---

## Option B: Deploy via Terminal (Wrangler CLI)

1. Build the Vite PWA bundle (with `VITE_*` variables present in `.env` or your shell):
   ```bash
   npm run build
   ```
2. Log in and set Worker secrets once:
   ```bash
   npx wrangler login
   npx wrangler secret put SUPABASE_URL --config cloudflare/wrangler.jsonc
   npx wrangler secret put SUPABASE_ANON_KEY --config cloudflare/wrangler.jsonc
   npx wrangler secret put SUPABASE_SERVICE_ROLE_KEY --config cloudflare/wrangler.jsonc
   npx wrangler secret put VAPID_PUBLIC_KEY --config cloudflare/wrangler.jsonc
   npx wrangler secret put VAPID_PRIVATE_KEY --config cloudflare/wrangler.jsonc
   npx wrangler secret put VAPID_SUBJECT --config cloudflare/wrangler.jsonc
   npx wrangler secret put CRON_SECRET --config cloudflare/wrangler.jsonc
   ```
3. Deploy:
   ```bash
   npx wrangler deploy --config cloudflare/wrangler.jsonc
   ```
4. Update **Supabase Dashboard → Authentication → URL Configuration** with your live Workers URL (and custom domain when connected).
