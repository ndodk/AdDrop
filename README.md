# AdDrop backend

## Deploy (GitHub + Netlify, easiest)
1. Put this folder in a new GitHub repo.
2. Netlify > Add new site > Import from Git > pick the repo. No build settings needed.
3. Site settings > Environment variables, add:
   - ANTHROPIC_API_KEY = your key from console.anthropic.com
   - STRIPE_SECRET_KEY = a RESTRICTED key (Stripe > Developers > API keys > Create restricted key, give Read access to Customers and Subscriptions only)
4. Trigger a redeploy so the variables load.

## How it works
- /api/generate reads the product page, asks Claude for 3 ads, and counts usage in Netlify Blobs.
- Free: 3 ads per device and per IP.
- Subscribers enter the email they paid with. The backend checks Stripe for an active £19 (Creator, 50 ads/month) or £49 (Scale, 250 ads/month) subscription.
- Prices are matched by amount (1900 and 4900 pence) in generate.mjs. Change PLANS there if you change prices.

## Known limits (v1)
- Anyone who knows a subscriber's email could use their plan. Fix later with an emailed login code.
- Free limits can be dodged with a VPN plus a new device. Fine for launch, tighten if abused.
