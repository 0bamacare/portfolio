## Casper Gutteling – Frontend Portfolio (Multi-style)

This repository contains a **static, multi-style portfolio website** for **Casper Gutteling**, focused on frontend development.  
All content can be customized, and demo content is clearly replaceable.

### Structure overview

- `README.md` (this file): project overview and usage.
- `PROJECTS_SCHEMA.md`: exact JSON schema for `data/projects.json`.
- `CODE_REVIEW_AFTER_EACH_CHANGE.md`: template for manual code reviews after changes.
- `CHANGES.md`: human-readable change log / diff summary.
- `audit.txt`: performance, accessibility and security recommendations for the current version.
- `styles/style-1/`: **Modern minimal** theme (light, lots of whitespace, soft pastels).
- `styles/style-2/`: **Glassmorphism / subtle gradients** theme (light, frosted panels).
- `styles/style-3/`: **Geometric / card-forward** theme (light background, bold accent shapes).

Each `styles/style-X/` folder contains:

- `index.html`
- `css/` (main styles + variables)
- `js/` (core interactions, i18n, carousel, animations)
- `assets/` (icons, placeholders)
- `data/projects.json`
- `i18n/` (JSON per language)
- `README.md` (style-specific notes)

All variants are:

- **Static** (HTML/CSS/JS only, no build step required).
- **Mobile-first** and responsive.
- **Accessible-oriented** (WCAG AA-minded with keyboard support).
- **i18n-ready** with JSON language files and runtime language switching.

---

### How to run locally (no build tool required)

1. **Download / clone** this project into a folder on your machine.
2. Open the folder in your editor (e.g. Cursor).
3. Open one of:
   - `styles/style-1/index.html`
   - `styles/style-2/index.html`
   - `styles/style-3/index.html`
4. Use your browser’s **“Open File”** option or a simple static server, for example:

   ```bash
   # Option 1: Python 3
   python -m http.server 4173

   # Option 2: Node (if you have serve installed)
   npx serve .
   ```

5. Navigate in your browser to the served URL (e.g. `http://localhost:4173/styles/style-1/`).

No bundler or build step is required. Everything runs as static files.

---

### Switching between style variants

- Each style folder is **self-contained**.
- To test a style:
  - Open the corresponding `index.html` in your browser (via file or local server).
- To **deploy one style** (for example `style-1`) as your main site:
  - Upload the contents of `styles/style-1/` to your hosting root, or
  - Configure your static host (GitHub Pages, Netlify, Vercel, etc.) to serve that folder.

You can maintain all three variants in one repo and choose one for production.

---

### Internationalization (i18n)

Baseline language: **English**.  
Additional languages (client-side switch):

- `nl` – Dutch
- `de` – German
- `fr` – French
- `es` – Spanish

Each style folder includes:

- `i18n/en.json`
- `i18n/nl.json`
- `i18n/de.json`
- `i18n/fr.json`
- `i18n/es.json`

**Fallback language:** English (`en`).

The language switcher:

- Appears in the **navbar**, as an icon with a dropdown/list of languages.
- Updates:
  - All text nodes with `data-i18n="translation.key"` attributes.
  - The `lang` attribute on the `<html>` element.
  - Stores the chosen language in `localStorage` so it persists on reload.

To add or edit translations:

1. Open the relevant JSON in `styles/style-X/i18n/`.
2. Update the values, keeping the same keys.
3. Reload the page to see your changes.

If a key is missing in a selected language, the JS will **fall back to English**.

---

### Projects data (`data/projects.json`)

Each style has a `data/projects.json` file that powers:

- The **Projects page**.
- The **Projects carousel**.
- Project lists (progressive enhancement fallback when JS is disabled).

The **exact schema** is documented in `PROJECTS_SCHEMA.md`.  
Demo content is included and can be fully replaced.

**Important:** `projects.json` itself cannot contain comments.  
Placeholders and explanations live in:

- `PROJECTS_SCHEMA.md`
- Style-specific `README.md`

---

### Contact page & form

- Contact details use **placeholders** such as:
  - `{{FULL_NAME}}`
  - `{{CONTACT_EMAIL}}`
  - `{{CONTACT_LOCATION}}`
  - `{{GITHUB_URL}}`, `{{LINKEDIN_URL}}`, etc.
- Only replace these with **actual data** you are comfortable publishing.
- The contact form:
  - Has **client-side validation**.
  - Does **not** submit to a backend out-of-the-box.
  - Can be connected to:
    - Formspree
    - Netlify Forms
    - A custom PHP or other backend endpoint

See the “Contact form backend integration” section below.

---

### Animations & motion

- Uses **CSS transforms and opacity** for smooth, GPU-friendly transitions.
- **Scroll-triggered animations** (e.g. skill bars, section fade-ins) are implemented with `IntersectionObserver` where supported.
- **Carousel** transitions use CSS transforms for good performance.
- Respects `prefers-reduced-motion`:
  - If the user prefers reduced motion, animations are minimized.
