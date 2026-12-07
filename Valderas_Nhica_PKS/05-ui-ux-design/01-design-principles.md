# Design Principles

> A strong visual design foundation makes interfaces intuitive, accessible, and beautiful. This document covers visual hierarchy, typography, color theory, and WCAG accessibility standards.

---

## Table of Contents
1. [Visual Hierarchy](#1-visual-hierarchy)
2. [Typography](#2-typography)
3. [Color Theory](#3-color-theory)
4. [Accessibility (WCAG)](#4-accessibility-wcag)
5. [External References](#external-references)

---

## 1. Visual Hierarchy

Visual hierarchy guides the eye through a design in order of importance, using these properties:

### The Six Hierarchy Tools

| Tool | High Priority | Low Priority |
|---|---|---|
| **Size** | Large text/elements | Small text/elements |
| **Color** | Saturated, brand color | Muted, grey tones |
| **Contrast** | High contrast on key CTAs | Low contrast for secondary info |
| **Spacing** | Large padding/margin around focal points | Dense spacing for supplementary content |
| **Proximity** | Related items grouped tightly | Unrelated items have clear gaps |
| **Typography Weight** | Bold / Black weight | Regular / Light weight |

### Hierarchy in Action (Page Layout)

```
┌─────────────────────────────────────────────────┐
│  LOGO          Nav Item   Nav Item   [CTA BTN]  │  ← HIGH: nav & CTA
├─────────────────────────────────────────────────┤
│                                                 │
│     ██████████  H1: HERO HEADLINE  ██████████   │  ← HIGHEST: H1
│          Subheadline supporting the hero text   │  ← HIGH: subhead
│              [ Primary CTA ]  [ Secondary ]     │  ← HIGH: CTAs
│                                                 │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ Card H3  │  │ Card H3  │  │ Card H3  │      │  ← MED: section
│  │ body txt │  │ body txt │  │ body txt │      │  ← LOW: body
│  └──────────┘  └──────────┘  └──────────┘      │
├─────────────────────────────────────────────────┤
│  Footer: links · copyright · social icons       │  ← LOWEST
└─────────────────────────────────────────────────┘
```

### Proximity Principle

Elements placed near each other are perceived as related:

```
✗ POOR — No grouping        ✓ GOOD — Clear groups

Label                       Label
Input                       Input

Label                       Label
Input                       Input

Button                      [    Button    ]
```

---

## 2. Typography

### Typeface Pairing

Pair a **display/serif** with a **humanist sans-serif**, or two contrasting sans-serif weights.

| Role | Example Pairing | Notes |
|---|---|---|
| Heading + Body | Playfair Display + Source Sans 3 | Classic editorial feel |
| Heading + Body | Inter (Bold) + Inter (Regular) | Single-family, modern app UI |
| Heading + Body | Fraunces + DM Sans | Warm, contemporary |
| Mono (code) | Fira Code / JetBrains Mono | Ligature support for devs |

### Type Scale (Modular Scale — 1.250 Major Third)

| Token | Size | Usage |
|---|---|---|
| `text-xs` | 12px | Labels, captions, badges |
| `text-sm` | 14px | Secondary body, helper text |
| `text-base` | 16px | Primary body text |
| `text-lg` | 18px | Lead paragraphs |
| `text-xl` | 20px | Card titles |
| `text-2xl` | 24px | Section headings (H3) |
| `text-3xl` | 30px | Page sub-headings (H2) |
| `text-4xl` | 36px | Page headings (H1) |
| `text-5xl` | 48px | Hero headings |

### Line-Height & Readability Rules

```
┌───────────────────────────────────────────────┐
│ Ideal line length: 60–75 characters (~650px)  │
│                                               │
│ Body text line-height:   1.5 – 1.8            │
│ Heading line-height:     1.1 – 1.3            │
│ Min font size (body):    16px (never < 14px)  │
│ Letter-spacing (caps):   0.05–0.1em           │
└───────────────────────────────────────────────┘
```

```css
/* Good body typography defaults */
body {
  font-family: 'Inter', system-ui, sans-serif;
  font-size: 1rem;      /* 16px */
  line-height: 1.6;
  letter-spacing: 0;
  max-width: 65ch;      /* constrain line length */
}

h1, h2, h3 {
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;  /* slightly tighter for large text */
}
```

---

## 3. Color Theory

### The Color Wheel

```
             YELLOW
           /        \
    Y-GREEN           YELLOW-ORANGE
   /                              \
GREEN                              ORANGE
   \                              /
    BLUE-GREEN           RED-ORANGE
           \        /
             RED-VIOLET — VIOLET — BLUE-VIOLET — BLUE
```

| Category | Colors | Notes |
|---|---|---|
| **Primary** | Red, Yellow, Blue | Cannot be mixed from others |
| **Secondary** | Orange, Green, Violet | Mixing two primaries |
| **Tertiary** | Red-Orange, Yellow-Green, etc. | Mixing primary + adjacent secondary |

### Color Harmony Schemes

| Scheme | Definition | Feel | Example |
|---|---|---|---|
| **Complementary** | Opposite on wheel | High contrast, vibrant | Blue + Orange |
| **Analogous** | 2–3 adjacent colors | Harmonious, natural | Blue + Blue-Green + Green |
| **Triadic** | 3 equidistant colors | Balanced, colorful | Red + Yellow + Blue |
| **Split-Complementary** | Base + two adjacent to its complement | Softer than complementary | Blue + Yellow-Orange + Red-Orange |
| **Monochromatic** | Tints/shades of one hue | Elegant, cohesive | Navy → Sky Blue → Alice Blue |

### The 60-30-10 Rule

```
┌─────────────────────────────────────────────┐
│                                             │
│    60% — Dominant / Neutral Background      │
│          (White, Light Grey, Cream)         │
│                                             │
│    30% — Secondary / Brand Color            │
│          (Navbars, Cards, Sections)         │
│                                             │
│    10% — Accent / CTA Color                 │
│          (Buttons, Links, Highlights)       │
│                                             │
└─────────────────────────────────────────────┘
```

### Practical Color Palette Structure

```css
:root {
  /* Neutrals (60%) */
  --color-bg:          #FFFFFF;
  --color-surface:     #F8FAFC;
  --color-border:      #E2E8F0;
  --color-text:        #1E293B;
  --color-text-muted:  #64748B;

  /* Brand (30%) */
  --color-primary:     #4F46E5;   /* Indigo */
  --color-primary-100: #EEF2FF;
  --color-primary-700: #3730A3;

  /* Accent (10%) */
  --color-accent:      #F59E0B;   /* Amber */
  --color-danger:      #EF4444;
  --color-success:     #22C55E;
}
```

---

## 4. Accessibility (WCAG)

WCAG (Web Content Accessibility Guidelines) defines contrast standards to ensure readability for all users.

### Contrast Ratio Levels

| Level | Min Contrast Ratio | Applies To |
|---|---|---|
| **AA (Normal Text)** | 4.5 : 1 | Text < 18pt (< 24px) or < 14pt bold |
| **AA (Large Text)** | 3.0 : 1 | Text ≥ 18pt (24px) or ≥ 14pt bold |
| **AA (UI Components)** | 3.0 : 1 | Borders, icons, input outlines |
| **AAA (Normal Text)** | 7.0 : 1 | Enhanced accessibility requirement |
| **AAA (Large Text)** | 4.5 : 1 | Enhanced large text |

### Contrast Ratio Examples

```
Background: #FFFFFF (White)

Text Color       Ratio     AA Normal   AA Large   AAA Normal
─────────────────────────────────────────────────────────────
#000000 Black    21.0:1       ✓           ✓          ✓
#1E293B Slate-900 16.1:1      ✓           ✓          ✓
#4F46E5 Indigo-600 4.7:1      ✓           ✓          ✗
#64748B Slate-500  3.9:1      ✗           ✓          ✗
#94A3B8 Slate-400  2.5:1      ✗           ✗          ✗
#CBD5E1 Slate-300  1.5:1      ✗           ✗          ✗
```

### Additional Accessibility Rules

| Rule | Guideline |
|---|---|
| Focus indicators | Always visible; min 3:1 ratio against adjacent colors |
| Font size | Minimum 16px for body; never use `px` for root font size (use `rem`) |
| Color alone | Never use color as the **only** means of conveying information |
| Alt text | All meaningful images must have descriptive `alt` attributes |
| Touch targets | Minimum 44×44px (Apple HIG) / 48×48dp (Material Design) |
| Headings | Use a logical heading hierarchy (H1 → H2 → H3, never skip levels) |

### How to Check Contrast

```
Tools:
  • WebAIM Contrast Checker: https://webaim.org/resources/contrastchecker/
  • Figma plugin: Contrast (Stark)
  • Browser DevTools: Accessibility panel
  • CLI: npx accessible-colors
```

---

## External References

1. [WCAG 2.2 Guidelines (W3C)](https://www.w3.org/TR/WCAG22/) — The official accessibility standard specification
2. [Typography on the Web — Smashing Magazine](https://www.smashingmagazine.com/2021/04/complete-guide-typography-css/) — Deep dive into CSS typography best practices
3. [Color Theory for Designers — Adobe](https://color.adobe.com/create/color-wheel) — Interactive color wheel and palette generator

---

*← [Back to README](../README.md) · Next: [Prototyping](./02-prototyping.md) →*
