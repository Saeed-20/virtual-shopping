# Virtual Shopping — final local build (Type 1: Premium Editorial)

Renamed from "Saeed Ka Bazaar". English only. Deployed on Vercel.

## Open it
`python3 -m http.server 8765` in this folder, then http://127.0.0.1:8765/
(or open `index.html` directly — data and images are local.)

## What's in it
- Premium Editorial design: cream/black/orange, Georgia serif hero, spotlight-hover cards (Tailwind via local `tailwind.js` + custom CSS).
- 48 real products from Kaggle Amazon listings (see DATA_SOURCE.md): search, category pills, 6 sorts, real images/ratings/discounts, prices in PKR (₹ x3.3).
- Cart drawer: add/remove/quantity, persisted in localStorage, free delivery over PKR 5,000 (else PKR 250), demo order confirmation.
- Quick-view modal per product.
- Login: email or phone toggle → 6-digit verification code → OTP boxes (auto-advance/paste) → persisted session, logout. Checkout requires sign-in.

## Auth provider note (important)
Login codes are currently generated locally and shown in a demo toast — this is NOT real delivery. For production, connect a real provider (Supabase Auth or Firebase Auth for email+phone, Twilio Verify for SMS) so codes are sent to the user's actual email/phone and verified server-side. Never show a real code on screen. Checkout likewise needs a payment provider for real orders.

## QA
`screenshots/` laptop+phone (+cart, quick view, login OTP), `preview.mp4` labelled slideshow of QA shots.
