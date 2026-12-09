---
name: ux-ui-bootstrap5-architect
description: End-to-end UX/UI design, SEO, and front-end engineering standard for HTML5 and Bootstrap 5.3+ using a White, Black, and Blue brand palette.
version: 1.1.0
stack:
  - HTML5
  - Bootstrap 5.3+
  - Vanilla ES6+ JavaScript
brand_palette:
  white: "#FFFFFF"
  black: "#0A0A0D"
  blue: "#0057FF"
---

# UX/UI Design, SEO & Bootstrap 5.3+ Engineering Skill

## 1. Scope, Compliance & Normative Rules

* **Universal Scope:** This specification SHALL apply unconditionally to every layout, component, stylesheet, template, form, overlay, and client-side script.
* **Domain & Stack Agnosticism:** All patterns MUST remain backend- and domain-agnostic. Examples use generic placeholders (`[BrandName]`, `[Domain]`, `[Entity]`, `[Route]`, `[AssetPath]`, `[Locale]`, `[CSRF_FIELD_NAME]`).
* **Deterministic Language (RFC 2119):** Specifications MUST use ONLY `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `MAY`, and `FORBIDDEN`. Every other modal or advisory formulation is non-normative and **FORBIDDEN**.
* **Strict Bootstrap 5.3+ Boundary:**
  * All UI structures, spacing, typography, states, and themes MUST use native Bootstrap 5.3+ components, utility classes, CSS custom properties (`--bs-*`), and native `bootstrap.*` JavaScript APIs.
  * Custom component CSS classes, inline `style=""` attributes, inline `on*` JS event attributes, third-party CSS frameworks, hardcoded hex colors in HTML, and external runtime CDN links are **FORBIDDEN**.
  * Stylesheets or CSP-nonced `<style>` blocks MUST contain ONLY `:root` / `[data-bs-theme]` `--bs-*` and `--theme-*` variable mappings plus `:focus-visible` accessibility rules.
* **Zero Fallbacks & Zero Silent Errors:** Client-side scripts MUST NOT mask missing required DOM elements with `|| ''` fallbacks or swallow exceptions in empty `catch` blocks. DOM writes MUST use `textContent` or `replaceChildren()`. Operations MUST complete deterministically or throw explicit `Error` states.

---

## 2. Brand & Semantic Color System (White / Black / Blue)

### 2.1 Color Discipline

* **Single Brand Hue:** Blue (`#0057FF` light / `#3B82F6` dark) MUST serve as the sole primary hue for interactive focus, links, active metrics, and primary Calls-to-Action (CTAs).
* **Monochrome Surfaces:** White (`#FFFFFF`, `#F8F9FA`, `#F1F3F5`) and Black (`#0A0A0D`, `#121217`, `#1A1A22`) MUST form all canvas, card, and ink layers.
* **Semantic Colors Only for State:** `success`, `danger`, and `warning` tokens are **FORBIDDEN** for decorative styling and MUST signify system state exclusively (`success` = valid/completed, `danger` = error/destructive, `warning` = caution/non-blocking alert).

### 2.2 Mandatory CSS Variable Mapping

Place inside the self-hosted theme stylesheet or CSP-nonced layout `<style>` block:

```css
:root,
[data-bs-theme="light"] {
  --bs-primary: #0057ff;
  --bs-primary-rgb: 0, 87, 255;
  --bs-primary-bg-subtle: #ebf1ff;
  --bs-primary-border-subtle: #b8d0ff;
  --bs-primary-text-emphasis: #003399;

  --bs-body-bg: #ffffff;
  --bs-body-bg-rgb: 255, 255, 255;
  --bs-body-color: #0a0a0d;
  --bs-body-color-rgb: 10, 10, 13;

  --bs-secondary-bg: #f8f9fa;
  --bs-tertiary-bg: #f1f3f5;
  --bs-secondary-color: rgba(10, 10, 13, 0.62);
  --bs-border-color: rgba(10, 10, 13, 0.1);

  --bs-link-color: #0057ff;
  --bs-link-hover-color: #0041c2;
  --bs-focus-ring-color: rgba(0, 87, 255, 0.28);

  --bs-box-shadow-sm: 0 2px 8px rgba(10, 10, 13, 0.04);
  --bs-box-shadow: 0 8px 24px rgba(10, 10, 13, 0.07);
  --bs-box-shadow-lg: 0 16px 40px rgba(10, 10, 13, 0.12);
}

[data-bs-theme="dark"] {
  --bs-primary: #3b82f6;
  --bs-primary-rgb: 59, 130, 246;
  --bs-primary-bg-subtle: rgba(59, 130, 246, 0.14);
  --bs-primary-border-subtle: rgba(59, 130, 246, 0.3);
  --bs-primary-text-emphasis: #93c5fd;

  --bs-body-bg: #0a0a0d;
  --bs-body-bg-rgb: 10, 10, 13;
  --bs-body-color: #f8f9fa;
  --bs-body-color-rgb: 248, 249, 250;

  --bs-secondary-bg: #121217;
  --bs-tertiary-bg: #1a1a22;
  --bs-secondary-color: rgba(248, 249, 250, 0.62);
  --bs-border-color: rgba(248, 249, 250, 0.1);

  --bs-link-color: #60a5fa;
  --bs-link-hover-color: #93c5fd;
  --bs-focus-ring-color: rgba(59, 130, 246, 0.35);

  --bs-box-shadow-sm: none;
  --bs-box-shadow: 0 0 0 1px rgba(248, 249, 250, 0.08);
  --bs-box-shadow-lg: 0 16px 40px rgba(0, 0, 0, 0.55);
}

:root,
[data-bs-theme="light"],
[data-bs-theme="dark"] {
  --theme-bg-canvas: var(--bs-body-bg);
  --theme-card-bg: var(--bs-card-bg);
  --theme-text-primary: var(--bs-body-color);
  --theme-border-color: var(--bs-border-color);
  --theme-accent: var(--bs-primary);
}

:focus-visible {
  outline: 2px solid var(--theme-accent) !important;
  outline-offset: 3px !important;
}
```

