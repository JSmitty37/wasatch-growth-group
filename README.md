# wasatchgrowthgroup.com

Contractor-facing site for Wasatch Growth Group. Plain HTML and CSS, served by GitHub Pages from `main`.

## Pages
- `/` Home, `/how-it-works/`, `/gbp/`, `/about/`, `/book-a-call/`, `/privacy/`, plus `404.html`
- Shared styles: `styles.css`. Logos and the share image: `assets/`. Favicons at the root.

## Editing notes
- Header, footer, and the mobile "Book a call" bar are repeated on every page. Change all pages together.
- Every "Book a call" button links to `/book-a-call/` (from `/gbp/` it adds `?service=stay-on-the-map` to preselect the service). The form there posts to Web3Forms, which emails jackson@wasatchgrowthgroup.com. Web3Forms account: jackson@wasatchgrowthgroup.com (form "WGG website - Book a call").
- Update `sitemap.xml` `lastmod` when a page's content changes.

## Rules for this site
- Brand name: "Wasatch Growth Group". The founders appear by first name only (brothers Jackson and Noah) in the About page's "Who we are" section and the home page mission card. No legal entity names, last names, street addresses, or emails other than jackson@wasatchgrowthgroup.com.
- Don't make commitments about how leads are shared, resold, reserved, or found (no "one contractor only," "never resold," territory protection, or comparisons with shared-lead marketplaces). Those details belong in sales calls, not on the site.
- Never name where leads come from (no ad platforms or homeowner-facing site names).
- No dollar amounts, guarantees, made-up stats, client counts, or years in business. Testimonials only word for word and only with the client's OK (Tyler Kaelin's quote on `/gbp/`, website use OK'd by Tyler via Jackson 2026-12-10).
- `/gbp/` is the Stay on the Map page: plan names (GBP Essentials, Map + AI Growth, Full Presence; they match the Service Agreement) and features may appear, never prices.
- One form only: the Book a call form via Web3Forms (approved by Jackson Dec 10, 2026). No other form backends, analytics, tracking pixels, or cookies.
- Keep the approved lines word for word: the tagline, subtitle, services name, mission, Detect/Qualify/Deliver/Respond, "Our team organizes the opportunity. Your team executes.", and Optimize/Qualify/Execute.
- Don't change `CNAME`.
