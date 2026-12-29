---
name: "Pixora AI Design System"
description: "Precision creative studio design system for Pixora AI, pairing deep neutral surfaces with restrained violet accents and Geist typography across dark and light modes."
---

## Overview

Pixora AI is a commercial-grade AI image editing and utility SaaS platform built for creators, designers, e-commerce sellers, and everyday users who need fast, accurate image workflows without clutter. The design language is **Precision Studio Minimalism**: high-craft, calm, and utility-first, with generous negative space, crisp 1px borders, subtle surface stepping, and restrained violet accents reserved strictly for active tools, primary actions, and focus states.

- **Brand Identity:** Custom geometric "P" emblem combining the letter P with a cropped image frame, paired with the **Pixora AI** wordmark. **Zero taglines anywhere.**
- **Do's:**
  - Support both Light Mode (default across marketing and workspace) and Dark Mode using semantic `light-*` and `dark-*` tokens.
  - Use Lucide-style 1.5px stroke icons consistently across all navigation, tool rails, and actions. Never use emojis as interface icons.
  - Maximize canvas space in the editor, keep tool rails and property panels clearly separated, and show explicit loading, empty, error, and success states.
  - Keep numbers, dimensions, file sizes, zoom percentages, and timestamps in `tabular-nums` monospace or clean sans.
- **Don'ts:**
  - Never add a tagline, slogan, or marketing subtitle beneath or beside the Pixora AI logo.
  - Never use generic AI sparkle icons in the logo, excessive glassmorphism, backdrop blurs, neon glows, or decorative floating animations inside the workspace.
  - Never use fake customer logos, fabricated testimonials, or unrealistic statistics.

## Colors

The color system anchors the dark studio workspace in deep neutral charcoal (`#111114`, `#19191F`, `#1F1F27`) with crisp `#F5F5F7` typography and `#303039` hairline borders, while the light theme uses soft neutral backgrounds (`#F7F7FA`), subtle grey secondary surfaces (`#EFEFF5`), and pure white cards (`#FFFFFF`). Violet (`#8B5CF6` / `#A78BFA` in dark mode, `#6D3BD7` in light mode) is the sole brand accent, paired with `#22C55E` strictly for semantic success states.

```yaml
colors:
  brand-violet: "#8B5CF6"
  brand-violet-soft: "#A78BFA"
  success: "#22C55E"
  on-success: "#002109"
  error: "#E0453E"
  on-error: "#070707"
  warning: "#CA801E"
  on-warning: "#2A2A2A"
  light:
    primary: "#6D3BD7"
    on-primary: "#FFFFFF"
    primary-container: "#E9DDFF"
    on-primary-container: "#23005C"
    secondary: "#F5EEFF"
    on-secondary: "#381385"
    surface: "#F7F7FA"
    on-surface: "#141418"
    surface-secondary: "#EFEFF5"
    on-surface-secondary: "#141418"
    surface-card: "#FFFFFF"
    on-surface-card: "#141418"
    muted: "#5F5E61"
    border: "#E2E2E9"
    border-strong: "#C8C5CA"
  dark:
    primary: "#8B5CF6"
    on-primary: "#0F0F12"
    primary-container: "#3C0091"
    on-primary-container: "#E9DDFF"
    secondary: "#272730"
    on-secondary: "#F5F5F7"
    surface: "#111114"
    on-surface: "#F5F5F7"
    surface-secondary: "#19191F"
    on-surface-secondary: "#F5F5F7"
    surface-card: "#1F1F27"
    on-surface-card: "#F5F5F7"
    muted: "#A1A1AA"
    border: "#303039"
    border-strong: "#47464A"
```

## Typography

**Geist** serves as both the headline and body typeface for sharp geometric clarity at every scale, paired with **Geist Mono** for pixel dimensions, file sizes, zoom levels, and keyboard shortcuts.

Icons: Lucide

```yaml
typography:
  display-lg:
    fontFamily: "Geist"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 58px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Geist"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.6px
  headline-lg:
    fontFamily: "Geist"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Geist"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Geist"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "Geist"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Geist"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Geist"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Geist"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Marketing pages use a centered `1280px` max-width container with generous section rhythm (`48px`–`64px`) and `24px` page gutters. The application workspace uses a full-bleed fluid shell: a collapsible `240px` left sidebar (`64px` collapsed) in the dashboard/tools, and a dedicated 3-pane studio layout in the Main Image Editor (`56px` left tool rail, flexible center canvas, `300px` right properties panel) with a `56px` top toolbar. All spacing follows a strict `4px` / `8px` grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  gutter-2xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established primarily through **tonal surface stepping** (`surface` → `surface-secondary` → `surface-card`) paired with crisp `1px` structural borders (`border`). Shadows are restrained and used only on floating popovers, dropdowns, modals, and toast notifications in light mode; dark mode relies on tonal separation and subtle `1px` borders without heavy drop shadows or glassmorphism blurs.

## Shapes

Clean, technical geometry with modest corner radii: `6px`–`8px` for buttons, inputs, and tool items; `12px` for cards and panels; `16px` for modals and hero previews; `9999px` for pills, avatars, and toggle switches.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions in the application workspace are immediate (`100ms`–`150ms` ease-out) so editing controls never feel sluggish. Marketing entrance transitions and modal/drawer reveals use a crisp `220ms` decelerating curve. Constant floating animations and decorative loops are prohibited.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, calm, and practical. Speaks like a sharp creative tool, never hype-driven or buzzword-heavy.
- **Capitalisation:** Sentence case for headings, labels, and descriptions; concise Title Case or Verb-Object for primary action buttons (`Start Editing`, `Remove Background`, `Export Image`).
- **States:** Empty states state what is missing and offer one direct action (`Upload an image to begin`). Error states explain what failed and how to retry. Success states confirm the completed action concisely (`Image exported as PNG`).
- **Formatting:** Dimensions use `1920 × 1080 px`, file sizes use `1.4 MB` / `420 KB`, percentages use `68%`, all rendered in `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Slider** → `@components/slider.html` — `slider-continuous`, `slider-discrete`, `slider-range`
- **Toggle** → `@components/toggle.html` — `toggle-standard`, `toggle-label`, `toggle-description`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