### 2.3 Dual-Theme, Surface & Shadow Rules

* **Opacity Hierarchy:** Primary labels MUST use `text-body`; supporting labels and timestamps MUST use `text-body-secondary` (~62% contrast), including when font sizes are identical.
* **Dark Mode (`data-bs-theme="dark"`):**
  * High-contrast white borders on cards are **FORBIDDEN**. Cards MUST use `border` (`--bs-border-color`) and create depth via lighter surface stepping (`bg-body-tertiary` cards over `bg-body` or `bg-body-secondary` document canvases).
  * Status chips/badges MUST use desaturated subtle utilities: `.badge.bg-{variant}-subtle.text-{variant}-emphasis.border.border-{variant}-subtle`.
  * Heavy drop shadows in dark mode are **FORBIDDEN**.
* **Light Mode Shadows (`data-bs-theme="light"`):**
  * Drop shadows MUST NOT be the first noticed visual element. Resting cards MUST use `shadow-sm border`; `shadow-lg` is reserved exclusively for floating overlays (`dropdown-menu`, `popover`, `modal`, `toast`).

---

## 3. Typography, Hierarchy Scale, Brand Copy & Word Budgets

### 3.1 Font & Heading Discipline

* **Single Font Stack:** All UI MUST use Bootstrap's single sans-serif stack (`--bs-font-sans-serif`). Mixing multiple font families is **FORBIDDEN**.
* **Six-Size Maximum:** Any single view MUST NOT exceed 6 distinct font sizes.
* **Landmark Heading Integrity:**
  * Every page MUST declare exactly one `<h1>` inside `<main>` and sequential `<h2>` -> `<h3>` subsections; skipping heading levels is **FORBIDDEN**.
  * Header, navigation, and offcanvas chrome MUST NOT emit heading tags (`<h1>`–`<h6>`) prior to `<main>`; offcanvas titles MUST use `<span>` or `<p>` with `.h5.offcanvas-title`.
* **Scale by Information Density:**
  * **Marketing / Landing Pages:** Hero heading via `.display-4`–`.display-5.fw-bold.lh-1`; section titles `h2`–`h3`; body `fs-6`; metadata `small`.
  * **Dashboards / Dense Workspaces:** `h1` MUST NOT exceed `fs-4` (`1.5rem` / `24px`); `h2` `fs-5`; `h3` `fs-6`; metadata `small`.

### 3.2 Brand Framing, Natural Leads & Optimal Word Budgets

* **Page `<title>` Budget:**
  * Inner pages MUST format `<title>` as `[PageTitle] | [BrandName]` (primary topic first, brand at end); homepages MUST format `<title>` as `[BrandName]: [PrimaryPositioning]`.
  * `<title>` MUST target **50–60 characters** (~6–10 words) and MUST NOT exceed 65 characters. Generic standalone labels (`"Home"`, `"Records"`, `"Dashboard"`) without brand or context are **FORBIDDEN**.
* **Meta Description Budget:**
  * `<meta name="description">` MUST target **120–155 characters** (~18–26 words) and MUST NOT exceed 160 characters.
  * Descriptions MUST use natural, active-voice prose conveying value and matching visible on-page copy; keyword lists are **FORBIDDEN**.
* **Hero Headline (`<h1>`) & Natural Lead (`.lead`) Budgets:**
  * Marketing hero `<h1>` headlines MUST target **4–10 words** (~25–65 characters) in natural, intent-aligned language; workspace `<h1>` titles MUST target **2–6 words**.
  * Hero `.lead` subtext MUST target **14–28 words** (1–2 natural sentences, ~90–170 characters) explaining *what the solution does, who it serves, and the concrete outcome* before flowing into the CTA group. Telegraphic fragments and keyword stuffing are **FORBIDDEN**.
