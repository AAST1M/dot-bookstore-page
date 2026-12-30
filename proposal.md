# Dot Bookstore: Website Overhaul Proposal

Author: Marwan El-Sawy · Group 1 · 30 Dec 2026

## 1. Today's site

The current published prototype at `https://dot-bookstore-page.pages.dev/` (deployed from `main` in `AAST1M/dot-bookstore-page`, with GitHub Pages also configured on `main / (root)`) includes a mobile-responsive hero banner (`Holiday sale: 20% off all novels` and `Free delivery on orders over EGP 500`), a Book of the week card (`The Map of Quiet Streets`, `EGP 250`, and an `Order now` button), and a Cairo footer.

The Mobile Lighthouse audit (`Lighthouse 13.9.1`, Moto G Power emulation) and manual code review surface four concrete issues to resolve before launch:

- Missing `<meta name="description">` in `index.html` `<head>` lowers SEO to `82`, so search engines invent preview snippets.
- Missing `robots.txt` at the site root fails the `robots-txt` SEO check with `29` parse errors because the static host falls back to serving HTML for `/robots.txt`.
- Render-blocking `<link rel="stylesheet" href="style.css">` delays paint (`50 ms` blocking savings on Mobile), and `<head>` still lacks an explicit `favicon.svg` icon link.
- Manual review shows `<a class="button" href="#order">` points to a target section that does not exist yet, and the page still has no searchable catalogue or "Notify me" form.

## 2. Lighthouse audit

| Category | Score | Top finding | Fix |
| :--- | :---: | :--- | :--- |
| Performance | 100 | Render-blocking stylesheet (`style.css` in `index.html`, `50 ms` estimated savings; LCP `1.0 s`, CLS `0`) | Inline critical above-the-fold styles or defer non-critical CSS and keep future hero images in WebP under `120 KB` |
| Accessibility | 100 | Automated checks pass, though `<a class="button" href="#order">` in `index.html` has no `#order` target yet | Keep `4.5:1` contrast (`#1f2937` and `#6b7280`), add descriptive `alt` text to future book covers, and wire `#order` to a real section |
| Best Practices | 100 | HTTPS and console checks pass on the live host, though `index.html` `<head>` defines no favicon icon yet | Add `favicon.svg` with `<link rel="icon" href="favicon.svg" type="image/svg+xml">` and keep all assets on HTTPS |
| SEO | 82 | Missing `<meta name="description">` in `index.html` `<head>` and invalid `/robots.txt` (`29` errors) | Add `<meta name="description" content="...">` describing Dot Bookstore's Cairo catalogue and publish a plain-text `robots.txt` at root |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Keep Performance at `95+` on Mobile as images and catalogue cards arrive, with Largest Contentful Paint under `2.0 s` and each hero or book cover image under `120 KB` in WebP.
- Raise SEO from `82` to `100` on Mobile by adding a clear meta description on each page and serving a valid plain-text `robots.txt`.
- Keep Accessibility and Best Practices at `100` on Mobile and pass manual checks (`4.5:1` minimum contrast, descriptive `alt` text on each book image, keyboard-usable forms, and HTTPS on all resources).

## 4. Proposed site

- Serve the About page, store hours, and Cairo branch info as static HTML and CSS over HTTPS on a CDN. Those pages change a few times a year and load fast without backend round trips.
- Build the searchable book catalogue as a full-stack feature backed by a REST API and relational database. Shoppers filter live titles, prices, and stock counts without hand-editing HTML files.
- Connect the "Notify me" restock form and staff lead queue to the Lab #01 REST API (`POST /api/leads`, `GET /api/leads`, `PATCH /api/leads/:id`, `DELETE /api/leads/:id`) over HTTPS. Customers register email alerts for out-of-stock books, and sales staff manage those leads behind Bearer authentication.

## 5. Tools

- HTML5 and CSS3 for semantic markup (`header`, `main`, `section`, `footer`), responsive mobile layout, and high-contrast accessible typography.
- JavaScript (ES modules or React) for interactive search filtering, form validation, and async `fetch` calls to the API.
- Node.js and Express for validated JSON endpoints covering catalogue search and the Lab #01 "Notify me" lead workflow, with Bearer token protection on staff routes.
- PostgreSQL with normalized `books` and `leads` tables storing live stock flags, prices, and customer restock requests.
- Git, GitHub, and HTTPS hosting (GitHub Pages or Cloudflare Pages for static assets plus an HTTPS API host) for versioned collaboration, pull requests, and encrypted delivery.
- Chrome Lighthouse and Postman for Mobile performance audits and 20-assertion API regression checks before each release.

