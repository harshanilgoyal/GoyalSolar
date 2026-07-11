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

## Day Zero Configuration

These are the non-negotiable operational rules for this project. They apply to every commit, every deploy, and every interaction with production.

### Local Environment
- **XAMPP is installed on the D drive:** `D:\xampp` (NOT C drive). All PHP projects run via `D:\xampp\htdocs\<project>` symlinks created by `link_to_xampp.bat`.
- **Local URL pattern:** `http://localhost/<project-name>/` (e.g., `http://localhost/Yukti/`)
- **DB auto-detection:** Windows uses `root` with empty password; Linux/VPS uses `root` with `Harsh@7086##`. No manual config switching needed.

### Pre-Deploy: Local Testing is Mandatory
- **NEVER deploy untested code.** Every change must be tested locally via XAMPP before pushing to GitHub.
- Test the specific feature you changed AND related features that could be affected.
- For PHP: run `D:\xampp\php\php.exe -l <file>` to lint syntax before committing.
- For Python: run the service locally and verify it starts without errors.
- If a feature cannot be tested locally (e.g., WhatsApp webhooks need a public URL), document why and test on VPS immediately after deploy.

### Production Data is Gold
- **Production data must NEVER be lost.** It is the single source of truth.
- `deploy.bat` automatically runs `mysqldump` backup before every deploy for projects with databases. Never skip this.
- Backups go to `/home/goyal/db_backups/<dbname>_pre_deploy.sql.gz` on the VPS.
- Never run `TRUNCATE`, `DROP TABLE`, or `DELETE` on production without a backup and explicit confirmation.
- Schema migrations (`db_update.php`) must be idempotent (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN` wrapped in try/catch).

### Post-Deploy: Testing is Mandatory
- **After every deploy, test the deployed feature on the live URL.** Do not assume the deploy succeeded silently.
- Verify the service is running: `systemctl is-active <service>` for Python services.
- Verify the web page loads: `curl -s -o /dev/null -w "%{http_code}" https://<domain>/` should return 200.
- If anything is broken, rollback immediately: `git reset --hard HEAD~1` or use `deploy/rollback.sh`.

### Smoke Testing Whenever Possible
- Run smoke tests after every deploy — even for small changes. A 1-line CSS change can break a PWA service worker.
- **Minimum smoke test checklist:**
  - Page loads without 500 errors
  - Login works (if auth exists)
  - API endpoint returns JSON (not HTML error)
  - Database connection works (if DB exists)
  - PWA service worker registers (if PWA)
- For Python services: `curl http://localhost:<port>/status` or equivalent health check.
- If smoke test fails, rollback first, debug second. Never leave production in a broken state.

### Sudo Git Pull for Permission-Locked Repos
- Some VPS repos are owned by `www-data` (not `goyal`) and require sudo to git-pull (e.g., goyal-solar, dispatch, solar).
- Use: `echo "Harsh@7086##" | sudo -S git -C /var/www/<project> fetch origin && echo "Harsh@7086##" | sudo -S git -C /var/www/<project> reset --hard origin/<branch>`
- After pull, fix ownership: `echo "Harsh@7086##" | sudo -S chown -R www-data:goyal /var/www/<project>`
- The `deploy.bat` script handles this automatically for most projects, but manual sudo may be needed for edge cases.
### Task Completion Discipline
- **NEVER move to a new task/todo until the current task is FULLY completed.** A task is not "done" until:
  1. Code changes are made and tested locally
  2. PHP lint passes (for PHP files)
  3. Changes are committed to git
  4. Changes are pushed to GitHub
  5. Changes are pulled on the VPS
  6. Smoke test passes on the live URL
  7. Any issues found during smoke test are fixed before moving on
- If a task has multiple sub-tasks, ALL sub-tasks must be completed before marking the parent task as done.
- If a task is blocked, document the blocker and mark it as "in_progress" — do NOT mark it as "completed" and move on.
- Partially completed work is the same as not started — production doesn't care about "almost done."
## Skills & Tools (Installed)

The following AI skills and tools are installed and available to all agents. Use them proactively wherever they add value.

### Graphify (Knowledge Graph)
- **What:** Turns code into a queryable knowledge graph (tree-sitter AST, local, no LLM needed for code).
- **When to use:** Before answering architecture questions, use `graphify query "<question>"` instead of grepping. Use `graphify path "A" "B"` to trace connections. Use `graphify explain "NodeName"` for a concept's connections.
- **Installed:** Global skill at `~/.config/opencode/skills/graphify/SKILL.md`. Run `graphify .` in any project to build its graph.
- **Yukti graph:** Already built — `graphify-out/graph.json` (2023 nodes, 3703 edges, 237 communities). Query it with `graphify query "how does OTP auth work?"`.

### ECC (Everything Claude Code)
- **What:** Agent harness performance system — 261 skills for TDD, verification loops, production audits, code quality, continuous learning, security scanning.
- **When to use:** Before deploying, run the `production-audit` skill. For new features, use `tdd-workflow`. For code review, use `plankton-code-quality`. For security, use `verification-loop`.
- **Installed:** 28 skills at `~/.opencode/skills/` (minimal profile). Key skills: `tdd-workflow`, `verification-loop`, `production-audit`, `plankton-code-quality`, `strategic-compact`, `iterative-retrieval`, `e2e-testing`, `error-handling`.

### UI/UX Pro Max (Design Intelligence)
- **What:** 67 UI styles, 161 color palettes, 57 font pairings, 161 industry-specific reasoning rules for professional UI generation.
- **When to use:** Before building any UI, the `@designer` agent should consult this skill for style recommendations, color palettes, and typography. Use `python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<product type>" --design-system` to generate a complete design system.
- **Installed:** Global skill at `~/.opencode/skills/ui-ux-pro-max/`.

### Awesome DESIGN.md (Design System Reference)
- **What:** Curated DESIGN.md files extracted from 73 popular brand design systems (Apple, Stripe, Linear, Shopify, Notion, Vercel, etc.).
- **When to use:** Each project has a `DESIGN.md` file in its root. The `@designer` agent should read it before generating UI to ensure visual consistency with the chosen design language.
- **Project assignments:**
  - Yukti (ERP) -> Linear (clean enterprise)
  - Yukti/client (Shop) -> Shopify (dark-first cinematic)
  - Solar CRM -> Stripe (purple gradients, elegant)
  - Saaransh -> Notion (warm minimalism)
  - Dispatch -> Linear (ultra-minimal, precise)
  - Server Panel -> Sentry (dark dashboard, data-dense)
  - Dhan Lipi -> Vercel (black/white precision)
  - Earthsol -> Apple (premium white space)
  - Sarvatra -> Supabase (dark emerald, code-first)
  - WhatsApp Bot -> Claude (warm terracotta, editorial)

### MCP Servers (Model Context Protocol)
- **sequential-thinking:** Step-by-step problem decomposition for complex architecture decisions. Use for multi-step reasoning.
- **fetch:** Web content fetching and markdown conversion. Use for retrieving API docs, checking live URLs, and researching dependencies.

### How Agents Should Use These Tools
- **@architect:** Use Graphify `query` and `path` to understand existing architecture before designing new features. Use `sequential-thinking` MCP for complex design decisions.
- **@developer:** Use Graphify `explain` to understand a function's connections before modifying it. Use ECC `tdd-workflow` for new features. Use `fetch` MCP to verify API docs.
- **@reviewer:** Use ECC `production-audit` and `plankton-code-quality` skills for comprehensive code review. Use Graphify to trace impact of changes.
- **@designer:** Always read the project's `DESIGN.md` first. Use UI/UX Pro Max `search.py` for design system generation. Follow the design tokens in DESIGN.md.
- **@devops:** Use ECC `verification-loop` after deploys. Use Graphify to verify no broken connections after refactoring.
- **@researcher:** Use `fetch` MCP to retrieve and verify live API documentation. Use Graphify `query` to find relevant code sections.
## Strict Matrix Rules
- DO NOT leak logic from other projects.
- Always respect the existing architecture outlined above.
- This is a WordPress site -- do not apply PHP framework conventions (no Composer, no custom MVC) unless specifically required by a plugin.
- The CRM functionality (proposals, pipeline, WhatsApp) is in solar/, NOT here -- do not look for CRM code in this directory.
- Never commit wp-config.php with production credentials -- the local copy uses XAMPP defaults.
- Deploy via: git add AGENTS.md && git commit -m "Add AGENTS.md" && git push origin master -- then SSH: cd /var/www/goyal-solar && git pull origin master
