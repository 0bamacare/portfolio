## Code Review Template – After Each Change

Use this template to review any change you make to the project.  
It is designed to cover **linting**, **accessibility**, **performance**, **security**, and **refactoring** aspects.

Fill in the sections below for each significant change or set of changes.

---

### 1. Change summary

- **Date**:
- **Author**:
- **Files touched**:
- **Short description of change**:

---

### 2. Linting & code-quality checks

List the commands you ran and summarize any issues.

**Suggested commands (examples):**

- **HTMLHint** (HTML):

  ```bash
  npx htmlhint "**/*.html"
  ```

- **Stylelint** (CSS):

  ```bash
  npx stylelint "**/*.css"
  ```

- **ESLint** (JS):

  ```bash
  npx eslint "**/*.js"
  ```

**Results summary:**

- HTML:
  - Issues found: ...
  - Notes: ...
- CSS:
  - Issues found: ...
  - Notes: ...
- JS:
  - Issues found: ...
  - Notes: ...

**Actions taken / planned:**

- ...

---

### 3. Accessibility (a11y) review

Check both **automated** and **manual** aspects.

**Automated tools (examples):**

- Browser devtools Lighthouse audit.
- axe DevTools or similar browser extension.

**Checklist:**

- Landmarks:
  - [ ] Proper use of `header`, `main`, `nav`, `footer`, and `section`.
  - [ ] Unique, descriptive page titles.
- Keyboard navigation:
  - [ ] All interactive elements focusable and operable via keyboard.
  - [ ] Visible focus states with sufficient contrast.
- Forms:
  - [ ] Each input has an associated `<label>` or `aria-label`.
  - [ ] Validation messages announced clearly (visually and via ARIA where applicable).
- Carousel:
  - [ ] Next/previous buttons keyboard-accessible.
  - [ ] Slides announced meaningfully (e.g. `aria-label`, `aria-roledescription`).
- Color & contrast:
  - [ ] Text and UI elements meet WCAG AA contrast guidelines.
  - [ ] No information is conveyed by color alone.
- Motion:
  - [ ] `prefers-reduced-motion` respected.
  - [ ] Animations can be switched off via the UI toggle.

**Findings:**

- ...

**Improvements made / planned:**

- ...

---

### 4. Performance review

**Tools (examples):**

- Lighthouse (Performance tab).
- WebPageTest (if deployed).

**Key performance aspects:**

- [ ] Minimal render-blocking CSS/JS.
- [ ] Scripts loaded with `defer` or at the end of `<body>` where possible.
- [ ] Images optimized and using `loading="lazy"` where appropriate.
- [ ] Responsive images (`srcset`) for large hero/preview images.
- [ ] CSS and JS kept lean; no unused, large libraries.

**Metrics (if measured):**

- Lighthouse score(s): ...
- Largest Contentful Paint (LCP): ...
- Cumulative Layout Shift (CLS): ...
- Total Blocking Time (TBT): ...

**Optimizations made / planned:**

- ...

---

### 5. Security & privacy review

**Checkpoints:**

- [ ] No secrets or private API keys in the repo.
- [ ] No unsafe inline scripts if avoidable.
- [ ] External scripts and resources are from trusted sources.
- [ ] Considered adding/adjusting a Content-Security-Policy (CSP).
- [ ] Forms:
  - [ ] Input validation on client-side (basic).
  - [ ] Server-side validation and sanitization planned/implemented (if applicable).
  - [ ] Spam protection plan (honeypot, CAPTCHA, rate-limiting) documented.

**Findings:**

- ...

**Mitigations / next steps:**

- ...

---

### 6. Refactoring & maintainability

**Questions to consider:**

- Is the HTML structure clear and semantic?
- Are CSS variables and component classes organized logically?
- Is JS modular enough (no unnecessary globals, clear responsibilities per file)?
- Are there any duplicated patterns that could be turned into reusable components?

**Observations:**

- ...

**Refactor ideas:**

- ...

---

### 7. Regression checks

List what you manually tested after the change:

- [ ] Home page layout on mobile, tablet, desktop.
- [ ] Projects carousel (keyboard, mouse, touch).
- [ ] Language switching (all supported languages).
- [ ] Contact form validation and error messages.
- [ ] Animations on/off toggle behavior.

**Notes:**

- ...

---

### 8. Final review decision

- [ ] Approved as-is.
- [ ] Approved with follow-up tasks (listed above).
- [ ] Changes required before merge/deployment.

**Reviewer signature / name:**

- ...

