# Pixora AI — Design Preferences (Source of Truth)

This directory is the central source of truth for all approved UI/UX design decisions for **Pixora AI**, exported and aligned from **Google Stitch**.

> **Governance Rule:** Every future frontend implementation must follow these approved design references. Any proposed visual deviation must be reviewed and approved before implementation.
>
> **Status Policy:** Specifications not yet finalized or exported from Google Stitch are explicitly marked as **Pending**. Do not invent or assume missing design values.

---

## Directory Structure

```text
design-preferences/
├── README.md                    # Usage guide and governance (this file)
├── brand-guidelines.md          # Brand identity, voice, and visual principles
├── logo-guidelines.md           # Logo variants, clear space, usage rules
├── color-palette.md             # Approved color tokens and semantic roles
├── themes.md                    # Dark-first and light theme specifications
├── typography.md                # Font families, scale, weights, line heights
├── spacing-and-layout.md        # Grid, spacing scale, radii, editor layout
├── components.md                # Reusable UI component specifications
├── responsive-behaviour.md      # Breakpoints and adaptive layout rules
├── animation-guidelines.md      # Motion principles, durations, easing
├── references/                  # Approved Google Stitch screen exports
│   ├── landing-page/
│   ├── dashboard/
│   ├── image-editor/
│   ├── background-remover/
│   ├── image-tools/
│   ├── authentication/
│   ├── pricing/
│   ├── projects/
│   ├── settings/
│   └── mobile-screens/
└── assets/                      # Approved static brand & visual assets
    ├── logos/
    ├── icons/
    └── visual-assets/
```

---

## How Developers Should Use This Folder

1. **Before building any screen or component:**
   - Check the matching subfolder in `references/` for approved Google Stitch screenshots, exports, or specs.
   - Cross-check colors, typography, spacing, and component states against the Markdown guidelines in this folder.
2. **When implementing styles:**
   - Use approved design tokens defined in `color-palette.md`, `typography.md`, and `spacing-and-layout.md`.
   - Do not hardcode arbitrary hex colors, font sizes, or ad-hoc spacing values when a token exists.
3. **When something is marked `Pending`:**
   - Do **not** invent a permanent visual specification.
   - Flag the pending item for design review and update the corresponding `.md` file once approved in Google Stitch.
4. **When proposing a visual change:**
   - Submit the proposed change for review first.
   - Update the reference asset in `references/` or `assets/` and the relevant guideline doc *before* merging frontend changes.

---

## Reference Naming Convention

When adding exported Google Stitch files into `references/<screen>/`, use descriptive, versioned filenames:

- `<screen>-desktop-dark-v1.png`
- `<screen>-desktop-light-v1.png`
- `<screen>-mobile-dark-v1.png`
- `<screen>-empty-state-v1.png`
- `<screen>-loading-state-v1.png`

---

## Related Documentation

- Product requirements: [`../prd.md`](../prd.md)
