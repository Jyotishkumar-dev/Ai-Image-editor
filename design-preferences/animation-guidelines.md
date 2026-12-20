# Animation Guidelines — Pixora AI

**Status:** Base motion principles defined from `prd.md` · Exact easing/curves: **Pending**

## Approved Principles
- Subtle, purposeful micro-transitions only.
- Target duration for standard UI micro-transitions: `150ms–200ms`.
- Canvas interactions must remain snappy (< `100ms` visual response).
- Avoid excessive, flashy, or distracting animations.

## Motion Specifications
| Interaction | Duration | Easing | Status |
| :--- | :--- | :--- | :--- |
| Button / control hover | `150ms–200ms` | **Pending** | Draft |
| Modal / drawer open & close | **Pending** | **Pending** | **Pending** |
| Dropdown / tooltip appear | **Pending** | **Pending** | **Pending** |
| AI processing overlay transition | **Pending** | **Pending** | **Pending** |
| Before/after slider handle drag | Real-time (no lag) | Linear / direct | Approved |

## Accessibility
- Respect `prefers-reduced-motion: reduce`: **Required** (exact fallback styling: **Pending**).
