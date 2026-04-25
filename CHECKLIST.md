# B2B Landing Page Quality Checklist

A battle-tested, 50-point checklist for delivering enterprise-grade B2B landing pages.
Derived from real-world industrial 3D product pages, IoT dashboards, and water treatment B2B portals.

---

## ⚡ 1. Performance (Core Web Vitals)

- [ ] Hero image uses `loading="eager"` and `fetchpriority="high"`
- [ ] All below-fold images use `loading="lazy"`
- [ ] All `<img>` tags have explicit `width` and `height` attributes (prevents CLS)
- [ ] Heavy scripts (`model-viewer`, maps) moved to `</body>` end (non-render-blocking)
- [ ] Google Fonts reduced to max 3 weights (e.g., `400;600;700`)
- [ ] `<link rel="preconnect">` added for all external font/API domains
- [ ] `<link rel="dns-prefetch">` added for all third-party domains
- [ ] No `@import` inside CSS for fonts (use `<link>` in `<head>` instead)
- [ ] CSS is minified in production
- [ ] JavaScript is deferred or async where possible

## 🎨 2. UI/UX & Design System

- [ ] Color palette uses CSS Variables (`--primary`, `--bg`, `--text`) — no hardcoded hex
- [ ] Typography uses a professional Google Font (Inter, Outfit, etc.) — not system default
- [ ] All interactive elements have `:hover` and `:focus` states
- [ ] Carousel/slider uses `pointer-events` for drag (NOT legacy `scroll-snap-type`)
- [ ] Mobile breakpoint tested at 375px, 768px, 1024px
- [ ] Touch targets are minimum 44x44px (Apple HIG standard)
- [ ] No orphaned text (single words on last line) in hero headlines
- [ ] Consistent spacing using a defined scale (8px grid system)

## 🔍 3. SEO & Schema

- [ ] Single `<h1>` per page containing primary keyword
- [ ] `<title>` tag is unique, 50–60 characters, contains primary keyword
- [ ] `<meta name="description">` is 140–160 characters, compelling
- [ ] Canonical `<link rel="canonical">` present and correct
- [ ] Open Graph tags: `og:title`, `og:description`, `og:image`, `og:url`
- [ ] Twitter Card tags: `twitter:card`, `twitter:title`, `twitter:image`
- [ ] JSON-LD Schema is valid (test with `json_ld_guardian.py` or Google's Rich Results Test)
- [ ] JSON-LD block does NOT contain any JavaScript code (hallucination bug!)
- [ ] All images have descriptive `alt` attributes
- [ ] Internal links use descriptive anchor text (not "click here")

## 🛒 4. Conversion Rate Optimization (CRO)

- [ ] Primary CTA button is visible without scrolling (above the fold)
- [ ] CTA button uses high-contrast color (passes WCAG AA: 4.5:1 ratio)
- [ ] CTA text is action-oriented ("Download 3D Model", not "Submit")
- [ ] Social proof visible in hero section (client logos, ratings, testimonials)
- [ ] Product cards show price OR clear "Get Quote" CTA — no ambiguity
- [ ] AR/3D viewer has a clear call-to-action prompt ("Drag to rotate")
- [ ] Contact/Zalo/WhatsApp CTA is persistent (sticky or floating)
- [ ] Trust signals present: certificates, standards logos (ISO, FDA, EPA)

## 🔒 5. Technical & Security

- [ ] No sensitive data in HTML source (API keys, internal paths, client info)
- [ ] All external links use `rel="noopener noreferrer"`
- [ ] Form inputs have proper `autocomplete` attributes
- [ ] HTTPS enforced (no mixed content warnings)
- [ ] `robots.txt` and `sitemap.xml` present and correct
- [ ] No console errors in browser DevTools
- [ ] Page tested in Chrome, Firefox, and Safari
- [ ] Lighthouse score: Performance ≥ 90, SEO = 100, Accessibility ≥ 90

---

## 📋 How to Use

1. Fork or download this checklist.
2. Copy the markdown into your project's `CHECKLIST.md`.
3. Check off items before every client delivery.
4. For automated performance checks, use [web-performance-surgeon](https://github.com/tanphan1105/web-performance-surgeon).
5. For JSON-LD validation, use [json-ld-schema-guardian](https://github.com/tanphan1105/json-ld-schema-guardian).

---
*Built from real B2B industrial project deliveries. No theory, only production experience.*
