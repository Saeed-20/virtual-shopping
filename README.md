# Virtual Shopping — The Editorial Store

Live: https://virtual-shopping-eta.vercel.app/

Premium editorial direction (abdulwahid.me-related in spirit, not a copy):
cream/off-white, huge serif typography, spacious minimal layout, English only.

Serve over http (products.json is fetched):
`python3 -m http.server 8765` then open localhost:8765.

## Data
560 real products (10 categories × 56) in `products.json`, with 560 real product
images in `images/` and Tailwind in `tailwind.js`.

## Features
- Number-odometer stats (hero image-trail removed 2026-12-21 at Saeed's word)
- Horizontal-scroll category rail (10 chapters, click filters); uniform 4:5
  picture boxes, `object-fit: contain` with padding so product photos are
  shown whole, never cropped huge
- Left sidebar collapsed to initials, expands on hover with 10 categories + counts
  (phone: ☰ button opens it), click filters the shop
- Spotlight-border product boxes: hover lift, image zoom, quick actions
  (Add to bag / Quick view / Wishlist)
- Search (floating label), sort (price/rating/discount), pagination 12/page
- Cart drawer: quantity +/-, swipe-left to remove, checkmark-draw toast
- Login: floating-label email/phone tabs + 6-box OTP (auto-advance, paste,
  backspace). **Demo mode is clearly labelled** — code shown on screen, no real
  email/SMS faked. Supabase-ready: fill `window.VS_CONFIG`
  (`SUPABASE_URL` + `SUPABASE_ANON_KEY`) at the top of `index.html` to switch on
  real `signInWithOtp` / `verifyOtp`.
- Underline-sweep nav; footer with giant VIRTUAL SHOPPING wordmark
  (letters lift on hover) + floating-label newsletter

## QA (real headless Chromium, local QA files not in this repo)
Laptop 1440×900 + phone 390×844, screenshots in `screenshots/` (18: hero, sidebar,
hover/shop, checkmark toast, cart, cart-swipe, login, login-OTP, footer ×2 sizes).
Both sizes: 0px horizontal overflow, 12 cards/page, sidebar 11 items
(All + 10 categories), rail 10 cards, category filter 56 products / 5 pages,
pagination works, swipe-left remove verified, OTP demo flow verified
(sign-in toast), 0 page/console errors. Results in `qa-results.json`.
`preview.mp4` (33s) is a labelled slideshow of the screenshots.

## Update 2026-12-21 — v0-style sidebar added
Floating shadcn/v0-style sidebar (72px collapsed icons → 292px on hover/focus): brand, search (⌘K), Store links (Home / All products 560 / Wishlist / Cart with live counts), 10 categories with counts, Saeed profile footer. Phone: off-canvas via menu button.

## Category rail scroll fix (2026-12-21)
Laptop: prev/next arrows, vertical mouse-wheel over rail converts to horizontal (page scroll resumes at ends), mouse drag-to-scroll with click suppression after drag, keyboard arrows when rail focused, progress thumb. Touch swipe unchanged. Soft-silver grayish theme, no image trail, uniform contain category pictures and scroll-lock retained.

## Animate UI-style product motion (2026-12-21)
Animate UI is React/shadcn; this static build recreates its motion language in
CSS/JS (no Animate UI code copied): staggered spring entrance (fade + rise +
scale + blur, 60ms/card, scroll-triggered), hover lift -10px/scale 1.015 with
spotlight border retained, quick-action buttons spring in staggered, FLIP
layout animation for retained cards on sort/filter/search/page changes, new
cards stagger in, wishlist toggle does not replay entrance. Reduced-motion
respected. QA: qa-animateui-results.json, screenshots/laptop-animateui-*.png.

## Wishlist / Cart separate pages (2026-12-21, live)
- Wishlist and Cart each open as a separate full page view (sidebar, header icons, #wishlist / #cart hash), not drawer/toast.
- Wishlist page: saved items as spotlight cards, Add to bag / Quick view / remove (♥), empty state, Back to shop.
- Cart page: item rows with qty +/- and Remove, order summary + Checkout + Continue shopping, empty state, Back to shop.
- Header wishlist icon with badge added. QA: qa-wishcart-results.json (laptop+phone, 0 overflow, 0 errors).

## Spotlight buttons (2026-12-21, live)
- Gold spotlight glow follows the cursor inside all main `.btn` buttons
  (hero, ghost, checkout, login/OTP, subscribe, wishlist/cart page buttons)
  plus product "Add to bag" (`.q-add`); spotlight border ring on hover/focus,
  lift + gold shadow, reduced-motion respected. Pointer tracking is delegated
  so dynamically rendered buttons work too.
- Wishlist/Cart separate page views retained and re-verified.
- QA: qa-spotlight-results.json (laptop 1440x900 + phone 390x844, 0 overflow, 0 errors).

## Details.so-style micro-interactions (2026-12-22, local preview, not pushed)
Original recreation in Details.so direction only (paid library, no code copied): curtain page transitions Home/Wishlist/Cart with label, subtle hero parallax layers + cursor glow + decorative ring (no image trail), scroll progress hairline, ticker strip, section reveal with eyebrow line, card image micro-parallax, rail card lift, badge pop, fly-to-cart dot, header shadow on scroll. Reduced-motion respected. QA: qa-details-results.json, preview virtual_shopping_details_preview.mp4.

## Sage colour contrast (2026-12-22, local preview, not pushed)
Pale Sage Ivory #E5E8CE background + Muted Forest Sage #789575 accents (Saeed's
saved scheme): sage sidebar/header/hero/ticker, deep-forest buttons/footer with
sage spotlight glow/borders, darker derived sage #4f6b4d for small eyebrow text
readability. Details.so-style interactions, Animate UI motion, Wishlist/Cart
pages, 560 products retained. QA screenshots laptop-sage.png / phone-sage.png.

## Grayish Soft Silver revert (2026-12-22, local preview, not pushed)
Sage contrast rejected by Saeed ("color contrast theek nahi hai") — reverted to
grayish Soft Silver (#f4f4f2 -> #e9eaeb -> #dde0e2) with charcoal buttons/footer
and gold spotlight accents. Details.so-style interactions, Animate UI motion,
Wishlist/Cart pages, v0 sidebar, 560 products retained. QA screenshots
laptop-grayish-revert.png / phone-grayish-revert.png.

## Blackish dark-gray theme (2026-12-22, local preview, not pushed)
Saeed: "Thora blackish ki taraf jao" — subtle dark shade, heavy gradient nahi.
Body #1d1e21 -> #161719 -> #101113, cards/paper #222429, ink #f2f3f4,
muted #a8adb5, lines #363a40, gold accent #d9b45b (spotlight borders/buttons
retained), light primary buttons for contrast, product photo wells stay
off-white #f7f7f5. Sidebar/header/ticker/drawer/modal/OTP all dark; phone
header tightened so menu+icons fit. Details.so-style interactions, Animate
UI product motion, Wishlist/Cart pages, v0 sidebar, 560 products retained.
QA (headless Chromium CDP): laptop 1440x900 + phone 390x844, 0px overflow,
12 cards/page, 0 console/page errors. Screenshots blackish-laptop.png /
blackish-shop.png / blackish-phone.png, qa-blackish-results.json.
