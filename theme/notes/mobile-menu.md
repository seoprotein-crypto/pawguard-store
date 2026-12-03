# Mobile menu (pg-mobile-menu)
- snippets/pg-mobile-menu.liquid renders the whole mobile drawer content (search, Cyber Week banner, Shop card + Gut Check promo, Gut & parasite product row, Shop all, Help links, trust line).
- Hooked into Horizon's snippets/header-drawer.liquid (2 lines added):
  - before the first `<button class="button close-button menu-drawer__close-button ...">`:
    `{%- if data_header_drawer_type == 'mobile-drawer' -%}{% render 'pg-mobile-menu' %}{%- else -%}`
  - before the `</div>` that closes `.menu-drawer` (just above `<div class="menu-drawer__backdrop"`): `{%- endif -%}`
- Sale banner: rendered only while now < 1796619600 (2026-12-07T05:00:00Z) and also hidden by the sale-bar JS (data-pg-sale-only).
- Images come from Shopify Files via images['file.jpg']: pawguard-hero-desktop.jpg (sale), pawguard-kitchen-dog-lap.jpg (Gut Check), pawguard-parasite-cleanse-drops-1-bottle.jpg (product row).
