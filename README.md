# Abacus Brain Gym

Project notes, theme CSS backup, and site audit for [abacusbraingymbd.com](https://abacusbraingymbd.com).

The site runs on WordPress 7.2 (PHP 8.3.37 on Hostinger) using Phlox Pro (5.17.7), Elementor, Depicter, Fluent Forms, and WooCommerce. All custom styling sits in the WordPress Customizer (`assets/css/phlox-pro-custom.css`) rather than a child theme.

## What's in here

- `assets/css/phlox-pro-custom.css` - exported custom CSS from Customizer (post ID 78)
- `docs/platform-and-plugins.md` - active theme and installed plugin versions
- `docs/content-and-forms.md` - pages, menus, Fluent Forms, and WooCommerce products
- `docs/known-issues.md` - cleanup items found on the live site
- `ANALYSIS.md` and `STATUS.md` - notes on current condition and pending fixes

## Current notes

The public site loads normally (`HTTP 200`). There is still some leftover demo content from the Phlox theme import, mainly 8 WooCommerce products titled "Learn To Speak Like A Native Speaker" showing up under Featured Courses, duplicate WooCommerce pages (`cart-2`, `checkout-2`, etc.), and an unedited homepage meta description (`Featured on`).