* **Editorial & Card Copy Budgets:**
  * Indexable content pages MUST front-load the primary answer or value proposition within the first **100–150 words**; body paragraphs MUST target **40–80 words** (2–4 sentences), separated by descriptive `<h2>`/`<h3>` headings every **150–300 words**. Artificial total-page word-count floors are **FORBIDDEN**.
  * Card titles MUST target **3–8 words** (with `.text-truncate`); card summaries MUST target **8–20 words**; anchor and CTA labels MUST use **2–5 descriptive words** (vague labels such as `"Click here"` or `"Read more"` are **FORBIDDEN**).

---

## 4. SEO, Structured Data & Core Web Vitals Standards

### 4.1 Crawling, Canonicals & Index Hygiene

* **No `<meta name="keywords">`:** Emitting `<meta name="keywords">` is **FORBIDDEN** (ignored by Google, provides zero ranking value across modern search engines, and exposes target keyword taxonomies).
* **Robots Directives:**
  * Authenticated or private workspace views MUST emit `<meta name="robots" content="noindex, nofollow">` (and non-HTML file downloads or API endpoints MUST emit `X-Robots-Tag: noindex, nofollow`).
  * Public non-indexable utility views (search results, login/registration screens, filtered combinations) MUST emit `<meta name="robots" content="noindex, follow">` and MUST NOT be disallowed in `/robots.txt` when meta `noindex` is relied upon for de-indexing.
  * Public indexable pages MUST emit `index, follow` (or omit the robots meta tag).
* **Canonical URLs:**
  * Every public indexable page MUST emit a self-referencing absolute `HTTPS` `<link rel="canonical">` and matching `og:url`.
  * Paginated collection pages (`?page=N`) MUST self-canonicalize to `?page=N`; canonicalizing page `N` back to page `1` is **FORBIDDEN**.
  * Private or `noindex` pages MUST omit `<link rel="canonical">` unless consolidating an intentional duplicate target.
* **URL Structure & Sitemaps:**
  * Public indexable routes MUST use descriptive lowercase `kebab-case` slugs (`/[domain]/[slug]`); opaque numeric IDs as standalone public SEO slugs are **FORBIDDEN**.
  * Public applications MUST serve `/robots.txt` (referencing `/sitemap.xml`) and an XML sitemap listing canonical indexable URLs exclusively.

### 4.2 Social Metadata & JSON-LD

* **Open Graph & X (Twitter):** Every HTML page MUST declare `og:type`, `og:site_name` (`[BrandName]`), `og:locale`, `og:title`, `og:description`, `og:image`, `og:image:alt`, `twitter:card` (`summary_large_image`), `twitter:title`, `twitter:description`, `twitter:image`, and `twitter:image:alt`, plus `og:url` when a canonical URL is present.
* **JSON-LD (`schemaJson`):**
  * Layouts MUST include a conditional `<script type="application/ld+json">` slot serialized with XSS-safe escaping (`<` / `>` / `&` hex-escaped, preventing `</script>` breakout).
  * Every field inside JSON-LD MUST accurately reflect visible on-page content; public sites MUST emit baseline `Organization` / `WebSite` markup on primary entry pages and `BreadcrumbList` or domain Schema.org objects where applicable.

### 4.3 URL Safety & Core Web Vitals

* **Safe URL Validation:** All dynamic `href` and `src` targets MUST be validated to permit only `http:`, `https:`, or single-slash relative `/` paths (rejecting `//`, backslashes, whitespace/control characters, `javascript:`, `data:`, and `vbscript:`) prior to HTML attribute escaping.
* **Media & Layout Stability (LCP / CLS):**
  * Every `<img>` MUST specify explicit `width`, `height`, and descriptive `alt` text (`alt=""` for decorative images only).
  * Above-the-fold hero `<img>` elements MUST declare `fetchpriority="high"`; below-the-fold `<img>` elements MUST declare `loading="lazy"`.

---

## 5. 4pt Grid, Spacing & Proximity Rules

All layout spacing MUST use Bootstrap's 4pt-compatible scale (`-1` = `4px`, `-2` = `8px`, `-3` = `16px`, `-4` = `24px`, `-5` = `48px`).

### 5.1 Proximity Grouping

1. **Tightly Coupled (`gap-2` / `mb-2` — `8px`):** Heading to subtext; icon to label; entity title to timestamp.
2. **Eyebrow Separation (`mb-3` — `16px`):** Status badge above a heading.
3. **Action Separation (`mt-4` — `24px`):** Copy block to CTA button group (`.hstack.gap-2.mt-4`).
4. **Section Whitespace:** Major vertical sections MUST preserve generous breathing room (`py-5`).

### 5.2 Grid Allocation

* **Structured Repeating Content:** Galleries, catalogs, dashboards, and multi-feature bento grids MUST use Bootstrap 12-column grids (`.row.g-4` with `.col-12.col-md-6.col-xl-4`).
* **Custom Hero Layouts:** Hero regions MUST prioritize whitespace and visual balance over rigid 12-column alignment of decorative assets.

---

## 6. UX Architecture & Component Patterns

### 6.1 Mental Models, Navigation & Crawlable Pagination

