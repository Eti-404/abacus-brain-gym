# Comprehensive Site Analysis — Abacus Brain Gym

**Target:** https://abacusbraingymbd.com  
**Analyzed:** 2026-12-13

## 1. Architecture Overview
Abacus Brain Gym runs on WordPress `7.2` (PHP `8.3.37`) hosted on Hostinger with LiteSpeed Cache. The frontend is built using **Phlox Pro `5.17.7`** (`auxin-*` companion suite) and **Elementor `4.4.3`**, supplemented by **Depicter** sliders, **Fluent Forms** (`6` active forms for enrollment, appointments, events, contact, and subscriptions), **Chaty** WhatsApp/floating contact, and **GTranslate**.

All theme-level CSS customizations reside in WordPress Customizer Additional CSS (`post_type=custom_css`, ID `78`, ~152 KB), exported in `assets/css/phlox-pro-custom.css`. There is no custom WordPress plugin or child theme.

## 2. Live Frontend Structure (`/` Homepage)
- **Title:** `Homepage - Abacus Brain Gym`
- **H1:** `Unlock Your Child's Genius with Abacus Training`
- **Key Sections (H2s):**
  - `Empower Your Child Today`
  - `ABG Little Champ (Junior)` & `ABG Genius (Senior)`
  - `Why Abacus Math is the Secret to Mental Mastery`
  - `What sets Abacus Brain Gym apart from other learning programs`
  - `20+ Years` / `Global Network` / `Collaborations & Partnerships`
  - `Our Success Stories` (Testimonials)
  - `Start Your Child's Journey With Abacus`
  - `Frequently Asked Questions (FAQ)` & `Contact Us`
- **Media:** Gallery (`/gallery/`) embeds 6 hosted MP4 videos (`ABG-V01.mp4`, `ABG-V02.mp4`, `ABG-V03*.mp4`).

## 3. Gaps & Technical Debt
- **Demo Course Products:** `Featured Courses` on the homepage still displays 4 demo WooCommerce products (`Learn To Speak Like A Native Speaker`) from the original Phlox Institute demo import.
- **SEO & Slugs:** Homepage meta description is `Featured on`, and the sole published blog post keeps a 2019 demo slug (`the-5-books-bill-gates-you-should-read-this-summer`).
- **Page Hygiene:** Duplicate WooCommerce utility pages (`*-2`), `Sample Page` duplicates, and `Preview - Homepage Updates` (`/preview-updates/`) are all published.
- **Currency Mismatch Check:** `woocommerce_currency` is set to `USD`, whereas the site targets Bangladesh (`abacusbraingymbd.com`).

## 4. Recommended Next Steps
1. Replace or remove the 8 Phlox demo WooCommerce products (`ID 70`–`76`, `85`) with real Abacus courses or hide the shop section until ready.
2. Set proper Rank Math SEO title and meta description on `Homepage` (`115`) and fix the blog post `103` slug.
3. Unpublish or archive `/preview-updates/` (`1010`), `sample-page*`, and duplicate `*-2` WooCommerce pages.
4. Finalize and publish `Privacy Policy` (`ID 3`).
