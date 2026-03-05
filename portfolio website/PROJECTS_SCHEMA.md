## `data/projects.json` – Exact JSON schema

This document defines the **exact JSON schema** for the `data/projects.json` file used in each style folder.

Each style folder (`styles/style-1/`, `styles/style-2/`, `styles/style-3/`) contains its own `data/projects.json`.  
All of them share the **same structure**.

---

### Top-level structure

```json
{
  "projects": [
    {
      "title": "string",
      "slug": "string",
      "shortDescription": "string",
      "longDescription": "string",
      "previewImage": "string",
      "liveUrl": "string or null",
      "repoUrl": "string or null",
      "techTags": ["string", "..."]
    }
  ]
}
```

---

### Field-by-field specification

- **`projects`** (array, required)
  - A list of project objects.
  - The order of this array defines the order in the carousel and project lists.

#### Project object

Each item in `projects` must be an object with the following fields:

- **`title`** (string, required)
  - Human-readable project name.
  - Example: `"Interactive Portfolio Website"`, `"Real-time Dashboard"`.

- **`slug`** (string, required)
  - Short, URL-safe identifier for the project.
  - Only use lowercase letters, numbers, and hyphens.
  - Example: `"portfolio-website"`, `"realtime-dashboard"`.

- **`shortDescription`** (string, required)
  - 1–2 sentence summary shown on cards and in the carousel.
  - Example:
    - `"A responsive portfolio showcasing modern frontend techniques and animations."`

- **`longDescription`** (string, required)
  - Longer description for detail views or expanded sections.
  - Can be 2–6 sentences, but stays plain text (no HTML).
  - Example:
    - `"This project focuses on accessible, mobile-first design with a strong emphasis on performance and smooth micro-interactions. It includes a multilingual setup and a reusable component system."`

- **`previewImage`** (string, required)
  - Path or URL to the main preview image.
  - Can be:
    - A relative path (e.g. `"assets/images/portfolio-preview.jpg"`), or
    - An absolute URL (e.g. `"https://example.com/images/portfolio-preview.jpg"`).
  - Recommended aspect ratio: around 16:9 or 4:3 for consistent card layouts.

- **`liveUrl`** (string or `null`, optional but recommended)
  - Link to a live demo of the project.
  - Use `null` if there is no live demo.
  - Example: `"https://example.com/portfolio"` or `null`.

- **`repoUrl`** (string or `null`, optional)
  - Link to the project’s source repository (GitHub, GitLab, etc.).
  - Use `null` if the source is private or not available.
  - Example: `"https://github.com/username/portfolio"` or `null`.

- **`techTags`** (array of strings, required)
  - List of technologies used in the project.
  - Example:
    - `["HTML", "CSS", "JavaScript"]`
    - `["TypeScript", "React", "Vite"]`

---

### Example `projects.json` with demo content

> NOTE: The values here are **demo content** and should be replaced with your real projects.  
> You can keep the same structure and adjust the data.

```json
{
  "projects": [
    {
      "title": "Interactive Portfolio Experience",
      "slug": "interactive-portfolio-experience",
      "shortDescription": "A responsive, animation-rich portfolio experience showcasing frontend skills and micro-interactions.",
      "longDescription": "This project highlights a modern frontend portfolio with multiple visual themes, a11y-focused navigation, and a multilingual interface. It demonstrates component-based CSS, lazy-loaded media, and a fully accessible projects carousel.",
      "previewImage": "assets/images/{{PROJECT_1_PREVIEW}}",
      "liveUrl": "https://{{PROJECT_1_LIVE_URL}}",
      "repoUrl": "https://{{PROJECT_1_REPO_URL}}",
      "techTags": ["HTML", "CSS", "JavaScript"]
    },
    {
      "title": "Dashboard UI Prototype",
      "slug": "dashboard-ui-prototype",
      "shortDescription": "A clean dashboard UI with cards, charts, and responsive layout components.",
      "longDescription": "A conceptual dashboard interface focused on layout systems, visual hierarchy, and responsive grids. It emphasizes accessible color usage, keyboard-friendly widgets, and reusable UI patterns suitable for complex web applications.",
      "previewImage": "assets/images/{{PROJECT_2_PREVIEW}}",
      "liveUrl": "https://{{PROJECT_2_LIVE_URL}}",
      "repoUrl": "https://{{PROJECT_2_REPO_URL}}",
      "techTags": ["HTML", "CSS", "JavaScript"]
    },
    {
      "title": "Experimental Motion Playground",
      "slug": "experimental-motion-playground",
      "shortDescription": "A collection of subtle motion experiments and micro-interactions for the modern web.",
      "longDescription": "This playground explores motion principles such as easing, staggered animations, and scroll-triggered reveals. All animations respect prefers-reduced-motion and include a manual toggle to disable motion-heavy effects.",
      "previewImage": "assets/images/{{PROJECT_3_PREVIEW}}",
      "liveUrl": "https://{{PROJECT_3_LIVE_URL}}",
      "repoUrl": "https://{{PROJECT_3_REPO_URL}}",
      "techTags": ["HTML", "CSS", "JavaScript"]
    }
  ]
}
```

---

### Placeholders you should replace

In your real `projects.json`, you should replace:

- `{{PROJECT_1_PREVIEW}}`, `{{PROJECT_2_PREVIEW}}`, `{{PROJECT_3_PREVIEW}}` with actual filenames.
- `{{PROJECT_1_LIVE_URL}}`, `{{PROJECT_2_LIVE_URL}}`, `{{PROJECT_3_LIVE_URL}}` with real live URLs (or set to `null`).
- `{{PROJECT_1_REPO_URL}}`, `{{PROJECT_2_REPO_URL}}`, `{{PROJECT_3_REPO_URL}}` with Git repository URLs (or set to `null`).

If you do **not** have real data yet, you can:

- Keep the placeholder-style values, or
- Replace them with a clear placeholder like `"https://example.com"` and change them later.

---

### Validation hints

To avoid errors:

- Ensure the JSON is **valid**:
  - Double quotes around all keys and string values.
  - No trailing commas.
- Ensure:
  - Every `project.slug` is **unique**.
  - `techTags` is always an array, even if it has only one item.
  - `liveUrl` and `repoUrl` are either:
    - A valid URL string, or
    - `null`.

You can use online JSON validators or your editor’s JSON support to check before deploying.

