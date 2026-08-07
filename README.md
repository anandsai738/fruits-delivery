# Basket & Bell — Fruit Delivery Website

A complete ordering site for your bike-delivery fruit stand: browse the crate, add to basket, check out with delivery details, and track an order by phone number. You get a separate owner dashboard to update order status and edit stock/prices — no coding needed day to day.

## How to run it

1. Unzip/save all three files (`index.html`, `style.css`, `app.js`) into the **same folder**.
2. Double-click `index.html` — it opens directly in Chrome. No server, no install.
3. To put it online later (so friends/customers can order from their own phones), upload the same three files to any free static host (GitHub Pages, Netlify, Vercel) — it works exactly the same way.

## The "database"

Since this runs as a plain website with no server, the database is your **browser's localStorage** — a small built-in JSON store, structured like real database tables:

- `fb_products` — your fruit catalog: name, icon, unit, price, stock count, in-stock flag
- `fb_orders` — every order placed: customer info, items, total, delivery slot, status

This is genuinely persistent (survives closing the tab/browser) and good enough for one shop run by one person. Its limits: it lives only in *that specific browser on that specific device* — an order placed on a customer's phone won't show up in your dashboard unless you're both using the same deployed site with a shared backend. If you outgrow this (multiple devices, real-time sync, a helper managing orders too), the natural next step is a small backend (e.g. Node.js + a real database like PostgreSQL or MongoDB) — happy to help build that when you're ready.

## Owner dashboard

Click **"Shop owner"** in the top nav.

- Default password: `freshbike`
- **Change it**: open `app.js`, find `const OWNER_PASSWORD = "freshbike";` near the top, and change the text.
- **Orders tab**: see every order (newest first) with customer name, phone, address, items, and a dropdown to move it through Placed → Picked → On the way → Delivered.
- **Stock & prices tab**: edit any price, adjust remaining stock, or untick "in stock" to mark something sold out — click **Save changes**.

## Customer flow

1. Browse "Today's Crate," set a quantity, tap **Add to basket**.
2. Open the basket (top right), review, tap **Checkout**.
3. Fill in name, phone, hostel/house address, delivery slot (morning/evening), and payment method (cash or UPI on delivery).
4. Gets a stamped **order ID** to save — they can look it up any time under "Track order" using their phone number, and watch it move through your status updates.

## Customizing

- **Add/remove a fruit**: open `app.js`, edit the `DEFAULT_PRODUCTS` list near the top (only affects a fresh browser with no saved data — once running, edit via the Stock tab in the dashboard instead, or clear localStorage to reset).
- **Colors/fonts**: all in `style.css`, driven by the CSS variables at the very top (`--paper`, `--green`, `--orange`, etc).
- **Delivery slots**: edit the `<select id="custSlot">` options in `index.html`.

## A note on the design

The look is built around a **vintage fruit-crate label** — hand-stamped order confirmations, a stitched-dash bike route in the hero, crate-style product cards — since that's literally what you're doing: packing and pedaling fresh fruit to people. Colors are orchard-inspired (deep green, citrus orange, warm paper) rather than a generic template palette.
