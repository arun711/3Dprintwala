# 3DPrint Wala — Store V2 development preview

This is a static, dependency-free premium storefront prototype. Serve the folder with a local HTTP server or use a draft Netlify deploy. Do not replace the existing production website with this version until the client approves the design, catalogue, prices, and production commerce backend.

Features: search/filter, sample products, colour and quantity, persistent local cart, simulated checkout (no payment), local test order tracking, local courier fulfilment demo, custom quote handoff via WhatsApp.

The supplied deployed site imagery is reused as concept imagery, not proof of finished inventory. Starting prices are retained from the existing service catalogue and are clearly illustrative. Example shipping is ₹79 under ₹999; confirm before going live. No delivery details are stored, and no Web3Forms access key is included. No real checkout, gateway, database, authenticated admin or shipment integration yet.

Production checklist:
- Confirm sellable SKUs, actual photos, prices, dimensions, materials, lead times, availability and shipping/returns policy.
- Secure server-side quote and totals, validated checkout, private order database and order access controls.
- Merchant account, hosted gateway Checkout, server-generated payment orders, verified webhook and payment status reconciliation.
- Authenticated admin/role checks, courier details, customer tracking and notifications.
- Confirm contact details and applicable policies. Remove preview flags and noindex only after approval.
- Establish continuous delivery from approved GitHub branch and use draft previews before production.
