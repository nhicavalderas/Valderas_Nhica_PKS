# Layout Planning

> Effective layout planning ensures your UI adapts seamlessly from mobile to desktop. This document covers CSS Grid, Flexbox, a 12-column grid system, Tailwind CSS utilities, spacing systems, and container queries.

---

## Table of Contents
1. [CSS Grid vs Flexbox — Side by Side](#1-css-grid-vs-flexbox--side-by-side)
2. [12-Column Grid System](#2-12-column-grid-system)
3. [Breakpoints](#3-breakpoints)
4. [Tailwind CSS Utility-First Approach](#4-tailwind-css-utility-first-approach)
5. [Spacing System (4px/8px Base Unit)](#5-spacing-system-4px8px-base-unit)
6. [Container Queries](#6-container-queries)
7. [External References](#external-references)

---

## 1. CSS Grid vs Flexbox — Side by Side

| Dimension | CSS Grid | Flexbox |
|---|---|---|
| **Axis** | Two-dimensional (rows + columns) | One-dimensional (row OR column) |
| **Best For** | Page layout, complex grids | Component-level alignment |
| **Placement** | Explicit cell placement | Flow-based (items fill available space) |
| **Gap** | `gap`, `column-gap`, `row-gap` | Same `gap` property |
| **Alignment** | `justify-items`, `align-items`, `place-items` | `justify-content`, `align-items`, `align-self` |

### CSS Grid Examples

```css
/* Basic 3-column grid */
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

/* Named areas layout */
.page-layout {
  display: grid;
  grid-template-areas:
    "header  header  header"
    "sidebar main    main  "
    "footer  footer  footer";
  grid-template-columns: 260px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }

/* Auto-fill responsive grid (no media queries needed) */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
}

/* Explicit placement */
.featured-card {
  grid-column: 1 / 3;   /* span 2 columns */
  grid-row: 1 / 2;
}
```

### Flexbox Examples

```css
/* Horizontal navbar */
.navbar {
  display: flex;
  justify-content: space-between;  /* logo left, links right */
  align-items: center;
  padding: 0 24px;
  height: 64px;
}

/* Centered card */
.centered-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

/* Responsive row that wraps */
.card-row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
.card-row > * {
  flex: 1 1 280px;   /* grow, shrink, min basis */
  max-width: 400px;
}

/* Column layout with footer pinned to bottom */
.card {
  display: flex;
  flex-direction: column;
}
.card__footer {
  margin-top: auto;  /* push footer to bottom */
}
```

### Visual Comparison

```
GRID — 2D control:               FLEXBOX — 1D flow:
┌────┬────┬────┐                 ┌──────────────────────┐
│ A  │ B  │ C  │  ← Row 1       │ [A] [B] [C] [D] [E]  │  → Row
├────┼────┼────┤                 └──────────────────────┘
│ D  │ E  │ F  │  ← Row 2       Items flow left-to-right
├────┼────┼────┤
│ G  │ H  │ I  │  ← Row 3       ┌───┐
└────┴────┴────┘                 │ A │
Rows AND columns defined         │ B │  ← Column direction
                                 │ C │
                                 └───┘
```

---

## 2. 12-Column Grid System

The 12-column grid is the standard for web layouts because 12 is divisible by 2, 3, 4, and 6.

```
|──────────────────────── 1200px container ─────────────────────────|
| col | col | col | col | col | col | col | col | col | col | col | col |
|  1  |  2  |  3  |  4  |  5  |  6  |  7  |  8  |  9  | 10  | 11  | 12  |

Common Layouts:
  Full width:       12 columns  (100%)
  Two halves:       6 + 6       (50% / 50%)
  Thirds:           4 + 4 + 4   (33% / 33% / 33%)
  Sidebar + main:   3 + 9       (25% / 75%)
  Content + aside:  8 + 4       (66% / 33%)
```

### CSS Implementation

```css
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}

.row {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 24px;
}

/* Utility classes for column spans */
.col-1  { grid-column: span 1; }
.col-2  { grid-column: span 2; }
.col-3  { grid-column: span 3; }
.col-4  { grid-column: span 4; }
.col-6  { grid-column: span 6; }
.col-8  { grid-column: span 8; }
.col-9  { grid-column: span 9; }
.col-12 { grid-column: span 12; }
```

---

## 3. Breakpoints

Standard breakpoints across frameworks:

| Name | Prefix | Range | Typical Device |
|---|---|---|---|
| **Mobile** (default) | — | 0 – 639px | Phones |
| **Small** | `sm:` | 640px – 767px | Large phones |
| **Medium** | `md:` | 768px – 1023px | Tablets |
| **Large** | `lg:` | 1024px – 1279px | Laptops |
| **Extra Large** | `xl:` | 1280px – 1535px | Desktops |
| **2XL** | `2xl:` | 1536px+ | Wide monitors |

### Mobile-First CSS

```css
/* Base: mobile (no media query) */
.card-grid {
  display: grid;
  grid-template-columns: 1fr;     /* 1 column on mobile */
  gap: 16px;
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop: 3 columns */
@media (min-width: 1024px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

---

## 4. Tailwind CSS Utility-First Approach

Tailwind generates atomic CSS classes directly in HTML, eliminating the need for custom CSS in most cases.

### Installation (Next.js)

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./app/**/*.{js,ts,jsx,tsx}', './components/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        brand: { 500: '#4F46E5', 600: '#4338CA' },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
  plugins: [],
};
```

### Core Utility Examples

```html
<!-- Responsive card grid -->
<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
  <div class="rounded-xl bg-white p-6 shadow-md hover:shadow-lg transition-shadow">
    <h3 class="text-lg font-semibold text-slate-900">Card Title</h3>
    <p class="mt-2 text-sm text-slate-600">Card body text goes here.</p>
    <button class="mt-4 w-full rounded-lg bg-indigo-600 px-4 py-2 text-sm font-medium
                   text-white hover:bg-indigo-700 focus:outline-none focus:ring-2
                   focus:ring-indigo-500 focus:ring-offset-2">
      Learn More
    </button>
  </div>
</div>

<!-- Centered page layout with sidebar -->
<div class="flex min-h-screen">
  <aside class="w-64 shrink-0 border-r border-slate-200 bg-slate-50 p-6">
    <!-- Sidebar content -->
  </aside>
  <main class="flex-1 overflow-y-auto p-8">
    <!-- Main content -->
  </main>
</div>
```

### Tailwind Class Reference

| Category | Classes | Notes |
|---|---|---|
| **Layout** | `flex`, `grid`, `block`, `hidden` | Display property |
| **Flexbox** | `flex-row`, `flex-col`, `justify-between`, `items-center` | Flex alignment |
| **Grid** | `grid-cols-{n}`, `col-span-{n}`, `gap-{n}` | Grid config |
| **Spacing** | `p-{n}`, `px-{n}`, `py-{n}`, `m-{n}`, `mt-{n}` | Padding/margin |
| **Sizing** | `w-full`, `max-w-{n}`, `h-{n}`, `min-h-screen` | Width/height |
| **Typography** | `text-{size}`, `font-{weight}`, `leading-{n}`, `tracking-{n}` | Text styling |
| **Color** | `bg-{color}-{shade}`, `text-{color}-{shade}` | Colors |
| **Borders** | `rounded-{size}`, `border`, `border-{color}` | Border/radius |
| **Shadows** | `shadow-{size}` | Box shadow |
| **Responsive** | `sm:`, `md:`, `lg:`, `xl:` | Breakpoint prefixes |
| **State** | `hover:`, `focus:`, `active:`, `disabled:` | Pseudo-class prefixes |

---

## 5. Spacing System (4px/8px Base Unit)

A consistent spacing scale based on a **4px base unit** (or **8px** for larger gaps) ensures visual rhythm.

### Tailwind Spacing Scale

| Token | px value | rem | Tailwind Class |
|---|---|---|---|
| 1 | 4px | 0.25rem | `p-1`, `m-1`, `gap-1` |
| 2 | 8px | 0.5rem | `p-2`, `m-2`, `gap-2` |
| 3 | 12px | 0.75rem | `p-3` |
| 4 | 16px | 1rem | `p-4` — **base unit** |
| 6 | 24px | 1.5rem | `p-6` |
| 8 | 32px | 2rem | `p-8` |
| 10 | 40px | 2.5rem | `p-10` |
| 12 | 48px | 3rem | `p-12` |
| 16 | 64px | 4rem | `p-16` |

### Spacing Rules of Thumb

```
Related elements:   gap-2  to  gap-4   (8px – 16px)
Card padding:       p-4    to  p-6     (16px – 24px)
Section spacing:    py-12  to  py-24   (48px – 96px)
Page margins:       px-4   to  px-8    (16px – 32px)
```

---

## 6. Container Queries

Container queries allow components to respond to their **parent container size** rather than the viewport width. This makes components truly reusable.

```css
/* Define a containment context */
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

/* Style based on container width */
.card {
  display: flex;
  flex-direction: column;  /* stacked on small containers */
}

@container card (min-width: 400px) {
  .card {
    flex-direction: row;   /* side-by-side on wider containers */
  }
}

@container card (min-width: 600px) {
  .card__title {
    font-size: 1.5rem;
  }
}
```

### Container Query vs Media Query

```
Media Query                     Container Query
────────────────                ──────────────────────────────
Viewport-based                  Container-based
@media (min-width: 768px) {}    @container (min-width: 400px) {}
One breakpoint for all          Per-component, context-aware
Less reusable                   Highly reusable components
```

```html
<!-- Container query in Tailwind (v3.2+ with @tailwindcss/container-queries plugin) -->
<div class="@container">
  <div class="flex flex-col @md:flex-row gap-4">
    <img class="w-full @md:w-40 rounded-lg" src="..." />
    <p class="text-sm @md:text-base">Responsive card text.</p>
  </div>
</div>
```

---

## External References

1. [CSS Grid — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) — Complete CSS Grid specification with interactive examples
2. [Tailwind CSS Documentation](https://tailwindcss.com/docs) — Full utility class reference, config options, and plugins
3. [CSS Container Queries — web.dev](https://web.dev/articles/cq-stable) — Google's guide to container queries with browser support notes

---

*← [Back to README](../README.md) · Next: [Interactive Media](./04-interactive-media.md) →*
