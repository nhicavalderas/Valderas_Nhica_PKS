# Prototyping & Wireframing

> Prototyping bridges the gap between concept and implementation. This document covers the wireframing lifecycle, Figma's full workflow, Canva for presentations, user flow diagrams, and usability testing basics.

---

## Table of Contents
1. [Wireframing Stages](#1-wireframing-stages)
2. [Figma Workflow](#2-figma-workflow)
3. [Canva for Presentations](#3-canva-for-presentations)
4. [User Flow Diagrams](#4-user-flow-diagrams)
5. [Usability Testing Basics](#5-usability-testing-basics)
6. [External References](#external-references)

---

## 1. Wireframing Stages

The three fidelity levels form a progressive refinement pipeline:

```
LOW FIDELITY          MID FIDELITY          HIGH FIDELITY
─────────────         ─────────────         ─────────────
┌──────────┐          ┌──────────┐          ┌──────────┐
│ [Header] │          │ NavBar   │          │ ▓▓NavBar▓▓│
│          │          │          │          │          │
│ ████     │   ──→    │ Title    │   ──→    │ Product  │
│ ████████ │          │ Subtitle │          │ Showcase │
│ [  Btn ] │          │ [ CTA ]  │          │[Sign Up] │
└──────────┘          └──────────┘          └──────────┘
Pen & paper /         Grayscale /           Full color /
whiteboard            placeholder text      real content
~5 mins               ~30 mins              ~2-4 hours
```

| Stage | Fidelity | Tools | Purpose | Output |
|---|---|---|---|---|
| **Lo-Fi** | Sketches | Pen/paper, Excalidraw | Rapid ideation, layout exploration | Sketch / rough frames |
| **Mid-Fi** | Grayscale wireframes | Figma, Whimsical | Structure validation, spacing | Clickable grey wireframe |
| **Hi-Fi** | Pixel-perfect | Figma | Visual design, handoff to devs | Developer-ready prototype |

### When to Use Each

```
Idea → [Lo-Fi] → Stakeholder alignment → [Mid-Fi] → User testing → [Hi-Fi] → Dev handoff
```

- **Lo-Fi**: Use when you need to generate many ideas fast; avoid over-investing before validation.
- **Mid-Fi**: Use to test layout and navigation flows without color bias influencing feedback.
- **Hi-Fi**: Use for final stakeholder approval, usability testing with real users, and dev specs.

---

## 2. Figma Workflow

### Core Concepts

| Concept | Description |
|---|---|
| **Frame** | The canvas container for screens; use device presets (iPhone 14, Desktop 1440) |
| **Auto Layout** | Flexbox-like alignment inside frames; set direction, gap, padding, wrapping |
| **Component** | Reusable master element; edit the master to update all instances |
| **Variant** | Multiple states of a Component (default/hover/active/disabled) in one Component Set |
| **Prototype Link** | Arrow connections between frames that define navigation on click/hover |
| **Dev Mode** | Inspect panel for developers; shows CSS, measurements, and exported assets |

### Frame & Grid Setup

```
Frame: iPhone 14 (390 × 844)
  ├── Layout Grid: 4 columns, margin 16px, gutter 16px
  ├── Row Grid: 8px rows (8px base unit)
  └── Clip content: ON
```

### Auto Layout Cheat Sheet

```
Auto Layout Properties:
  Direction:      Horizontal | Vertical
  Gap:            Fixed (e.g. 16px) | Auto (space-between)
  Padding:        Top / Right / Bottom / Left (or shorthand)
  Alignment:      Start / Center / End / Space-between
  Min/Max Width:  Enables responsive stretching of items
  Wrap:           Enable for multi-line flex behavior
```

### Component & Variant Workflow

```
1. Design the base component (e.g., a Button)
2. Right-click → "Create Component" (⌘⌥K)
3. Duplicate the component within the same frame
4. Select all states → "Combine as Variants" (from Figma menu)
5. Name properties: State = Default / Hover / Disabled
                    Size  = Small / Medium / Large
6. In instances, switch between variants via the property panel
```

### Prototyping Links

```
Figma Prototype Tab:
  ┌──────────────────────────────────────────────────┐
  │ Trigger:   On Click / On Hover / After Delay     │
  │ Action:    Navigate To / Overlay / Swap Overlay   │
  │ Animation: Instant / Dissolve / Smart Animate     │
  │ Easing:    Ease In / Ease Out / Spring            │
  │ Duration:  300ms (recommended default)            │
  └──────────────────────────────────────────────────┘
```

### Dev Mode (Design-to-Dev Handoff)

```
Figma Dev Mode shows:
  • CSS/Tailwind properties for selected element
  • Exact spacing & dimensions with annotations
  • Export assets (PNG, SVG, WebP) with density options (@1x, @2x, @3x)
  • Component links back to the component library
  • Redline measurements on hover
```

### Figma Keyboard Shortcuts

| Action | Mac Shortcut |
|---|---|
| Create Frame | `F` |
| Create Component | `⌘⌥K` |
| Toggle Auto Layout | `⇧A` |
| Group | `⌘G` |
| Zoom to fit | `⇧1` |
| Preview prototype | `⌘⌥↵` |
| Find in layers | `⌘F` |
| Copy as CSS | Right-click → Copy/Paste as → Copy as CSS |

---

## 3. Canva for Presentations

Canva excels for pitch decks, portfolio presentations, and social media assets.

| Use Case | Canva Feature |
|---|---|
| Pitch Decks | Presentation templates (16:9), Magic Animate transitions |
| Portfolio PDF | Custom 1200×800 frames, PDF export with bleed |
| Social Media | Pre-sized templates (Instagram 1080×1080, LinkedIn banner) |
| Brand Kit | Store logo, brand fonts, and palette for team consistency |
| Collaboration | Share link → team members edit simultaneously |

### Canva vs Figma — When to Use Which

| Task | Figma | Canva |
|---|---|---|
| UI/UX design & prototyping | ✅ Primary | ✗ |
| Pixel-perfect component libraries | ✅ | ✗ |
| Marketing decks & presentations | ✗ | ✅ Primary |
| Quick social media graphics | Possible | ✅ Faster |
| Developer handoff | ✅ Dev Mode | ✗ |
| Brand assets for non-designers | ✗ | ✅ Easier |

---

## 4. User Flow Diagrams

A user flow maps every path a user takes to complete a task.

### Notation Legend

```
( Start / End )   ← Rounded rectangle = Terminal
[  Action  ]      ← Rectangle = User action / Screen
< Decision? >     ← Diamond = Decision / Branching point
→                 ← Arrow = Flow direction
```

### Example: Onboarding Flow

```
(App Launch)
     |
     ▼
< Has Account? > ──Yes──→ [Login Screen]
     |                          |
    No                    [Enter Email + PW]
     |                          |
     ▼                    < Valid? > ──No──→ [Show Error]
[Register Screen]               |
     |                         Yes
[Enter Name/Email/PW]           |
     |                          ▼
[Verify Email]           (Home Dashboard)
     |
     ▼
(Home Dashboard)
```

### Tools for User Flows

| Tool | Notes |
|---|---|
| **FigJam** | Native Figma whiteboard; easy to link to Figma designs |
| **Miro** | Collaborative; great for remote team workshops |
| **Whimsical** | Clean, fast diagramming with pre-made shapes |
| **draw.io / diagrams.net** | Free, exportable, good for technical flows |
| **Lucidchart** | Enterprise-grade diagramming with templates |

---

## 5. Usability Testing Basics

### The 5-User Rule (Nielsen's Law)

> Testing with just **5 users** uncovers approximately **85% of usability problems**.

```
Users Tested: 1   2   3   4   5   6   7   8   9  10
Issues Found: 31% 52% 67% 76% 85% 90% 93% 95% 97% 99%
              ───────────────────────────────────────
                        Diminishing returns after 5
```

**Practical implication:** Run multiple rounds of 5-user tests with fixes in between rather than one large test.

### Think-Aloud Protocol

Participants narrate their thoughts while completing tasks:

```
Moderator Script:
  1. "We're testing the design, not you — there are no wrong answers."
  2. "Please think out loud as you use the app."
  3. [Give task]: "Find and purchase a product under $20."
  4. Observe silently; only clarify if stuck for > 2 minutes.
  5. Post-task: "What was confusing? What worked well?"
```

### Usability Test Plan Template

| Section | Content |
|---|---|
| **Goal** | What question are you answering? |
| **Tasks** | 3–5 specific task scenarios (not UI instructions) |
| **Participants** | 5 users matching your target persona |
| **Metrics** | Task completion rate, time-on-task, error rate, SUS score |
| **Tools** | Lookback.io, UserTesting.com, or Zoom (recorded) |

### System Usability Scale (SUS)

10-item questionnaire (1–5 scale); score × 2.5 = SUS score (0–100).

| SUS Score | Grade | Adjective |
|---|---|---|
| 90 – 100 | A+ | Best Imaginable |
| 80 – 89 | A | Excellent |
| 70 – 79 | B | Good |
| 68 | C | OK (Industry Average) |
| < 68 | D-F | Poor |

---

## External References

1. [Figma Official Help Center](https://help.figma.com/) — Comprehensive guides for all Figma features including Auto Layout and Dev Mode
2. [Nielsen Norman Group — Usability Testing](https://www.nngroup.com/articles/usability-testing-101/) — Why 5 users is the magic number, methodology details
3. [Interaction Design Foundation — Wireframing](https://www.interaction-design.org/literature/topics/wireframing) — Fidelity stages, best practices, and tools comparison

---

*← [Back to README](../README.md) · Next: [Layout Planning](./03-layout-planning.md) →*
