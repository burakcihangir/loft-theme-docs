# Loft — Interior-Design Studio Shopify Theme

**A calm, architectural Shopify theme for furniture, lighting and homeware brands** — built around full-bleed room scenes, a magazine-style asymmetric layout, and the kind of dimension-led product pages that big-ticket furniture buyers actually need before they commit.

Loft is for studios and stores that sell *considered* pieces: solid-wood furniture, made-to-order upholstery, stone and ceramic objects, lighting. If your catalogue is photographed like an architecture spread and your customers care about size, finish and material, this theme was made for you.

---

## Why Loft

Most furniture themes are pretty but generic. Loft leads with the three things that actually sell furniture online — **how big it is, what it's made of, and how it looks in a real room** — and ships them as native sections that need no apps.

- **Editorial, monochrome interior-design look** — full-bleed room scenes, hairline rules, severe whitespace, sharp 0px corners and a geometric-sans wordmark. Quiet and premium, not a bright catalog grid.
- **Built for big products** — dimension specs, finish options, scale references and shop-the-look hotspots are first-class, not afterthoughts.
- **Fast, accessible, Online Store 2.0** — drag-and-drop sections on every page, theme-check clean, no app required for the core experience.

---

## Key features

### Niche-killer sections (what sets Loft apart)

- **Shoppable room-scene hotspot hero** — the homepage opens on one full-bleed room photograph with positioned "+" hotspot markers placed by x/y percentage over individual pieces. Clicking a hotspot opens a product-card popover (image, price, link) so visitors can *shop the look* directly from the scene — no app needed. Also runs as a standard (non-hero) section anywhere on the site, and supports optional 3D/AR via `<model-viewer>` using the theme's rich-media plumbing.
- **Dimension & spec strip** — a furniture-grade specification table: Width × Depth × Height, weight, seat height and material, with a **metric / imperial toggle** and a to-scale silhouette shown next to a 6 ft / 1.8 m human reference. Values resolve automatically from product metafields (the `custom` namespace) with manual per-section overrides, so it works on a product page or as a standalone showcase.
- **Finish & material swatch gallery** — texture/finish tiles behave as a selectable group; choosing a swatch cross-fades the large preview image and updates the finish name and description. Each finish is a block with its own large image plus a swatch chip (image, colour, or asset texture). Perfect for made-to-order wood finishes and upholstery, and works standalone or paired with a product.
- **Lookbook** — an asymmetric magazine-style mosaic of editorial room scenes (mix of tall and wide cells), each tagged to a room.
- **Shop by room** — an overlay-card collection list for routing visitors to Living, Dining, Bedroom, Studio, Lighting and Objects collections.
- **Material story / editorial-split** — image-and-text "how it's made" and craft-index sections for telling the studio and materials story.
- **Reviews** — customer "real home" photo testimonials, plus a subscribe/set-promo section for bundled offers on a dark warm-charcoal scheme.

### General features

- **Online Store 2.0 throughout** — every template is JSON-based, so you can add, remove and reorder sections (and use app blocks) on the home page, product, collection, blog, article, page, cart and search via the theme editor.
- **Color schemes** — a full color-scheme group (backgrounds, surfaces, borders, text, headings, muted, accent and on-accent). Loft ships in its signature greige-monochrome palette with a single muted olive-brass accent, and every token is editable; assign different schemes per section.
- **`font_picker` typography** — heading, subheading and body fonts are chosen from Shopify's native font library (default geometric-sans for headings, a clean sans for body). No self-hosted fonts to manage; Shopify serves and renders them.
- **Rich-media product gallery** — the product page gallery supports images plus video and 3D / AR models (`model-viewer`), with all gallery, variant, buy and gift JS hooks preserved.
- **Predictive search** — live search suggestions as customers type, backed by a full search results page and search template.
- **Mobile sticky add-to-cart** — a pinned add-to-cart bar with a quantity stepper stays visible as shoppers scroll the product page on mobile.
- **Gift cards** — a dedicated gift-card template.
- **Cart drawer** — a slide-out cart drawer alongside the full cart page.
- **Product recommendations** — native related-product and recommendation sections.
- **Trust bar, FAQ, multicolumn, logo list, newsletter + newsletter popup, announcement bar, slideshow, hero, rich text and custom-liquid** sections for everything else.
- **Accessibility** — semantic markup, ARIA labels on interactive controls, keyboard-operable hotspots and swatches, visible focus states and proper heading structure, targeting WCAG-aligned scores.
- **Performance** — lightweight first-party JavaScript, lazy-loaded imagery with focal-point cropping, and eager-loaded hero media, aimed at strong Lighthouse performance.
- **Full schema internationalization** — all theme-editor labels are translatable, with locale files included.

---

## What's included

**Templates**

- Home page (`index`)
- Product (`product`) + rich-media gallery, dimension strip, finish swatches
- Collection (`collection`) + a collection-list page (`list-collections`)
- Cart (`cart`) + slide-out cart drawer
- Search (`search`) with predictive search
- Blog (`blog`) and Article (`article`)
- Pages: default `page`, **About** (`page.about`) and **Contact** (`page.contact`)
- Password (`password`) and 404 (`404`)
- Gift card (`gift_card`)
- Full customer account set: login, register, account, addresses, order, reset password, activate account