1. **Intent-First Structure:** Views MUST prioritize the user's primary task first (e.g., search/action bar) and secondary browsing intent second (e.g., filter pills + listing grid). Functionality MUST expand only as user intent expands.
2. **Reading Flow & Header Navigation:**
   * Content MUST flow top-to-bottom and left-to-right.
   * Top navigation MUST use `header.navbar.navbar-expand-lg.sticky-top.bg-body.border-bottom` containing desktop `<ul class="navbar-nav me-auto gap-lg-2 d-none d-lg-flex">` with `<= 5` primary links and one primary `.btn.btn-primary` CTA on the right.
   * Overflow links MUST move into `offcanvas.offcanvas-end`. Primary nav fragments rendered in both desktop and offcanvas slots MUST be ID-free.
3. **Crawlable Pagination Over Infinite Scroll:**
   * Multi-page collections MUST render crawlable `<a href="...">` links via Bootstrap `.pagination.pagination-sm.justify-content-center.flex-wrap.mb-0`.
   * Progressive `"Load more"` controls MAY enhance an `<a href="[NextPageRoute]" class="btn btn-outline-secondary">` element; JS-only `<button>` pagination on public indexable collections is **FORBIDDEN**.

### 6.2 Affordances, Signifiers & Buttons

* **Segmented Controls:** MUST use `.nav.nav-pills.bg-body-tertiary.p-1.rounded-pill.d-inline-flex`. Active tabs MUST carry `.active.rounded-pill`; disabled tabs MUST carry `.disabled.opacity-50`.
* **Button Padding & Pairing:** Buttons MUST maintain a **2:1 horizontal-to-vertical padding ratio** via native `.btn` (`.px-3.py-2`, `.btn-sm.px-3.py-1`, or `.btn-lg`). Primary + secondary CTA pairs MUST use `.hstack.gap-2` combining `.btn.btn-primary` with `.btn.btn-outline-secondary` (or `.btn.btn-link.text-decoration-none.text-body` for ghost actions).
* **Icon Sizing:** Inline SVG icons MUST match the adjacent text `line-height` (`width="20" height="20"` or `24x24` with `aria-hidden="true"`).
* **Icon-Only Controls:** Every icon-only button MUST define `aria-label`, `data-bs-toggle="tooltip"`, and `data-bs-title`.

### 6.3 Entity Cards (Spreadsheet Layout Prohibited)

Rendering entity summary cards as two-column `Label: Value` key-value tables is **FORBIDDEN**. Entity cards MUST follow this hierarchy:

1. **Header (`.hstack.gap-3.align-items-center`):** Square icon/thumbnail box (`.rounded-3.bg-body-secondary.p-2`) + `.vstack` (Bold truncated title `.fw-semibold.text-truncate` + muted subtitle `.small.text-body-secondary`) + Right-aligned metric (`.ms-auto.fw-bold.text-primary`).
2. **Body:** Structural grouping via `.border-start.ps-3.vstack.gap-2` for related metadata (e.g., origin/destination).
3. **Footer (`.hstack.gap-2.justify-content-end`):** Primary + secondary actions.

### 6.4 Image Overlays & Edge-Case Resilience

* **Directional Contrast Scrim:** Placing unbacked text directly over photography or flat dark full-card overlays is **FORBIDDEN**. Text inside `.card-img-overlay` MUST sit inside `.mt-auto.p-3.p-md-4.bg-dark.bg-opacity-75.text-white.rounded-bottom` (parent `.card-img-overlay.d-flex.flex-column.p-0`).
* **Overlay Action Icons:** Floating action icons over bright images MUST sit inside `.bg-dark.bg-opacity-75.text-white.rounded-circle.p-2`.
* **Truncation:** Variable-length dynamic titles and subtitles MUST apply `.text-truncate` to prevent layout breaks.

---

## 7. Mandatory Interaction States & Multi-Step UX Flows

### 7.1 Five Button States

Every interactive button MUST support:

1. **Default:** `.btn-primary`, `.btn-outline-secondary`, or `.btn-outline-danger` / `.btn-danger`.
2. **Hover:** Native `--bs-btn-hover-*`.
3. **Active / Pressed:** Native `--bs-btn-active-*`.
4. **Disabled:** `disabled` attribute (`aria-disabled="true"` on anchors).
5. **Loading:** Triggered on `form[data-loading-form="true"]` `submit` (after native HTML5 constraint validation passes) using `event.submitter`, applying `disabled`, `aria-busy="true"`, and DOM-injected `<span class="spinner-border spinner-border-sm me-2" role="status" aria-hidden="true"></span>` paired with `data-loading-label`.

### 7.2 Five Form Input States

Forms MUST use `.form-floating` (or `.form-label` + `.form-control` / `.form-select`) and support:

1. **Default:** `.form-control`
2. **Focus:** `.form-control.focus-ring`
3. **Error:** `.form-control.is-invalid` + `<div class="invalid-feedback">` (with `aria-invalid="true"` and `aria-describedby`)
4. **Warning (Non-blocking):** `.form-control.border-warning` + `<div class="form-text text-warning-emphasis">`
5. **Valid:** `.form-control.is-valid` + `<div class="valid-feedback">`

