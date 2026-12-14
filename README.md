# Karen Chau Designs -- Shop (`shop.karenchaudesigns.com`)

Dedicated subdomain repository for **Karen Chau Designs** storefronts, Zazzle gifts, physical 3D prints, studio supplies, filaments, and promo codes, built with Jekyll for GitHub Pages.

## Ecosystem Repositories

- **Main Site:** [`www.karenchaudesigns.com`](https://www.karenchaudesigns.com) (`karenchaudesigns/website`)
- **Learn & Tutorials:** [`learn.karenchaudesigns.com`](https://learn.karenchaudesigns.com) (`karenchaudesigns/website-learn`)
- **3D Model Catalog:** [`models.karenchaudesigns.com`](https://models.karenchaudesigns.com) (`karenchaudesigns/3d-model-catalog`)
- **Sell (Print & Profit):** [`sell.karenchaudesigns.com`](https://sell.karenchaudesigns.com) (`karenchaudesigns/website-sell`)
- **Shop:** [`shop.karenchaudesigns.com`](https://shop.karenchaudesigns.com) (`karenchaudesigns/website-shop`)
- **Blog & Studio Notes:** [`blog.karenchaudesigns.com`](https://blog.karenchaudesigns.com) (`karenchaudesigns/blog`)

---

## Repository Structure & Routes

```text
website-shop/
├── _config.yml                   # Site settings + links / preview_links cross-site registry
├── _data/
│   ├── shop.yml                  # Shop pillars, Zazzle stores/items, 3D prints, supplies, filament & promo codes
│   └── site_links.yml            # Shared social, community, 3D platform, and Ko-fi links
├── _includes/                    # Shared header, footer, link-url resolver, icons, shop-subnav
├── _layouts/default.html         # Base HTML shell, theme bootstrap, OG/Twitter/JSON-LD, GA4
├── assets/
│   ├── css/style.css             # Shared Crisp Maker Lab design system
│   ├── css/shop.css              # Shop-specific layout styles
│   └── images/shop/              # Shop photography & brand logos (brands/)
├── index.html                    # Shop Hub (/)
├── zazzle.html                   # Zazzle Print-on-Demand (/zazzle/)
├── 3d-printed-products.html      # Physical 3D Prints & Authorized Sellers (/3d-printed-products/)
├── supplies.html                 # Studio Supplies & Tools (/supplies/)
├── filament.html                 # 3D Printing Filament (/filament/)
├── promo-codes.html              # Promo Codes & Referrals (/promo-codes/)
├── 404.html                      # Custom 404 page
├── robots.txt                    # Search engine rules pointing to sitemap.xml
└── Gemfile                       # github-pages & webrick dependencies
```

---

## Content Editing

- **Update Zazzle items, authorized sellers, supplies, filaments, or promo codes:** Edit `_data/shop.yml`.
- **Update social, community, or 3D platform links:** Edit `_data/site_links.yml`.

---

## Local Preview

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open `http://127.0.0.1:4000`.

---

## GitHub Pages & Custom Domain Cutover (`shop.karenchaudesigns.com`)

`url` and `baseurl` are intentionally omitted from `_config.yml` so GitHub Pages (`jekyll-github-metadata`) automatically:

- Uses `preview_links` (pointing to `karenchaudesigns.github.io/website*`) while previewing at `https://karenchaudesigns.github.io/website-shop/`
- Switches to production `links` (`https://www|learn|sell.karenchaudesigns.com`) once a custom domain is attached

When ready to switch to `shop.karenchaudesigns.com`:

1. In your DNS provider, add a `CNAME` record for `shop` pointing to `karenchaudesigns.github.io`.
2. In GitHub repo **Settings → Pages**, enter `shop.karenchaudesigns.com` under **Custom domain** and click **Save** (GitHub creates the `CNAME` file automatically on `main`).
3. Wait for DNS/certificate verification, then enable **Enforce HTTPS**.