**Sections (~40)** including: room-scene-hotspot, dimension-spec-strip, finish-swatch-gallery, lookbook, collection-list (shop by room), editorial-split, material-story, reviews, subscribe-promo, featured-products, product-recommendations, product-facts, slideshow, hero, rich-text, multicolumn, logo-list, trust-bar, faq, newsletter, newsletter-popup, announcement, header, footer, cart-drawer, custom-liquid, and all the `main-*` template sections (product, collection, cart, search, blog, article, page, contact, password, 404, and the customer-account sections).

---

## Installation

1. Download the theme `.zip` file you received.
2. In your Shopify admin, go to **Online Store → Themes**.
3. Click **Add theme → Upload zip file**, choose the Loft `.zip`, and upload.
4. Once it appears in your theme library, click **Customize** to set it up, or use **Actions → Preview** to review it first.
5. When you're ready to go live, click **Actions → Publish**.

> Requires an Online Store 2.0–capable Shopify plan (all current plans qualify).

---

## Demo content & images

The theme is designed around a specific art direction. **The demo images are placeholders** and are not licensed for resale — replace them with your own brand photography before launch.

- A complete image **art-direction brief** ships with the theme as `prompts.txt`. It describes Loft's monochrome-greige visual language, exact image sizes/aspect ratios, every section's image slot ("the map"), and ready-to-use generation prompts for each image (room hero, shop-by-room cards, finish scenes, lookbook, product photography style guide, collection banners, and more). Use it to generate or art-direct on-brand imagery that matches the theme's focal-point cropping.
- **Your products and collections are your own** — Loft does not create or include them. Add your catalogue in Shopify admin, then assign images and link the home-page sections (shop-by-room cards, room-scene hotspots, featured products) to your collections and products.
- To get the dimension strip and finish swatches populating automatically, add the relevant product **metafields** (the `custom` namespace, e.g. width/depth/height in cm) — or fill the values directly in each section's settings.

---

## Customization

Everything is edited in the **Theme editor** (Online Store → Themes → Customize) — no code required.

**Theme settings (global)**

- **Colors** — edit the color-scheme group (background, surface, border, text, heading, muted, accent, on-accent) and apply schemes per section.
- **Typography** — pick heading, subheading and body fonts via `font_picker` from Shopify's font library.
- **Layout** — page width and spacing controls; logo and favicon in Layout settings.

**Per-section settings**

Every section exposes its own settings and blocks. For example:

- **Room-scene hotspot** — upload the scene image, choose hero vs standard layout, set the eyebrow/heading/CTA, and add hotspot blocks positioned by x/y percentage (each linked to a product); optionally attach a 3D/AR model.
- **Dimension & spec strip** — toggle metric/imperial, override W×D×H/weight/seat-height/material, or let it read product metafields.
- **Finish-swatch gallery** — add finish blocks, each with a large image and a swatch chip (image, colour or texture), plus name and description.
- **Lookbook / Shop by room / Reviews / Editorial-split** — image, text, collection and link controls per block.

Add, remove and reorder sections freely; on 2.0 templates you can also drop in compatible app blocks.

---

## Compatibility

- **Online Store 2.0** — JSON templates, section groups, and app-block support.
- **No app required** for the core experience: shoppable room-scene hotspots, dimension/spec strip, finish/material swatches, predictive search, rich-media gallery, mobile sticky add-to-cart, cart drawer and gift cards are all **native** to the theme.
- **Honest note on advanced AR / room-planning:** Loft includes native 3D/AR model viewing (`model-viewer`) and static scale references (the dimension strip's to-scale silhouette). A full **augmented-reality room planner** — letting a shopper place a piece into a photo of *their own* room — is **app-only** and not part of the theme. The theme provides model-viewer support, shoppable hotspots and the to-scale graphic instead.
- Works with Shopify's standard checkout, customer accounts, gift cards and markets-ready translation (full schema i18n).
- Tested against `shopify theme check` (clean) and modern evergreen browsers.

---

## Support

Questions, setup help, or a bug to report?

**Email:** blackdynamic.corporate@gmail.com

Please include your store URL and a short description (screenshots help) so we can assist quickly.

---

## Changelog

### v1.0.0
- Initial release.
- Interior-design-studio archetype: full-bleed room scenes, asymmetric magazine layout, greige-monochrome palette with editable color schemes.
- Niche-killer sections: shoppable room-scene hotspot hero, dimension & spec strip (metric/imperial + to-scale graphic, metafield-driven), finish & material swatch gallery, lookbook, shop-by-room.
- Online Store 2.0 templates across product, collection, cart, search, blog, article, pages, password, 404, gift card and the full customer-account set.
- `font_picker` typography, rich-media (image/video/3D-AR) product gallery, predictive search, mobile sticky add-to-cart, cart drawer, product recommendations, gift cards.
- Accessibility- and performance-minded build; full schema internationalization.

---

*Loft theme by Black Dynamic. Documentation: https://github.com/burakcihangir/loft-theme-docs*
