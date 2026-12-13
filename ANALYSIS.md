# Site Analysis - Abacus Brain Gym

Checked `https://abacusbraingymbd.com` on Dec 13, 2026.

## Setup

WordPress 7.2 on PHP 8.3.37 (Hostinger + LiteSpeed Cache). Frontend is built with Phlox Pro 5.17.7, Elementor 4.4.3, and Depicter sliders. Lead capture and enrollment run through 6 Fluent Forms (contact, subscription, event registration, appointments, and program enrollment).

There is no custom plugin or child theme; theme styling is stored in Customizer Additional CSS (`assets/css/phlox-pro-custom.css`).

## What needs fixing

1. **Leftover demo products:** All 8 published WooCommerce products (IDs 70-76 and 85) are still named "Learn To Speak Like A Native Speaker" from the original Phlox demo, and four of them render directly on the homepage under Featured Courses.
2. **SEO metadata and slugs:** Homepage `<meta name="description">` currently reads `Featured on`, and blog post 103 ("Unlocking the Power of Abacus Training...") still uses the old slug `/the-5-books-bill-gates-you-should-read-this-summer/`.
3. **Extra pages left published:** Duplicate WooCommerce pages (`cart-2`, `checkout-2`, `my-account-2`, `wishlist-2`), `sample-page` / `sample-page-2`, old 2019 demo pages, and `preview-updates` (post 1010) are still live. `Privacy Policy` (post 3) is still in draft.
4. **Currency setting:** WooCommerce currency is set to `USD` even though the site is for Bangladesh (`abacusbraingymbd.com`).
