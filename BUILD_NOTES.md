# Build Notes — Purelane Homepage → Shopify (Dawn)

## What was wrong with the original prototype file

- **Everything was hardcoded.** Product names, prices, "sold out" states, and images were
  written directly into the HTML/CSS as static text and custom SVG illustrations. None of it
  was connected to real product data, so a merchant could not change a price or swap a product
  without editing code.
- **No merchant editability.** There was no concept of sections, blocks, or settings — the whole
  page was one static file. Reordering a review, adding a new combo, or changing the hero copy
  all required a developer.
- **Custom SVG product art instead of real images.** Each product ("p-tap", "p-kitchen", etc.)
  was a hand-drawn inline SVG bottle. This doesn't scale — a real store needs actual product
  photography pulled from Shopify.
- **No handling for edge cases.** The prototype never showed what happens with a sold-out
  product, a product with no image, or a very long product title — those states simply didn't
  exist in the mock data.
- **Everything lived in one HTML file.** No separation between structural markup, reusable
  components, and styling — a maintenance risk as the page grows.
- **Performance:** all CSS/animation logic loaded globally on one page load, with no lazy
  loading strategy for images.

## What was changed

- Converted the prototype into **5 independent Shopify sections** (Hero, Shop grid,
  Best-selling combos, Bundles, Reviews), each with its own `{% schema %}` defining editable
  `settings` and repeatable `blocks`.
- **Shop grid** now pulls real products from a merchant-selected **collection** — price, image,
  availability, and title all come live from Shopify (`product.price`, `product.available`,
  `product.featured_image`, etc.), nothing is hardcoded.
- **Combos** use a `product_list` block setting so the merchant picks real products per combo;
  the combo's full price and "you save" amount are **calculated live** by summing the selected
  products' real prices and applying a merchant-set discount percentage — not typed in manually.
- **Bundles** (build-your-own-box tiers) keep merchant-editable price/qty text, since a tier
  represents a flexible "pick any N" offer rather than a single product — but the tier preview
  images are still pulled from real linked products.
- **Reviews** are now individual **blocks**, so a merchant can add, remove, or reorder them from
  the theme editor without touching code. The rail duplicates the block list once for a seamless
  marquee loop only when autoplay is on; otherwise it becomes a normal scrollable/keyboard-
  accessible row.
- Extracted **shared design tokens** (colors, spacing, glass effect, buttons, typography) into
  one global stylesheet (`base-purelane.css`) loaded once in `theme.liquid`, instead of repeating
  styles per section.
- Added explicit handling for the three required edge cases:
  - **Sold out** → badge shown automatically from `product.available`, Add to cart disabled.
  - **No image** → placeholder SVG shown instead of a broken image.
  - **Long title** → clamped to 2 lines via CSS `line-clamp` so the card layout never breaks.
- Images use `image_url` + `image_tag` with responsive `widths` and `loading="lazy"` for
  performance; the scroll-reveal animation respects `prefers-reduced-motion`.
  
 Where AI assistance needed correction / had gaps

- The first pass of sections rendered with broken styling because the shared design tokens
  (colors, glass effect, button styles, typography) hadn't been extracted into a global
  stylesheet — each section assumed variables that weren't defined anywhere yet. This had to be
  caught by visually checking the theme editor preview and fixed with a dedicated
  `base-purelane.css` loaded in `theme.liquid`.
- AI-generated Liquid needed manual verification against Shopify's actual object model
  (e.g. `product.compare_at_price`, `metafields.reviews.rating`) since a wrong assumption here
  fails silently in the theme editor rather than throwing a clear error.
- Git/GitHub setup (repo creation, resolving a rejected push caused by GitHub's own
  auto-generated README colliding with the local history) required step-by-step troubleshooting
  rather than one-shot automation.
## What I'd do with more time

- Wire the reviews section to a real reviews app via metafields instead of manually entered
  block text, so ratings stay in sync with actual verified purchases.
- Add a proper "Bundle" Shopify native product (using Shopify's bundles feature or a
  selling-plan/app) so the Bundles tier add-to-cart actually adds real line items instead of
  linking to `#shop`.
- Write automated visual regression tests (e.g. Playwright + screenshot diffing) across the
  375px–1440px range instead of manual resizing in the browser.
- Move repeated markup patterns (star rating, price-with-compare-at) into shared `snippets/` to
  reduce duplication across the four sections that show pricing.
- Run a full Lighthouse/Core Web Vitals pass and optimize the largest images further (WebP,
  explicit width/height to avoid layout shift).