Form submission groups MUST use `.hstack.gap-2.justify-content-end` (`btn-outline-secondary` Cancel + `btn-primary` Submit).

### 7.3 Multi-Step Flows & Conditional Branching

1. **Progress Bar:** Multi-step journeys MUST display `.progress` with `role="progressbar"` and updated `aria-valuenow`.
2. **Escape Hatch:** Registration/onboarding steps MUST include a secondary escape link (`Already have an account?` -> `[LoginRoute]`).
3. **Branching Logic:** Qualifying fields (e.g., `team_size`) MUST deterministically branch subsequent views (`team_size > 1` -> Invite Team step -> Workspace; `team_size === 1` -> Workspace directly).

---

## 8. Plug-and-Play HTML5 & Bootstrap 5.3+ Reference Templates

### 8.1 HTML5 Document Shell (Dual-Theme, SEO, JSON-LD & CSRF-Ready)

```html
<!DOCTYPE html>
<html lang="[Locale]" data-bs-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="csrf-token" content="[CSRF_TOKEN]">
  <meta name="csrf-header" content="[CSRF_HEADER]">
  <meta name="csrf-field" content="[CSRF_FIELD_NAME]">
  <title>[PageTitle] | [BrandName]</title>
  <meta name="description" content="[MetaDescription]">
  <meta name="robots" content="[RobotsTag]">
  <!-- Emit canonical + og:url on public indexable pages (including self-canonical ?page=N) -->
  <link rel="canonical" href="[CanonicalUrl]">
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="[BrandName]">
  <meta property="og:locale" content="[OgLocale]">
  <meta property="og:title" content="[PageTitle] | [BrandName]">
  <meta property="og:description" content="[MetaDescription]">
  <meta property="og:url" content="[CanonicalUrl]">
  <meta property="og:image" content="[MetaImage]">
  <meta property="og:image:alt" content="[MetaImageAlt]">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="[PageTitle] | [BrandName]">
  <meta name="twitter:description" content="[MetaDescription]">
  <meta name="twitter:image" content="[MetaImage]">
  <meta name="twitter:image:alt" content="[MetaImageAlt]">
  <script nonce="[CSP_SCRIPT_NONCE]">
    const savedTheme = window.localStorage.getItem('ui-theme');
    if (savedTheme !== null && savedTheme !== 'light' && savedTheme !== 'dark') {
      throw new Error('Stored UI theme is invalid.');
    }
    if (savedTheme !== null) {
      document.documentElement.dataset.bsTheme = savedTheme;
    }
  </script>
  <link rel="stylesheet" href="[AssetPath]/vendor/bootstrap/css/bootstrap.min.css">
  <!-- Optional structured data slot: serialize with <, >, & hex-escaped -->
  <script type="application/ld+json">[SchemaJson]</script>
  <style nonce="[CSP_STYLE_NONCE]">
    /* Insert Section 2.2 Mandatory CSS Variable Mapping here */
  </style>
</head>
<body class="bg-body text-body min-vh-100 d-flex flex-column">

  <header class="navbar navbar-expand-lg sticky-top bg-body border-bottom">
    <nav class="container" aria-label="Primary navigation">
      <a class="navbar-brand fw-bold" href="[HomeRoute]">[BrandName]</a>
      <ul class="navbar-nav me-auto gap-lg-2 d-none d-lg-flex">
        <li class="nav-item"><a class="nav-link" href="[RouteA]">[NavItemA]</a></li>
        <li class="nav-item"><a class="nav-link" href="[RouteB]">[NavItemB]</a></li>
      </ul>
      <div class="d-flex align-items-center gap-2 ms-auto order-lg-3">
        <button id="themeToggle" type="button" class="btn btn-outline-secondary btn-sm"
                aria-pressed="false" aria-label="Toggle color theme">Theme: Light</button>
        <a href="[PrimaryActionRoute]" class="btn btn-primary px-3 py-2">[PrimaryAction]</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="offcanvas"
                data-bs-target="#primaryOffcanvas" aria-controls="primaryOffcanvas"
                aria-label="Open menu">
          <span class="navbar-toggler-icon me-2" aria-hidden="true"></span>
          <span>Menu</span>
        </button>
      </div>
      <div class="offcanvas offcanvas-end" tabindex="-1" id="primaryOffcanvas"
           aria-labelledby="primaryOffcanvasLabel">
        <div class="offcanvas-header border-bottom">
          <span class="h5 offcanvas-title mb-0" id="primaryOffcanvasLabel">[BrandName]</span>
          <button type="button" class="btn-close" data-bs-dismiss="offcanvas"
                  data-bs-toggle="tooltip" data-bs-title="Close menu" aria-label="Close"></button>
        </div>
        <div class="offcanvas-body">
          <ul class="navbar-nav me-auto gap-lg-2">
            <li class="nav-item"><a class="nav-link" href="[RouteA]">[NavItemA]</a></li>
            <li class="nav-item"><a class="nav-link" href="[RouteB]">[NavItemB]</a></li>
            <li class="nav-item"><a class="nav-link" href="[OverflowRoute]">[OverflowItem]</a></li>
          </ul>
        </div>
      </div>
    </nav>
  </header>

  <main class="flex-grow-1">
    <!-- Flash Alert Slot -->
    <div class="container pt-4">
      <div class="alert alert-success alert-dismissible fade show d-none" role="alert" id="statusAlert">
        <span id="statusAlertMessage"></span>
        <button type="button" class="btn-close" data-bs-dismiss="alert"
                data-bs-toggle="tooltip" data-bs-title="Dismiss message" aria-label="Close"></button>
      </div>
    </div>
    <!-- Page Content (<section> / <article> with single <h1>) -->
  </main>

  <footer class="bg-body-secondary border-top py-4 mt-auto">
    <div class="container d-flex flex-column flex-sm-row justify-content-between align-items-center gap-2 small text-body-secondary">
      <span>&copy; [Year] [BrandName]</span>
      <span>[FooterLinks]</span>
    </div>
  </footer>

  <!-- Global Feedback Toast Container -->
  <div class="toast-container position-fixed bottom-0 end-0 p-3" aria-live="polite" aria-atomic="true">
    <div id="feedbackToast" class="toast shadow-lg border" role="status">
      <div class="toast-header">
        <strong class="me-auto text-body">[BrandName]</strong>
        <button type="button" class="btn-close" data-bs-dismiss="toast"
                data-bs-toggle="tooltip" data-bs-title="Close notification" aria-label="Close"></button>
      </div>
      <div id="feedbackToastBody" class="toast-body"></div>
    </div>
  </div>

  <script src="[AssetPath]/vendor/bootstrap/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### 8.2 4-Zone Hero Pattern

```html
<section class="py-5 border-bottom" aria-labelledby="heroHeading">
  <div class="container py-lg-4">
    <div class="row align-items-center g-5">
      <div class="col-12 col-lg-6">
        <span class="badge bg-primary-subtle text-primary-emphasis border border-primary-subtle rounded-pill mb-3">[EyebrowTag]</span>
        <h1 class="display-5 fw-bold lh-1 mb-2" id="heroHeading">[FourToTenWordsNaturalHeadline]</h1>
        <p class="lead fs-6 text-body-secondary mb-0">[FourteenToTwentyEightWordsNaturalValueSummary]</p>
        <div class="hstack gap-2 mt-4">
          <a href="[PrimaryRoute]" class="btn btn-primary px-4 py-2">[PrimaryAction]</a>
          <a href="[SecondaryRoute]" class="btn btn-outline-secondary px-4 py-2">[SecondaryAction]</a>
        </div>
        <div class="row g-3 mt-5 pt-4 border-top">
          <div class="col-4">
            <div class="small fw-semibold text-body">[MetricA]</div>
            <div class="small text-body-secondary">[MetricLabelA]</div>
          </div>
          <div class="col-4 border-start">
            <div class="small fw-semibold text-body">[MetricB]</div>
            <div class="small text-body-secondary">[MetricLabelB]</div>
          </div>
          <div class="col-4 border-start">
            <div class="small fw-semibold text-body">[MetricC]</div>
            <div class="small text-body-secondary">[MetricLabelC]</div>
          </div>
        </div>
      </div>
      <div class="col-12 col-lg-6">
        <div class="card overflow-hidden border shadow-sm">
          <img src="[HeroImagePath]"
               class="card-img object-fit-cover"
               width="1200"
               height="800"
               fetchpriority="high"
               alt="[HeroImageAlt]">
          <div class="card-img-overlay d-flex flex-column p-0">
            <div class="mt-auto p-3 p-md-4 bg-dark bg-opacity-75 text-white rounded-bottom">
              <div class="fw-semibold text-truncate">[OverlayTitle]</div>
              <div class="small opacity-75 text-truncate">[OverlaySubtitle]</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
