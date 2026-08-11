# 🔒 Style X — Security Fix Changelog

Applied on top of `stylexbd-seo-fixed.zip`. Build-verified: `tsc --noEmit` ✅, `vite build` ✅, server `esbuild` bundle ✅, and a live boot smoke-test of the bundled server ✅ (it starts, binds to its port, and serves — the only errors in that test were this sandbox's network sandbox blocking your actual Supabase host, which won't happen on Vercel).

## ⚠️ Before you deploy — 2 required steps

1. **Set a new environment variable in Vercel:** `AI_KEY_ENCRYPTION_SECRET`. Generate one with:
   ```
   openssl rand -hex 32
   ```
   The server now **refuses to start in production without it** (fail closed, on purpose — see BUG-003 below).

2. **Change your admin password.** Your live data still has `adminPassword` set to the old default (`risat123`), which was public in the source and in a hidden HTML comment. Removing the code-level fallback doesn't rotate a password that's already stored in your database — log in with the current password once, then change it from Settings immediately after deploying.

---

## 🚨 Critical fixes

### 1. Admin API had no authentication (the original P0)
Every admin write route — products, settings, coupons, orders, AI keys, and (found while fixing this) **banners, campaigns, reviews, forms, SMS logs, back-in-stock alerts, customer phone list, file uploads, push notifications, and AI SEO generation** — now requires valid admin credentials server-side. Previously only the Xoro AI chat routes checked anything; everything else trusted whoever called it.

- Server: `xoroAdminAuthMiddleware` applied to all of the above (~35 routes total).
- Frontend: every admin action in `AdminPanel.tsx` (~40+ fetch calls) now sends real credentials via a shared `adminAuthHeaders()` helper, since the server no longer works without them.

### 2. Public settings endpoint leaked your admin password to every visitor
`GET /api/settings` — called by every visitor's browser on page load — returned the **entire settings object in plaintext**, including `adminPassword`, and your Twilio/Greenweb SMS credentials. This wasn't a hidden endpoint; it was the one your storefront already calls constantly.

- The public route now strips `adminPassword`, `twilioAccountSid`, `twilioAuthToken`, `twilioFromNumber`, and `greenwebToken` before responding.
- A new authenticated route, `GET /api/admin/settings`, returns the full object for the admin panel's own use.

### 3. The admin "login" was pure client-side theater, with the password handed to it by the leak above
The login form compared your typed password against `settings.adminPassword` **in browser JavaScript** — a value that came from the leak in #2. There was no server round-trip at all. A hidden (`opacity-0`) HTML comment in the login form also spelled out the real email/password in plain text — visible via "View Source."

- Added `POST /api/admin/login`, which verifies credentials server-side and returns only success/failure.
- `handleAdminAuthSubmit` in `App.tsx` now calls this endpoint instead of comparing strings in the browser.
- The hidden credentials comment is gone.

### 4. Every customer's full order history was public, and polled every 9 seconds
`GET /api/orders` returned **every order in the system** — name, phone, address, email, transaction ID — with no auth. It wasn't just reachable; your own storefront was already calling it every 9 seconds for a "someone just ordered" toast, and using it again to auto-load "your past orders." Any visitor's Network tab showed every customer's data.

- `GET /api/orders` (bulk) now requires admin auth.
- New `GET /api/orders/ticker` (public) returns only 5 recent orders with non-identifying fields (city, item, date — no name/phone/address) for the storefront toast.
- New `GET /api/my-orders` returns only the calling customer's own orders, verified via their real Supabase session token (not a client-supplied email/phone, which could be spoofed to view someone else's orders).
- `App.tsx`, `OrderTracker.tsx`, and the customer profile modal were rewired to use these instead of the bulk dump. The Supabase session reference is now kept in sync on page load and token refresh, not just at the moment of interactive login (an early version of this fix only worked until the next page refresh — caught and corrected during build verification).

### 5. Hardcoded default admin password + an undocumented second admin account
`"risat123"` was hardcoded as a fallback in 4 places, and a second account (`admin@stylex.com` / `admin`) was silently accepted with no way to remove it from settings.

