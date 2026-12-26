# SKYNVO storefront preview
A responsive, buildless frontend. Serve dist/ with any static web server.
Product data is a snapshot of the public SKYNVO WooCommerce Store API on 26 Dec 2026, with downloaded catalogue imagery. Existing brand images and links are retained.
Local bag and wishlist use browser localStorage. No payments, order processing, personal data collection, or live inventory synchronization are implemented. Products with complex variations are configured on the existing storefront. To launch this as the production store, integrate the WooCommerce session/cart/checkout and verify variant inventory, prices, policies, analytics, and payment/shipping before replacing the current website.

## GitHub Pages
The docs/ directory is a non-transactional design prototype for development review, separate from the complete source in dist/. No customer data, payment processing, or real order submission is enabled on the hosted demo.