```

### 8.3 Entity Card, Form & Crawlable Pagination Patterns

```html
<!-- Entity Card -->
<article class="card bg-body-tertiary border shadow-sm h-100">
  <div class="card-body vstack gap-3">
    <div class="hstack gap-3 align-items-center">
      <div class="rounded-3 bg-primary-subtle text-primary-emphasis p-2 fw-bold">[Icon]</div>
      <div class="vstack gap-1 overflow-hidden">
        <h2 class="h6 fw-semibold mb-0 text-truncate">[EntityTitle]</h2>
        <span class="small text-body-secondary text-truncate">[EntityTimestamp]</span>
      </div>
      <span class="ms-auto fw-bold text-primary">[MetricValue]</span>
    </div>
    <div class="border-start ps-3 vstack gap-2 small">
      <div class="text-body">[OriginLabel]</div>
      <div class="text-body-secondary">[DestinationLabel]</div>
    </div>
    <div class="hstack gap-2 justify-content-end mt-auto pt-2">
      <button type="button" class="btn btn-outline-secondary btn-sm px-3 py-1" data-copy-text="[CopyableValue]">Copy [Entity]</button>
      <a href="[EntityDetailRoute]" class="btn btn-primary btn-sm px-3 py-1">[PrimaryAction]</a>
    </div>
  </div>