## 6. Plan

1. Phase 1 (Foundation and static pages): ship the mobile-first HTTPS layout, About page, compressed WebP hero image, `4.5:1` contrast palette, `favicon.svg`, `robots.txt`, and `<meta name="description">`.
2. Phase 2 (Database and searchable catalogue): deploy PostgreSQL `books` tables, read and search REST endpoints, and responsive book cards with `alt` text and stock badges.
3. Phase 3 ("Notify me" workflow and staff tools): connect the out-of-stock lead form to `POST /api/leads`, protect staff lead management with Bearer auth, and enforce green Postman and Lighthouse checks before release.

## 7. How we work

- Keep `main` deployable at all times and cut one short-lived branch per change (`feature/...`, `fix/...`, `docs/...`).
- Open each pull request with `.github/pull_request_template.md` so contributors state what changed and confirm browser and conflict checks.
- Require at least one line-level code review comment and push requested fixes to the same branch before approval.
- Resolve merge conflicts on the feature branch (`git fetch origin && git merge origin/main`), test in the browser, and let the author or tech lead merge into `main` after review approval.

## 8. Risks

- Risk 1, stale stock data or duplicate lead alerts: hand-edited lists fall out of date and repeat form clicks insert duplicate rows. Store inventory and leads in PostgreSQL as a single source of truth, validate emails on the server, enforce a unique `(book_id, email)` constraint, and run the Postman test suite on each API change.
- Risk 2, mobile speed, accessibility, or SEO regressions as book covers and pages grow: uncompressed images, pale labels, or missing crawler files can drop scores below launch targets. Cap uploaded covers to WebP under `120 KB` with explicit `width` and `height` attributes, verify `/robots.txt` returns HTTP `200` plain text, and enforce Mobile Lighthouse PR gates before merge (Performance `>= 95`, Accessibility `100`, Best Practices `100`, and SEO `100`).

## Part A answers

### 1. Static site vs full-stack web app

A static site serves pre-built HTML and CSS files over a CDN such as GitHub Pages, so pages load fast with no server code or database to maintain. A full-stack web app adds a backend API and a database so users can query live inventory, submit forms, and persist new records. Dot Bookstore should keep the About page static because store hours, address, and brand story change a few times a year and benefit from cheap CDN caching. The searchable catalogue and the "Notify me" form from Lab #01 require a full-stack architecture because search filters read live book stock from a database while the form validates emails, stores leads over HTTPS, and protects staff access with Bearer tokens.

### 2. Three most important Lighthouse problems on the old site

The three most urgent problems on the old site are the `2.4 MB` hero image pushing Largest Contentful Paint to `7.8 s` (`Performance 38`), the plain `http://` connection (`Best Practices 75`), and the low-contrast grey text paired with missing book-cover `alt` text (`Accessibility 72`). That `2.4 MB` hero photo hurts mobile shoppers on cellular connections who leave the store before the homepage paints, so I would resize and compress it to WebP under `120 KB` with explicit `width` and `height` attributes. Serving the site over `http://` exposes customer browsing and future "Notify me" form emails to interception on public Wi-Fi, so I would host behind HTTPS and redirect all HTTP traffic to HTTPS. Pale text and missing `alt` attributes hurt readers with low vision, outdoor phone visitors, and blind screen-reader users, so I would darken body copy to at least a `4.5:1` contrast ratio and write descriptive `alt` text for each book cover.

### 3. Build order and Git/GitHub team workflow

First, the team should ship the mobile-first static foundation over HTTPS with compressed images, accessible contrast, `alt` text, `favicon.svg`, and a meta description so visitors get a fast, secure site at launch. Second, the team should build the PostgreSQL catalogue schema, search API, and book-listing UI because shoppers need live book records before out-of-stock alerts make sense. Third, the team should integrate the "Notify me" lead-capture form and authenticated staff workflow from Lab #01 once real book IDs and stock flags exist in the database. To stop teammates from overwriting each other's files, each developer cuts a dedicated feature branch from an up-to-date `main`, opens a pull request using the repository template, and pushes review fixes to that branch before a reviewer approves the merge. When two branches edit the same file, Git flags the conflict so the developer resolves it on their own machine and tests the result before merging into `main`.