- All hardcoded fallbacks removed. If no password is configured, the server now rejects admin requests instead of accepting a known default (fail closed).
- The secondary account is gone entirely.
- A one-time bootstrap exception remains **only** on the settings route, so a genuinely fresh deployment (no password ever set) can still configure its first password — after that, it locks like everything else.

### 6. Fake CSRF token + weak vault encryption
A single hardcoded string (`x-csrf-token: stylex-csrf-secure-handshake-98322`) was checked on admin routes — visible in source, so it added no real protection. Separately, the Gemini API key vault used a hardcoded fallback encryption secret and a fixed all-zero IV (so identical keys always encrypted to identical ciphertext).

- The fake CSRF check is removed; a code comment explains why (this API authenticates via a custom header, not a cookie, so it isn't exposed to classic CSRF the way cookie-based auth is — the credential check is the real control, and it's now enforced everywhere).
- `AI_KEY_ENCRYPTION_SECRET` is now required in production (server refuses to start without it) with no hardcoded fallback.
- Encryption now uses a random IV per key. Your 2 already-stored keys, encrypted under the old scheme, still decrypt correctly (backward-compatible read path) — they'll move to the new scheme automatically next time you re-save them.

---

## 🟡 Smaller fixes bundled in

- **Customer passwords are no longer written to `localStorage`** in plaintext alongside the rest of the profile (5 call sites in `App.tsx`).
- **Admin logout now clears stored credentials** from `sessionStorage` instead of only clearing the "logged in" flag.
- Deleted `test_supabase.ts` and `test_supabase_key2.ts` — two leftover files whose only function was to duplicate your Supabase anon key two more times in the repo.

---

## 🟢 Consciously deferred (not fixed, on purpose)

**`GET /api/coupons` (bulk list) is still public.** Your checkout flow currently loads the entire coupon list into the browser and validates codes client-side — locking this down properly needs a dedicated `POST /api/coupons/validate` endpoint plus a checkout-flow change, which I didn't want to make blind without live-testing checkout. Worst case with this left open is someone finding an unpublished discount code — a revenue question, not a privacy/safety one like the others above. Worth doing as a follow-up.

---

## What I'd recommend testing after you deploy

I verified everything compiles and the server boots, but I can't click through a live browser session. Please specifically check:
1. Admin login with your real credentials, then try one action from each area (edit a product, change a setting, add a coupon, moderate a review).
2. Place a test order and confirm the "someone just ordered" toast still appears.
3. Log in as a customer, refresh the page, and open "My Orders" in the profile — this exercises the session-restoration fix.
4. Track an order by ID as a guest (unaffected, but worth a quick check since it shares code with the customer-orders feature).

---

## 🔍 Follow-up update — search relevance (not a security fix)

**Bug found:** searching for a product by name didn't reliably show that product first. The sort order weighted "featured"/"trending" flags and alphabetical order, but never checked *how well the product's name actually matched what was typed* — so a loosely-related featured item (matching only because the search term happened to appear in its description) could outrank the exact product someone searched for.

**Fix:** added a relevance score (`getSearchRelevanceScore` in `App.tsx`) that ranks results by match quality first, whenever there's an active search and no explicit sort (price/stock/rating) is chosen:
- Exact name match → ranks highest
- Name starts with the search → next
- Search matches a whole word in the name → next
- Search appears anywhere in the name → next
- Matches the product code → next
- Only the description matches → ranks lowest (still shown, just last)

Explicit sort choices (Price, Stock, Top Rated) are untouched — this only changes the *default* "Relevance" ordering, which is what's active by default and while searching. Verified directly against your real product catalog (`data/luxury_db.json`) — e.g. searching "Premium" now correctly puts "Premium Drop Shoulder" and "Premium Gararah" above an unrelated product that only mentioned "premium" in its description.

Also re-ran the full build (`npm run build`, matching your actual deploy script) after this change — clean, no errors.