</article>

<!-- Validated Form Pattern -->
<form action="[SubmitRoute]" method="post" class="vstack gap-3" data-loading-form="true">
  <input type="hidden" name="[CSRF_FIELD_NAME]" value="[CSRF_TOKEN]">
  <div class="form-floating">
    <input type="text"
           name="[FieldName]"
           id="[FieldId]"
           class="form-control focus-ring is-invalid"
           placeholder="[Placeholder]"
           aria-describedby="[FieldId]Help [FieldId]Error"
           aria-invalid="true"
           required>
    <label for="[FieldId]">[FieldLabel]</label>
    <div class="form-text" id="[FieldId]Help">[FieldHelperText]</div>
    <div class="invalid-feedback" id="[FieldId]Error">[ValidationErrorMessage]</div>
  </div>
  <div class="hstack gap-2 justify-content-end mt-2">
    <a href="[CancelRoute]" class="btn btn-outline-secondary px-3 py-2">Cancel</a>
    <button type="submit" class="btn btn-primary px-3 py-2" data-loading-label="Saving [Entity]...">[SubmitAction]</button>
  </div>
</form>

<!-- Crawlable Pagination Pattern -->
<nav aria-label="Page navigation">
  <ul class="pagination pagination-sm justify-content-center flex-wrap mb-0">
    <li class="page-item disabled"><span class="page-link" aria-hidden="true">&laquo;</span></li>
    <li class="page-item active" aria-current="page"><a class="page-link" href="[Page1Route]">1</a></li>
    <li class="page-item"><a class="page-link" href="[Page2Route]">2</a></li>
    <li class="page-item"><a class="page-link" href="[NextRoute]" aria-label="Next">&raquo;</a></li>
  </ul>
</nav>
```

---

## 9. Bootstrap 5.3+ JS Controller (XSS-Safe, CSRF-Aware, Zero Fallbacks)

```javascript
'use strict';

window.getCSRFToken = () => {
  const meta = document.querySelector('meta[name="csrf-token"]');
  if (!(meta instanceof HTMLMetaElement)) {
    throw new Error('Missing meta[name="csrf-token"] element.');
  }
  const token = meta.getAttribute('content');
  if (typeof token !== 'string' || token.length === 0) {
    throw new Error('CSRF meta token content is empty or invalid.');
  }
  return token;
};

window.updateCSRFToken = (token) => {
  if (typeof token !== 'string' || token.length === 0) {
    throw new Error('Cannot update CSRF token with an empty or non-string value.');
  }
  const meta = document.querySelector('meta[name="csrf-token"]');
  const fieldMeta = document.querySelector('meta[name="csrf-field"]');
  if (!(meta instanceof HTMLMetaElement) || !(fieldMeta instanceof HTMLMetaElement)) {
    throw new Error('Required CSRF meta elements are missing.');
  }
  const fieldName = fieldMeta.getAttribute('content');
  if (typeof fieldName !== 'string' || fieldName.length === 0) {
    throw new Error('CSRF field name meta content is empty or invalid.');
  }
  meta.setAttribute('content', token);
  document.querySelectorAll(`input[name="${CSS.escape(fieldName)}"]`).forEach((input) => {
    if (input instanceof HTMLInputElement) {
      input.value = token;
    }
  });
};

window.showFeedbackToast = (message) => {
  if (typeof message !== 'string' || message.length === 0) {
    throw new Error('Feedback toast message must be a non-empty string.');
  }
  const toastEl = document.getElementById('feedbackToast');
  const toastBody = document.getElementById('feedbackToastBody');
  if (!(toastEl instanceof HTMLElement) || !(toastBody instanceof HTMLElement)) {
    throw new Error('Feedback toast elements are missing.');
  }
  toastBody.textContent = message;
  bootstrap.Toast.getOrCreateInstance(toastEl).show();
};