- Includes a visible **“Animations on/off” toggle**:
  - Uses `localStorage` to persist preference.
  - Disables non-essential animations when turned off.

---

### Accessibility & a11y considerations

- Semantic HTML5 structure: `header`, `main`, `section`, `nav`, `footer`, etc.
- ARIA attributes for:
  - The language selector.
  - The projects carousel (roles and labels).
  - Form validation feedback.
- Keyboard support:
  - All interactive elements are keyboard-focusable.
  - Carousel supports **Left/Right** arrow navigation.
  - Focus styles are visible and high-contrast.
- Color palette is chosen with **WCAG AA** in mind (per theme).

You should still run automated and manual audits (e.g. Lighthouse, axe) after customizing content and colors.

---

### Performance & loading

- **Mobile-first** CSS, with media queries for larger screens.
- **Critical styles** included in main CSS; no blocking external CSS frameworks.
- Scripts loaded with `defer` where appropriate to avoid blocking rendering.
- Images:
  - Use `loading="lazy"` for non-critical images.
  - Use SVGs for icons where possible.
  - Prepared for responsive images (`srcset` attributes) where you add multiple sizes.

See `audit.txt` for more detailed performance recommendations.

---

### JavaScript architecture

- Vanilla JS only (no frameworks).
- Organized per style folder in `js/` as modules (where supported) or IIFE patterns:
  - `i18n.js` – language loading and switching.
  - `carousel.js` – projects carousel interactions.
  - `animations.js` – scroll and hover animations + motion toggle.
  - `main.js` – bootstrap code, event wiring, any shared utilities.
- Avoids polluting the global namespace.
- Defensive coding where possible (graceful degradation if elements are missing).

The site is readable and functional (**progressive enhancement**) even if JS is disabled:

- Projects show as a static, scrollable list.
- All navigation links work.
- No core content is hidden behind JS.

---

### Build tools (optional)

This repo is designed to work **without any build tool**.  
If you want to introduce one, recommended option:

- **Vite (vanilla)**:
  - Fast dev server with HMR.
  - Simple configuration for static sites.

Example (optional, not required):

```bash
npm create vite@latest my-portfolio -- --template vanilla
```

You can then move one of the `styles/style-X` folders into the Vite `src/` structure and adjust paths.  
This step is **not necessary** for normal usage.

---

### Contact form backend integration (examples)

The contact form is purely frontend by default. To enable sending:

- **Formspree**:
  - Create a Formspree form.
  - Replace the form `action` with your Formspree endpoint.
  - Ensure `method="POST"` and the input `name` attributes match Formspree expectations.

- **Netlify Forms**:
  - Add the required `data-netlify="true"` and `name` attributes.
  - Deploy to Netlify.
  - Netlify will detect and process form submissions.

- **Custom PHP endpoint**:
  - Point `action` to your PHP script.
  - Validate and sanitize all incoming data on the server.
  - Implement CSRF and spam-protection (honeypot or CAPTCHA).

Detailed integration steps are commented near the form markup in each `index.html`.

---

### Security & privacy notes

- Do **not** commit real secrets or API keys.
- Only publish email, phone, or social links you are comfortable making public.
- Consider:
  - A basic **Content-Security-Policy (CSP)** that:
    - Restricts script sources to self and any whitelisted CDNs.
    - Restricts image and font sources appropriately.
  - Avoiding unnecessary third-party scripts and trackers.
  - Serving everything over **HTTPS** in production.

Example CSP header (to adapt to your needs):

```text
Content-Security-Policy: default-src 'self'; img-src 'self' data: https:; script-src 'self'; style-src 'self' 'unsafe-inline'; font-src 'self' https:;
```

---

### Git & project initialization

If you want to version-control this project:

```bash
cd "portfolio website"
git init
git add .
git commit -m "Initial multi-style frontend portfolio for Casper Gutteling"
```

You can then create a remote repository (GitHub, GitLab, etc.) and push:

```bash
git branch -M main
git remote add origin <YOUR_REPO_URL>
git push -u origin main
```

---

### Open questions / placeholders you MUST review

Before deploying publicly, replace or confirm:

- `{{FULL_NAME}}` (if different from "Casper Gutteling").
- `{{BIO_SHORT}}`, `{{BIO_LONG}}`, `{{HERO_TAGLINE}}`.
- `{{CONTACT_EMAIL}}`, `{{CONTACT_LOCATION}}`, optional phone placeholders.
- `{{GITHUB_URL}}`, `{{LINKEDIN_URL}}`, `{{TWITTER_URL}}`, and any other social placeholders.
- Project data in each `data/projects.json`:
  - titles, descriptions, preview images, live URLs, repo URLs, tech tags.
- Any demo images or icons you do not want to use.

After updating content, rerun your own accessibility, performance, and security checks (Lighthouse, axe, security headers) to ensure the final deployed site meets your standards.

