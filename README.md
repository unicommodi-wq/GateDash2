
# GateDash — Airport Gate Delivery (Square Payments)

This is a ready-to-deploy MVP website for delivering airport restaurant orders to passenger gates.
It uses:
- **Static front-end** (index.html + Tailwind CDN)
- **Netlify Function** to create a **Square Payment Link** dynamically with tip, fees, and tax
- A simple JSON **menu** at `assets/menu.json`

## One-time Setup (Square)

1. Create a **Square Developer** account and get a **Production Access Token**.
2. Note your **Location ID** from the Square dashboard.
3. (Optional) Set a **redirect URL** domain you will deploy to (Netlify site URL).

## Deploy on Netlify (Recommended)

1. Create a new site from this folder.
2. In **Netlify → Site settings → Environment variables**, add:
   - `SQUARE_ACCESS_TOKEN` = `sq0atp-...` (your **production** access token)
   - `SQUARE_LOCATION_ID` = `XXXXXXXXXXXX` (your location ID)
3. Deploy. Netlify will bundle the function at `/.netlify/functions/create-checkout`.

> The front-end calls this function to create a Square Payment Link and then redirects the user to Square for payment.

## Local Dev (optional)

You can test functions locally using the Netlify CLI:
```bash
npm install -g netlify-cli
netlify dev
```
Then open http://localhost:8888 .

## Customize

- **Branding:** Edit `index.html` (title, logo, colors).
- **Menu:** Edit `assets/menu.json` (add categories/items, cents-based prices).
- **Fees / Tax / Tip options:** Change defaults in `index.html` (look for `state.fees`, `state.taxRate`, and the `<select id="tipPct">`).

## Security Notes

- The Square access token is **server-side only** in the Netlify Function; never expose it on the client.
- Payment is fully processed by **Square**; the site just creates a payment link per order.

## After Payment

- The site listens for `?paid=1` on return and shows a confirmation alert.
- For production, consider using Square webhooks and/or a small DB (e.g., Supabase/Firebase) to track order status and runner dispatch.

Good luck and bon voyage! ✈️