document.addEventListener('DOMContentLoaded', () => {
  document.querySelectorAll('[data-bs-toggle="tooltip"]').forEach((el) => {
    new bootstrap.Tooltip(el);
  });

  const themeBtn = document.getElementById('themeToggle');
  if (!(themeBtn instanceof HTMLButtonElement)) {
    throw new Error('Missing theme toggle button.');
  }
  const currentTheme = document.documentElement.dataset.bsTheme;
  if (currentTheme !== 'light' && currentTheme !== 'dark') {
    throw new Error('Document theme is invalid.');
  }
  themeBtn.setAttribute('aria-pressed', String(currentTheme === 'dark'));
  themeBtn.textContent = currentTheme === 'dark' ? 'Theme: Dark' : 'Theme: Light';

  themeBtn.addEventListener('click', () => {
    const nextTheme = document.documentElement.dataset.bsTheme === 'dark' ? 'light' : 'dark';
    document.documentElement.dataset.bsTheme = nextTheme;
    window.localStorage.setItem('ui-theme', nextTheme);
    themeBtn.setAttribute('aria-pressed', String(nextTheme === 'dark'));
    themeBtn.textContent = nextTheme === 'dark' ? 'Theme: Dark' : 'Theme: Light';
  });

  document.querySelectorAll('form[data-loading-form="true"]').forEach((form) => {
    if (!(form instanceof HTMLFormElement)) {
      throw new Error('Loading-state target is not a form.');
    }
    form.addEventListener('submit', (event) => {
      if (!(event.submitter instanceof HTMLButtonElement)) {
        throw new Error('Form submission has no button submitter.');
      }
      const button = event.submitter;
      const loadingLabel = button.getAttribute('data-loading-label');
      if (loadingLabel === null || loadingLabel === '') {
        throw new Error('Submit button is missing its loading label.');
      }
      const spinner = document.createElement('span');
      spinner.className = 'spinner-border spinner-border-sm me-2';
      spinner.setAttribute('role', 'status');
      spinner.setAttribute('aria-hidden', 'true');
      button.replaceChildren(spinner, document.createTextNode(loadingLabel));
      button.disabled = true;
      button.setAttribute('aria-busy', 'true');
    });
  });

  document.querySelectorAll('[data-copy-text]').forEach((btn) => {
    if (!(btn instanceof HTMLButtonElement)) {
      throw new Error('Copy target is not a button.');
    }
    btn.addEventListener('click', async () => {
      const value = btn.getAttribute('data-copy-text');
      if (value === null || value === '') {
        throw new Error('Missing non-empty data-copy-text attribute.');
      }

      const originalLabel = btn.textContent;
      if (originalLabel === null || originalLabel === '') {
        throw new Error('Copy button has no initial label.');
      }

      try {
        await navigator.clipboard.writeText(value);
        btn.classList.remove('btn-outline-secondary');
        btn.classList.add('btn-success');
        btn.textContent = 'Copied';
        window.showFeedbackToast(`Copied "${value}" to clipboard.`);
      } catch (err) {
        btn.classList.remove('btn-outline-secondary');
        btn.classList.add('btn-danger');
        btn.textContent = 'Copy Failed';
        window.showFeedbackToast('Clipboard permission denied or unavailable.');
        console.error('Clipboard operation failed:', err);
      } finally {
        window.setTimeout(() => {
          btn.classList.remove('btn-success', 'btn-danger');
          btn.classList.add('btn-outline-secondary');
          btn.textContent = originalLabel;
        }, 1800);
      }
    });
  });
});
```

### Standard Async Envelope Contract

When integrating client-side `fetch()` calls, UI controllers MUST expect and handle:
`{ "status": "success" | "error" | "validation_error", "message": string, "result": mixed, "errors": object, "csrf_token": string }`, calling `window.updateCSRFToken(payload.csrf_token)` immediately upon response receipt.

---

## 10. Pre-Delivery Verification Gate

Before marking any UI task complete, verify every item:

1. **HTML5, Landmarks & Heading Order:** Semantic `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` landmarks present; exactly one `<h1>` inside `<main>`; zero heading tags inside header/offcanvas chrome; conditional template nesting depth `<= 1`.
2. **Bootstrap 5.3+ Purity:** Zero custom component CSS classes, zero inline `style=""`, zero inline `on*` JS handlers, zero external CDNs, zero hardcoded hex colors in HTML.
3. **Brand Fidelity & Dual-Theme Parity:** Strictly White (`#FFFFFF`/`#F8F9FA`/`#F1F3F5`), Black (`#0A0A0D`/`#121217`/`#1A1A22`), Blue (`#0057FF`/`#3B82F6`); `bg-body` canvas with `bg-body-tertiary` stepped cards in dark mode; desaturated subtle badges; persistent `localStorage` theme switch.
4. **SEO, Brand & Copy Quality:** `<title>` (`50–60` chars with `[BrandName]`), `<meta name="description">` (`120–155` chars), zero `<meta name="keywords">`, valid `robots` & self-canonical rules, complete `og:*`/`twitter:*` tags, XSS-safe JSON-LD matching visible text, crawlable `<a>` pagination, explicit image dimensions + `fetchpriority="high"`/`loading="lazy"`, natural `4–10` word `<h1>` and `14–28` word `.lead`.
5. **Hierarchy & Edge Cases:** `<= 6` font sizes; 4pt proximity spacing (`gap-2` coupled, `mt-4` before CTAs); `.text-truncate` on variable titles; `.bg-dark.bg-opacity-75` scrims behind overlay text/icons.
6. **States & XSS Hygiene:** All 5 button states (submit-bound loading) and 5 input states present; DOM writes exclusively via `textContent` / `replaceChildren()`; validated safe URLs; zero silent `catch` blocks.
