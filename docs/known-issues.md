# Known Issues & Cleanup Backlog — Abacus Brain Gym

1. **Leftover Phlox Demo WooCommerce Products on Homepage**
   - The homepage renders 4 featured product cards titled `"Learn To Speak Like A Native Speaker"` linking to `/product/learn-to-speak-like-a-native-speaker/` (`-2`, `-3`, `-4`).
   - All 8 WooCommerce products (`ID 70`–`76`, `85`) carry this demo title.

2. **Unpolished Homepage SEO Metadata**
   - `<title>` is `Homepage - Abacus Brain Gym`.
   - `<meta name="description">` is currently `Featured on` (likely auto-pulled from an Elementor widget heading by Rank Math).

3. **Duplicate Pages & Demo Slugs**
   - Duplicate WooCommerce pages exist (`cart-2`, `checkout-2`, `my-account-2`, `wishlist-2`).
   - Sample pages (`sample-page`, `sample-page-2`) and 2019 Phlox demo pages (`home`, `about`, `contact`, `blog` IDs `86`–`89`) remain published.
   - Blog post ID `103` (*"Unlocking the Power of Abacus Training..."*) still uses the demo slug `the-5-books-bill-gates-you-should-read-this-summer`.

4. **Draft Privacy Policy & Staging Preview Page**
   - `Privacy Policy` (`ID 3`) is still `draft`.
   - `Preview - Homepage Updates` (`ID 1010`, modified `2026-11-22`) is published publicly at `/preview-updates/`.

5. **Missing `404.php` Template**
   - `site_info` reports `404.php` missing from the active `phlox-pro` template list check.
