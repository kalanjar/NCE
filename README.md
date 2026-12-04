# NSE STUDIO — Four Essential Sock Colors

**Nature + Science + Everyday**

A focused concept storefront showing four crew-sock color variants only: Ivory, Burgundy, Slate Blue and Black. Product images and prices are illustrative; no real checkout or ordering is available.

[English](README.md) · [فارسی](README.fa.md)

An editorial sock storefront built around an ivory, burgundy, slate blue and black collection. The interface is English; repository documentation is available in English and Persian.

## Run locally

No installation or build step is required. From the repository root:

```sh
python3 -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

If Node.js is installed, the optional shortcuts are:

```sh
npm run dev
npm run check
```

`npm run check` validates JavaScript syntax. It is not a browser or integration test.

## Included

- Sock-only homepage with four displayed colors: Ivory, Burgundy, Slate Blue and Black.
- Editorial campaign, signature motif story, four-color product catalog and demo Quick Order.
- Wishlist and shopping bag with browser-local persistence.
- Responsive desktop/mobile styles and keyboard-operable dialogs.
- Product image assets from previous concepts retained in the repository as an archive; underwear and tank tops are not shown on the homepage.

## Project structure

```text
dist/
  index.html            Page markup and dialogs
  styles.css            Responsive design and component states
  concepts.css          2026 Edit and concept detail page styles
  app.js                Catalog and shopping interactions
  assets/               Optimized product and campaign images
.openai/hosting.json    Existing private Sites project configuration
docs/DESIGN.md          Design decisions and asset provenance
README.fa.md           Persian documentation
```

Serve `dist/` on any static web host. The Sites manifest points to the same directory. The project does not require a framework, package installation or a backend.

## Demo boundaries

This is a **concept store**, not a production commerce service. Prices are illustrative USD values. Shipping is illustrated as $5, or free from a $50 subtotal. There is no checkout provider, payment collection, order submission, inventory synchronization or shipping fulfilment. The review screen explicitly states that no order has been placed.

Bag and wishlist data stay in the visitor’s browser. Google Fonts serves Cormorant Garamond and Montserrat. No analytics or connector access is configured.

The photography and collection board are concept assets. Product appearance, fabric specifications, measurements and commercial rights should be confirmed before a real retail launch. See [design and asset notes](docs/DESIGN.md).

## Validation

Earlier versions of the homepage and five concept pages were rendered in Chromium at 1440×900 and 390×844. All detail routes returned HTTP 200, all five product images loaded, and neither viewport showed document-level horizontal overflow or page errors. The original shopping flow was previously checked for style switching, required-size errors, bag updates, order review, search, wishlist and mobile navigation. `npm run check` validates JavaScript syntax.

---

<div dir="rtl">

## راهنمای فارسی

این پروژه یک فروشگاه مفهومی جوراب با هویت بصری **NSE STUDIO** است. رابط وب‌سایت انگلیسی است و مستندات مخزن به دو زبان انگلیسی و فارسی ارائه می‌شوند.

برای راه‌اندازی محلی، توضیح قابلیت‌ها و محدودیت‌های نسخه نمایشی، [راهنمای کامل فارسی](README.fa.md) را بخوانید.

</div>

## Four-color update (December 2026)

The public-facing static site now presents only four illustrative crew sock variants. Older concept images remain in `dist/assets/` for historical reference, but five obsolete concept detail HTML pages were removed from the published `dist/` directory. The four variants currently reuse existing concept photography. The burgundy (#4F1C17) and slate blue (#49565C) swatches and labels are updated in the site, but legacy olive/grey product imagery does not yet depict these exact fabric colors. Final color-matched product imagery, manufacturing samples and standardized photography are still needed. The site remains a demo and no orders are processed.
