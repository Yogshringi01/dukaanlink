# DukaanLink — Instant Quick Storefront & Queue-Skip Token

**Live Demo:** https://dukaanlink-iota.vercel.app/
**GitHub Repository:** https://github.com/Yogshringi01/dukaanlink

## Screenshots
> Replace the placeholders below once deployed and captured on desktop/mobile.
- **Shop Setup & Interactive Use-Case View:** `PLACEHOLDER_OWNER_VIEW.png`
- **Customer Storefront & Cart:** `PLACEHOLDER_CUSTOMER_VIEW.png`
- **Order Reference Token, UPI & WhatsApp Checkout Modal:** `PLACEHOLDER_TOKEN_MODAL.png`

---

## 1. Problem Statement & Real-World Context
Local *kirana* stores, *tiffin* counters, chai/coffee stalls, and neighborhood quick-service vendors face two practical bottlenecks every day:
1. **Messy WhatsApp & Manual Ordering:** Customers often send voice notes, unstructured text lists, or ask for prices one by one, leading to back-and-forth clarifications and manual calculation mistakes during busy hours.
2. **Billing & Counter Queues:** During morning/evening rush hours or peak demand, taking orders, calculating totals, and coordinating payments at the counter slows down service.

At the same time, small merchants frequently hesitate to adopt heavy e-commerce platforms or paid SaaS storefronts due to monthly subscriptions, commissions, onboarding friction, or complex inventory setups.

---

## 2. Solution & User Flow
DukaanLink turns a shop's basic details and item catalog into a **shareable shop link (`#s=...`)** and a **printable counter QR poster**, enabling a fast self-order and counter-pickup flow:

1. **Shop Setup (Owner View):**
   - Start immediately with one-click demo presets (**Sharma Kirana & Daily Needs** or **Bengaluru Quick Tiffin & Coffee**) that jump straight into the customer experience, or customize shop details directly.
   - Configure shop/counter name, WhatsApp number (with country code), UPI ID, and pickup/delivery note, supported by plain-language labels and Hindi headlines for local shop accessibility.
   - Add or remove items (with emoji icon, item name, unit, and price in ₹) up to a **40-item cap**.
   - Hover over (or focus on) the **Quick Use-Case View** pointers in the hero section to inspect how each workflow benefits both shopkeepers and customers.
2. **Sharing via Link or Counter QR:**
   - Copy the generated shop link to share on WhatsApp or print the counter QR poster for customers to scan at the shop/counter.
3. **Customer Ordering & Token Checkout (Customer View):**
   - Landing on a `#s=...` shop link opens directly into the **Customer View** for that shop.
   - Customers search items, filter by category pills, and adjust item quantities (`ADD +`, `−`, `+`) with a live floating cart bar showing total item count and `₹` amount.
   - Clicking **Generate Bill & Token** opens the **Order Reference Receipt** modal displaying a token (`#10`–`#99`), timestamp, itemized breakdown, total payable, optional customer/table/flat note, a pre-filled **UPI payment link (`upi://pay`)**, and a formatted **WhatsApp order message (`wa.me`)**.

---

## 3. Technical Architecture & Implementation Details
- **Zero-Backend URL-Hash State Encoding:** Shop metadata and catalog items are compacted into a short JSON structure (`n`, `p`, `u`, `t`, `i`) and compressed into the URL hash (`#s=...`) using `lz-string` (`compressToEncodedURIComponent` / `decompressFromEncodedURIComponent`), with a `btoa`/`encodeURIComponent` fallback if `LZString` is unavailable.
- **Same-Tab Hash Navigation Support:** Listens to `window.addEventListener('hashchange', () => location.reload())` so pasting or opening a different `#s=...` shop link in the same tab reloads and renders the new shop cleanly.
- **QR Generation & Overflow Handling:** Generates counter QR codes via `qrcodejs` (`width: 220`, `height: 220`, `CorrectLevel.L`), checks whether `QRCode` is defined, and wraps `new QRCode(...)` in a `try/catch` block to display a clear fallback message if a large catalog exceeds QR capacity.
- **XSS-Safe Rendering & Deep Links:** Escapes dynamic strings via `escapeHTML(...)` before injecting into HTML templates, and builds `upi://pay` (`pa`, `pn`, `am`, `cu=INR`, `tn`) and `wa.me` links using `encodeURIComponent(...)`.

---

## 4. Honest Limitations & Sample Data Disclosure
To keep claims transparent and accurate during evaluation:
- **Client-Side Order Reference Only:** The generated token (`#10`–`#99`) is a client-side order reference generated in the browser—not a persistent database order ID or a globally unique queue number across devices (two customers can receive the same number).
- **No Automated Payment Verification:** The UPI button opens a pre-filled payment request (`upi://pay`) with the exact cart amount; the app does **not** verify or confirm whether the UPI transaction succeeded. Customers show the screen at the counter, and the shopkeeper confirms payment in their own UPI app.
- **40-Item Catalog Cap:** The catalog is capped at **40 items** to keep encoded URLs practical for sharing and QR code scanning.
- **Placeholder Sample Data:** Preset UPI IDs (e.g., `sharmakirana@okicici`, `quicktiffin@okaxis`) and phone numbers (e.g., `919876543210`) are dummy placeholders for demonstration purposes.

---

## 5. Verification & Testing Checklist
- **Incognito & Hash Link Routing:** Verified loading presets, copying the shareable URL, opening it in an incognito window to confirm direct entry into **Customer View**, and switching `#s=...` hashes in the same tab.
- **Mobile QR, UPI & WhatsApp Flow:** Scanned the counter QR code on a mobile device, added items to the cart, and verified both the `upi://pay` deep link and formatted `wa.me` order summary.
- **Scale / QR Boundary Check:** Tested adding items up to the 40-item limit to verify QR rendering and fallback behavior when URL length exceeds QR capacity.

---

## 6. Tech Stack
- **Markup & Styling:** HTML5, Tailwind CSS (CDN), Plus Jakarta Sans typography, CSS print styles (`@media print`) for counter QR posters
- **Client-Side Logic & Libraries:** Vanilla JavaScript, `lz-string` (`v1.5.0`), `qrcodejs` (`v1.0.0`)
- **Hosting / Deployment:** GitHub + Vercel