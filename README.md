# WordPress Performance Toolkit

> A collection of production-tested snippets, mu-plugins, and configurations for getting WordPress + WooCommerce sites to **Lighthouse 90+ on mobile** and all Core Web Vitals into the green zone.

Built from patterns I use on production stores (onthex.co, scalewithcfo.com).

![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![PHP](https://img.shields.io/badge/PHP-8.0+-777BB4?style=flat-square&logo=php&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-6.0+-21759B?style=flat-square&logo=wordpress&logoColor=white)

---

## What's inside

### `snippets/`
- **`defer-non-critical-scripts.php`** — Defer all non-critical JS without breaking jQuery dependencies
- **`preload-fonts.php`** — Preload above-the-fold custom fonts to fix CLS
- **`disable-unused-rest-routes.php`** — Trim REST API surface for security + speed
- **`wc-cart-fragments-conditional.php`** — Only load WooCommerce cart fragments on pages that need them (huge LCP win)
- **`remove-emoji-scripts.php`** — Drop WP's emoji handler (saves 2 requests + 30KB)

### `mu-plugins/`
- **`disable-admin-bar-frontend.php`** — Hide admin bar for non-admins to skip its CSS/JS
- **`disable-xmlrpc.php`** — Security + reduced surface area

### `configs/`
- **`htaccess-perf.txt`** — Browser caching, gzip, expires headers
- **`wp-rocket-recommended.json`** — WP Rocket settings I default to

### `audits/`
- **`lighthouse-quick-check.sh`** — Run Lighthouse against a list of URLs, output CSV summary

---

## How I use these

On a typical optimisation engagement:

1. Audit current state (Lighthouse mobile + GTmetrix waterfall)
2. Apply snippets one-by-one with measurements between
3. Configure caching layer (WP Rocket or LiteSpeed)
4. Image optimisation (WebP + lazy loading + proper sizes)
5. Re-audit, document before/after report

---

## Results on production sites I've worked on

| Site | Before (mobile) | After (mobile) | Wins |
|------|-----------------|----------------|------|
| Production WooCommerce store A | 42 | 91 | LCP 3.2s → 1.4s |
| ScaleWithCFO consulting site | (built clean) | 96 | All CWV green from launch |

*(Real numbers from sites I built/optimised, names anonymised where under NDA.)*

---

## License

MIT. Use freely, attribution appreciated.

---

**Built by [Nicolae Botnari](https://github.com/nicholasbotnari)** · London, UK · [LinkedIn](https://www.linkedin.com/in/nicolae-botnari-4b46a8241/)
