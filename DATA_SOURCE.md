# Data source — Virtual Shopping previews

- Source: Kaggle CSVs supplied locally in `/tmp/kag/` (Amazon India product listings):
  `All Electronics.csv`, `Amazon Fashion.csv`, `All Home and Kitchen.csv`,
  `All Sports Fitness and Outdoors.csv`.
- Columns used: `name, main_category, image, ratings, no_of_ratings, discount_price, actual_price`.
- Selection: 12 per file = 48 products, rating >= 4.2, at least 1,500 ratings,
  valid image URL and discount price below actual price, ranked by rating/popularity/discount
  with brand-name diversity. Category shown in the UI is the source-file category
  (Electronics / Fashion / Home & Kitchen / Sports & Fitness); the original
  `main_category` value is kept in `products.json`.
- Prices: original prices are in Indian rupees (₹). Converted to PKR at
  **PKR = ₹ x 3.3**, rounded to the nearest rupee. This is an indicative
  preview conversion, not a live exchange rate.
- Images are the real product image URLs from the CSVs (Amazon media CDN),
  loaded directly; no synthetic/demo product images.
- `products.json` is the extracted dataset. `index.html` embeds the same data
  inline so the preview also works opened as a local file (file://), where
  fetch() of a local JSON would be blocked.
- 16 of the 48 image URLs contained a `/W/IMAGERENDERING_.../` path segment
  that now returns HTTP 400 from the Amazon CDN; that segment was stripped,
  leaving the canonical `/images/I/...` URL for the same real product image
  (verified HTTP 200).
- The 48 real product images were also downloaded into `images/<id>.jpg`
  (original CDN URL kept as `image_url` in `products.json`; `image` points to
  the local copy) so previews render offline / from file:// and QA screenshots
  show the real images. No image was generated or substituted.
