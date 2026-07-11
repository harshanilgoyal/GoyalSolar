# Project Identity

Goyal Solar is a WordPress + WooCommerce e-commerce store for Goyal Solar Energy. It is the customer-facing online store, NOT the CRM (CRM code lives in the solar/ directory). It uses the Flatsome theme (v3.13.1) with 27 plugins including WooCommerce, checkout optimization, payment gateways (Paytm), shipping (Shiprocket), PDF invoices, SEO (Yoast), caching (WP Rocket), and WebP image conversion. It also hosts the Earthsol brand site at /Earthsol/ and the Yukti client shop at /gsshop/.

## Tech Stack & Infrastructure
- **Frontend:** WordPress + Flatsome theme 3.13.1 (UX Builder), jQuery, plugin-bundled assets
- **Backend:** PHP 8.1, WordPress core, WooCommerce, FastCGI via unix:/run/php/php8.1-fpm.sock
- **Database:** MySQL/MariaDB 10.6.23 (goyalsolar database, utf8mb4 charset, wp_ table prefix)
- **Deployment:** VPS 72.61.253.237 at /var/www/goyal-solar (goyalsolar.com, Cloudflare-proxied); GitHub: harshanilgoyal/goyalsolar (branch: master); local dev via XAMPP (root/empty password)

## VPS Nginx Configuration
- **Domain:** goyalsolar.com + www.goyalsolar.com (Cloudflare-PROXIED)
- **SSL cert:** /etc/nginx/ssl/goyalsolar.crt (CUSTOM, non-Let's Encrypt)
- **Root:** /var/www/goyal-solar | **Index:** index.php index.html
- **Sub-paths hosted:**
  - /Earthsol/ -> /var/www/earthsol/ (Earthsol brand site, Cloudflare zone rewrite)
  - /gsshop/ -> /var/www/yukti/client/ (Yukti client shop, Cloudflare zone rewrite for goyalsolar.shop)
- **Cloudflare real IP:** set_real_ip_from for all Cloudflare IP ranges, real_ip_header CF-Connecting-IP
- **Security:** blocks .ht, .git, wp-config.php | **Upload:** 64M
- **WordPress permalinks:** try_files $uri $uri/ /index.php?$args
- **No systemd service** (pure PHP-FPM via WordPress)

## Database & Architecture Summary

Standard WordPress + WooCommerce database schema. wp-config.php defines: DB_NAME goyalsolar, DB_USER root, DB_PASSWORD empty (local dev), DB_HOST localhost, DB_CHARSET utf8mb4, table prefix wp_. Additional defines: WP_CACHE true (WP Rocket), WP_DEBUG false, WP_AUTO_UPDATE_CORE minor, FS_METHOD direct, WP_POST_REVISIONS 3, AUTOSAVE_INTERVAL 120, EMPTY_TRASH_DAYS 7, WP_MEMORY_LIMIT 256M, WP_MAX_MEMORY_LIMIT 512M.

## Core Business Logic & Historical Context

- **IMPORTANT (PORTFOLIO_AUDIT_REPORT.md F08):** The goyal-solar/ directory is the WordPress/WooCommerce store. The actual Goyal Solar CRM code (7-stage pipeline, proposals, WhatsApp, Google Sheets import) lives in solar/, NOT here. Do not confuse the two.
- **Theme:** Flatsome 3.13.1 by UX-Themes -- commercial Multi-Purpose Responsive WooCommerce Theme (ThemeForest license). Includes full WooCommerce template overrides, UX Builder, and custom page templates.
- **27 Plugins:** Key plugins include WooCommerce (core), Checkout for WooCommerce (CFW), XT Woo Floating Cart, NextMove Thank You Page, Paytm Payments, Shiprocket, WooCommerce PDF Invoices/Packing Slips, YITH Wishlist Premium, YITH Badge Management Premium, YITH Featured Audio/Video Content Premium, Yoast SEO, Schema, Contact Form 7, WPForms Lite, Jetpack, WP Rocket (premium), WebP Converter for Media, WP Mail SMTP Pro.
- **No README.md:** Only standard WordPress readme.html exists at top level.
- **Security:** Local copy uses root with empty password -- this is a local-dev XAMPP configuration. Production DB credentials would differ on the live host.

## Strict Matrix Rules
- DO NOT leak logic from other projects.
- Always respect the existing architecture outlined above.
- This is a WordPress site -- do not apply PHP framework conventions (no Composer, no custom MVC) unless specifically required by a plugin.
- The CRM functionality (proposals, pipeline, WhatsApp) is in solar/, NOT here -- do not look for CRM code in this directory.
- Never commit wp-config.php with production credentials -- the local copy uses XAMPP defaults.
- Deploy via: git add AGENTS.md && git commit -m "Add AGENTS.md" && git push origin master -- then SSH: cd /var/www/goyal-solar && git pull origin master
