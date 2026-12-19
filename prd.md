# Product Requirements Document (PRD) — Pixora AI

| Field | Details |
| :--- | :--- |
| **Product Name** | Pixora AI |
| **Tagline** | Edit. Enhance. Create. |
| **Product Type** | Full-Stack AI Image Editor SaaS |
| **Document Version** | 1.0.0 |
| **Status** | Draft — Ready for Review |
| **Last Updated** | December 19, 2026 |
| **Owner** | Product & Engineering Team |

> **Workspace Note:** Initial repository inspection showed a clean workspace containing only `.git/` and an empty `html.index` file. This document serves as the single source of truth prior to implementation.

---

## Table of Contents

1. [Product Identity & Vision](#1-product-identity--vision)
2. [Target Audience & Personas](#2-target-audience--personas)
3. [Final Technology Stack](#3-final-technology-stack)
4. [High-Level System Architecture & Data Model](#4-high-level-system-architecture--data-model)
5. [Core Features & Functional Requirements](#5-core-features--functional-requirements)
6. [Non-Functional Requirements](#6-non-functional-requirements)
7. [UI/UX & Branding Requirements](#7-uiux--branding-requirements)
8. [Image Editor Workspace Architecture](#8-image-editor-workspace-architecture)
9. [Application Pages & Route Specifications](#9-application-pages--route-specifications)
10. [Monetization & Subscription Architecture](#10-monetization--subscription-architecture)
11. [Risks, Mitigations & Constraints](#11-risks-mitigations--constraints)
12. [Release Phases & Out of Scope](#12-release-phases--out-of-scope)

---

## 1. Product Identity & Vision

### 1.1 Product Identity
- **Product Name:** Pixora AI
- **Tagline:** *Edit. Enhance. Create.*
- **Category:** Browser-based AI Image Editing & Media Optimization SaaS

### 1.2 Product Vision
Build a modern, intuitive, professional image editing platform that allows users to upload, edit, enhance, transform, and export images directly in the browser—without requiring advanced image editing skills or heavy desktop software.

### 1.3 Problem Statement
Everyday creators, sellers, and small teams rely on fragmented tools: one site to remove backgrounds, another to compress images, a third to convert formats, and complex desktop editors for basic color or crop adjustments. Pixora AI unifies these workflows into a single, fast, dark-first creative workspace backed by reliable cloud transformations and AI background removal.

### 1.4 Product Goals & Success Metrics
| Goal | Metric | Target (Initial 90 Days Post-Launch) |
| :--- | :--- | :--- |
| Fast time-to-value | Median time from landing to first exported image | < 90 seconds |
| Reliable editing | Image processing & export success rate | >= 99.0% |
| User retention | 30-day returning active editors | >= 25% |
| Conversion | Free-to-paid conversion (Razorpay Test Mode validation) | >= 3%–5% benchmark readiness |
| Performance | Largest Contentful Paint (LCP) on marketing & dashboard | < 2.5 s |

---

## 2. Target Audience & Personas

| Segment | Primary Needs | Key Pixora AI Workflows |
| :--- | :--- | :--- |
| **Content Creators** | Fast thumbnails, clean cutouts, consistent visual tone | Background removal, filters, crop/rotate, PNG/WebP export |
| **Students** | Free, zero-install tool for presentations and assignments | Upload, resize, brightness/contrast fixes, format conversion |
| **Freelancers** | Reliable client-ready assets and project history | Non-destructive editing, undo/redo, batch compression, history |
| **Graphic Designers** | Precision adjustments and clean minimal workspace | Dark-first canvas, zoom, before/after comparison, lossless export |
| **E-Commerce Sellers** | Clean white/transparent product photos & fast load sizes | ClearBackdrop AI removal, exact resize dimensions, compression |
| **Small Businesses** | Brand-ready social and web assets without hiring specialists | All-in-one dashboard, predictable subscription, quick downloads |

---

## 3. Final Technology Stack

The following stack is fixed and must be used without replacement:

| Feature | Technology |
| :--- | :--- |
| **Frontend** | React.js |
| **Styling** | Tailwind CSS |
| **Backend** | Node.js + Express.js |
| **Database** | MongoDB Atlas |
| **Authentication** | Google OAuth + JWT |
| **Image Storage** | Cloudinary |
| **AI Background Removal** | ClearBackdrop API |
| **Image Resize** | Cloudinary |
| **Image Compression** | Cloudinary |
| **Image Filters** | Cloudinary |
| **Format Conversion** | Cloudinary |
| **Payment Gateway** | Razorpay Test Mode |
| **Frontend Deployment** | Vercel |
| **Backend Deployment** | Render |

### 3.1 Stack Responsibilities
- **Vercel (React.js + Tailwind CSS):** Serves the SPA, static assets, client-side routing, and editor canvas UI.
- **Render (Node.js + Express.js):** Hosts REST APIs, JWT/OAuth flows, Cloudinary signed uploads & transformation orchestration, ClearBackdrop API proxying, Razorpay order/webhook verification, and admin endpoints.
- **MongoDB Atlas:** Stores users, auth providers, projects, edit history snapshots, subscriptions, payment records, usage quotas, and audit logs.
- **Cloudinary:** Primary object storage, CDN delivery, and server-verified transformation engine (resize, compression, filters, format conversion).
- **ClearBackdrop API:** Server-side AI background removal provider invoked exclusively through the backend to protect API keys.
- **Razorpay Test Mode:** Subscription checkout, payment verification via HMAC signature, and webhook lifecycle handling.

---

## 4. High-Level System Architecture & Data Model

### 4.1 System Architecture Diagram

```mermaid
flowchart LR
    User["User Browser (React + Tailwind on Vercel)"]
    API["REST API (Node.js + Express on Render)"]
    DB["MongoDB Atlas"]
    Cloud["Cloudinary (Storage & Transformations)"]
    AI["ClearBackdrop API (AI BG Removal)"]
    Pay["Razorpay (Test Mode Payments)"]
    OAuth["Google OAuth 2.0"]

    User -->|HTTPS + JWT| API
    User -->|Direct Signed Upload / CDN Fetch| Cloud
    User -->|OAuth Redirect| OAuth
    OAuth -->|Callback Code| API
    User -->|Checkout Modal| Pay
    Pay -->|Webhooks & Signature Verify| API
    API --> DB
    API --> Cloud
    API --> AI
```

### 4.2 Core Database Collections (MongoDB Atlas)
- **`users`**: `_id`, `name`, `email` (unique), `passwordHash` (nullable for OAuth-only), `googleId` (sparse unique), `avatarUrl`, `role` (`user` | `admin`), `isActive`, `subscriptionPlan` (`free` | `pro` | `business`), `subscriptionStatus`, `usage` (monthly AI removals, exports, storage bytes), `createdAt`, `updatedAt`.
- **`projects`**: `_id`, `userId`, `title`, `originalPublicId`, `originalUrl`, `currentPublicId`, `currentUrl`, `thumbnailUrl`, `originalMeta` (`width`, `height`, `format`, `bytes`), `currentMeta`, `activeTool`, `editState` (crop, rotate, flip, brightness, contrast, saturation, filter preset, bgRemoved flag), `status` (`active` | `archived` | `deleted`), `createdAt`, `updatedAt`.
- **`editHistory`**: `_id`, `projectId`, `userId`, `version`, `actionType`, `editStateSnapshot`, `outputUrl`, `createdAt`.
- **`subscriptions`**: `_id`, `userId`, `planId`, `status` (`active` | `pending` | `cancelled` | `expired`), `currentPeriodStart`, `currentPeriodEnd`, `razorpaySubscriptionId`, `razorpayOrderId`, `updatedAt`.
- **`payments`**: `_id`, `userId`, `orderId`, `paymentId`, `signatureVerified`, `amount`, `currency`, `planId`, `status` (`created` | `paid` | `failed`), `failureReason`, `createdAt`.
- **`passwordResets`**: `_id`, `userId`, `tokenHash`, `expiresAt`, `usedAt`.

---

## 5. Core Features & Functional Requirements

Every major feature below includes its description, user story, functional requirements, expected behavior, error/edge cases, and acceptance criteria.

---

### 5.1 User Registration and Login
- **Description:** Standard email/password account creation and sign-in flow for Pixora AI.
- **User Story:** *As a new or returning user, I want to register and log in with my email and password so that I can save projects and access my editing workspace.*
- **Functional Requirements:**
  - Support registration with `name`, `email`, and `password`.
  - Validate email format and enforce minimum password policy (8+ characters, at least one letter and one number).
  - Hash passwords with a strong salted algorithm (`bcrypt`).
  - Support login with `email` and `password`, returning a signed JWT (and optional refresh token via `HttpOnly` cookie).
  - Provide forgot-password request and reset flow with expiring single-use tokens.
- **Expected Behaviour:** Valid registration creates a `free` tier user, authenticates them, and redirects to `/dashboard`. Valid login restores session and navigates to the previously requested route or `/dashboard`.
- **Error & Edge Cases:**
  - Duplicate email registration returns `409 Conflict` with a clear, non-leaking message.
  - Invalid credentials return generic `401 Unauthorized` ("Invalid email or password").
  - Unregistered email on password reset still returns a generic confirmation message to prevent user enumeration.
  - Account disabled by an admin blocks login with `403 Forbidden`.
- **Acceptance Criteria:**
  - User can register, log out, and log back in successfully.
  - Passwords are never stored or returned in plaintext.
  - Invalid inputs display inline, field-level validation errors.

---

### 5.2 Google OAuth Authentication
- **Description:** One-click sign-in and sign-up using Google OAuth 2.0.
- **User Story:** *As a user, I want to sign in with my Google account so I can start editing quickly without creating a new password.*
- **Functional Requirements:**
  - Redirect user to Google OAuth consent screen requesting `profile` and `email` scopes.
  - Backend exchanges authorization code, verifies ID token, and links or creates the user in MongoDB Atlas.
  - Issue the same Pixora AI JWT session as standard login.
  - If an email already exists with a password account, safely link `googleId` when email is verified by Google.
- **Expected Behaviour:** Clicking "Continue with Google" opens Google consent, returns to the callback URL, establishes a session, and redirects to `/dashboard`.
- **Error & Edge Cases:**
  - User cancels Google consent screen -> redirect to `/login` with a non-intrusive notice.
  - Missing/unverified email from Google -> reject sign-in with an informative error.
  - Network or OAuth state mismatch -> reject request (`400`) to prevent CSRF.
- **Acceptance Criteria:**
  - New Google user is created with `role: user` and `plan: free`.
  - Returning Google user lands directly on `/dashboard` without duplicate records.

---

### 5.3 JWT-Based Authentication
- **Description:** Stateless token-based authentication and role authorization across all protected API routes.
- **User Story:** *As a platform operator, I want all private endpoints protected by verifiable JWTs so user images and billing data remain secure.*
- **Functional Requirements:**
  - Sign JWTs with a strong server-side secret stored in environment variables.
  - Include minimal claims: `sub` (userId), `role`, `plan`, `iat`, `exp`.
  - Protect private routes with Express auth middleware; protect `/api/admin/*` with role-check middleware (`role === 'admin'`).
  - Support clean logout by clearing client tokens / `HttpOnly` cookies.
- **Expected Behaviour:** Authenticated requests succeed automatically. Expired or missing tokens return `401` and prompt re-authentication.
- **Error & Edge Cases:**
  - Tampered, malformed, or expired JWT -> `401 Unauthorized`.
  - Non-admin user accessing admin endpoints -> `403 Forbidden`.
  - Deleted or suspended user with an unexpired JWT -> rejected after DB status check on sensitive routes.
- **Acceptance Criteria:**
  - All protected routes fail closed without a valid JWT.
  - No secrets or signing keys are exposed to the frontend bundle.

---

### 5.4 User Dashboard
- **Description:** Central workspace hub displaying recent projects, quick tool shortcuts, storage/usage summary, and subscription status.
- **User Story:** *As a logged-in user, I want a clean dashboard to jump straight into an editing tool or resume recent projects.*
- **Functional Requirements:**
  - Display primary CTA to open a new project in the editor.
  - Provide quick-launch cards for core tools: Image Editor, Background Remover, Image Resize, Image Compressor, Format Converter.
  - List recent projects with thumbnail, title, last edited timestamp, format badge, and quick actions (Open, Rename, Duplicate, Delete).
  - Show real plan usage metrics (AI removals used/limit, storage used). Never display fake or hardcoded stats.
- **Expected Behaviour:** Empty accounts see a purposeful onboarding empty state with a drag-and-drop upload prompt. Returning users see their latest projects sorted by `updatedAt` descending.
- **Error & Edge Cases:**
  - API failure loading projects shows a retryable error banner without crashing the shell.
  - Missing Cloudinary thumbnail falls back cleanly to a neutral placeholder.
- **Acceptance Criteria:**
  - Dashboard renders accurately on desktop, tablet, and mobile viewports.
  - All stats reflect live backend data from MongoDB Atlas.

---

### 5.5 Image Upload and Management
- **Description:** Secure upload, validation, listing, renaming, and deletion of user images backed by Cloudinary.
- **User Story:** *As a user, I want to upload and organize my images so I can edit them anytime from my account.*
- **Functional Requirements:**
  - Support `JPG`, `JPEG`, `PNG`, `WEBP` uploads (max file size enforced by plan tier, e.g., 10 MB Free / 25 MB Pro).
  - Validate MIME type and file size on both client and server.
  - Persist asset metadata in MongoDB Atlas `projects` collection linked to `userId`.
  - Allow users to rename projects and delete projects (removing both DB record and Cloudinary asset).
- **Expected Behaviour:** Uploaded image appears immediately in the workspace or dashboard with accurate dimensions, format, and file size.
- **Error & Edge Cases:**
  - Unsupported format (e.g., `.exe`, `.pdf`, `.svg`) -> rejected with explicit supported formats message.
  - File exceeds plan limit -> prompt with clear size limit and upgrade path.
  - Upload interrupted or Cloudinary timeout -> clean rollback with retry option.
- **Acceptance Criteria:**
  - Valid images upload reliably and persist across page refreshes.
  - Deleting a project removes it from the UI and triggers Cloudinary cleanup.

---

### 5.6 Drag-and-Drop Image Upload
- **Description:** Direct drag-and-drop upload zone available on the Dashboard, Editor empty state, and standalone tool pages.
- **User Story:** *As a user, I want to drag an image file from my computer directly onto the canvas so I can start editing without clicking through dialogs.*
- **Functional Requirements:**
  - Highlight drop zone on `dragenter`/`dragover` with a clear violet accent border (`#8B5CF6`).
  - Support click-to-browse fallback via native file input.
  - Display real-time upload progress indicator and image preview during transfer.
  - Reject multiple files in single-image tools with a clear hint (use first file or ask user to drop one image).
- **Expected Behaviour:** Dropping a valid image file immediately begins upload and opens it in the active tool or editor canvas.
- **Error & Edge Cases:**
  - Dropping a non-image file shows an inline toast/banner without navigating away.
  - Browser default drop behavior (opening the file in the tab) is prevented across the app drop area.
- **Acceptance Criteria:**
  - Works smoothly across Chrome, Firefox, Safari, and Edge.
  - Keyboard-accessible fallback button is always present.

---

### 5.7 AI Background Removal (ClearBackdrop API)
- **Description:** One-click AI subject segmentation and background removal powered by the ClearBackdrop API.
- **User Story:** *As an e-commerce seller or creator, I want to automatically remove image backgrounds so I can export clean transparent PNGs or place products on solid colors.*
- **Functional Requirements:**
  - Send source image to Express backend endpoint, which proxies the request to ClearBackdrop API.
  - Store the resulting transparent PNG in Cloudinary and link it to the user's project.
  - Allow toggling between transparent checkerboard, solid color background preview (e.g., white, `#111114`, custom hex), and original image.
  - Track and enforce monthly AI background removal quota per user plan.
- **Expected Behaviour:** Clicking "Remove Background" displays a focused processing state, updates the canvas with the cutout upon completion, and records an undoable history step.
- **Error & Edge Cases:**
  - ClearBackdrop API timeout, rate limit, or 5xx error -> preserve original image, show retry option, and do not deduct user quota.
  - Quota exhausted -> display remaining count (`0`) and link to `/pricing`.
  - Low-contrast image where subject cannot be isolated -> notify user and keep original intact.
- **Acceptance Criteria:**
  - ClearBackdrop API key is never exposed to the browser.
  - Output downloads as a valid PNG preserving alpha transparency.
  - Failed API calls never decrement usage counters.

---

### 5.8 Main Image Editing Workspace
- **Description:** Unified, browser-based creative editor housing all core transformation and adjustment tools in one responsive interface.
- **User Story:** *As a user, I want a focused, professional editing workspace where I can see my image clearly and apply edits without clutter.*
- **Functional Requirements:**
  - Integrate crop, rotate, flip, zoom, brightness, contrast, saturation, filters, AI background removal, undo/redo, reset, before/after comparison, and export.
  - Maintain a structured non-destructive `editState` object in the client and sync checkpoints to the backend.
  - Auto-save or provide explicit save indicator ("Saved" / "Saving..." / "Unsaved changes").
- **Expected Behaviour:** All edits update the canvas smoothly with immediate visual feedback. See Section 8 for the full workspace layout specification.
- **Error & Edge Cases:**
  - Navigating away with unsaved changes prompts a confirmation warning.
  - Very high-resolution images are previewed at optimized resolution while exports use full quality.
- **Acceptance Criteria:**
  - Workspace matches the design philosophy in Section 7.
  - Core editing tools are reachable in 1–2 clicks.

---

### 5.9 Image Crop and Rotate
- **Description:** Interactive cropping with aspect-ratio presets and precision rotation controls.
- **User Story:** *As a user, I want to crop and straighten my images to standard aspect ratios so they fit social media, thumbnails, and product listings.*
- **Functional Requirements:**
  - Provide Freeform crop plus presets: `1:1`, `4:5`, `16:9`, `9:16`, `4:3`, `3:2`.
  - Allow dragging corner/edge handles to adjust crop bounds.
  - Support 90° clockwise/counter-clockwise rotation buttons and fine-angle slider (`-180°` to `+180°`).
  - Provide explicit "Apply" and "Cancel" actions inside crop mode.
- **Expected Behaviour:** Applying a crop updates canvas bounds and pushes a single entry onto the undo stack. Cancelling discards temporary crop handles.
- **Error & Edge Cases:**
  - Prevent zero-width or zero-height crop boxes (enforce minimum e.g. `16x16` px).
  - Rotating a cropped image must keep content centered within valid bounds.
- **Acceptance Criteria:**
  - Exported image strictly matches the applied crop area and rotation angle.

---

### 5.10 Flip and Zoom
- **Description:** Horizontal/vertical mirroring and smooth canvas magnification controls.
- **User Story:** *As a designer, I want to flip images and zoom in closely to inspect fine edges and details.*
- **Functional Requirements:**
  - Provide Flip Horizontal and Flip Vertical toggles.
  - Provide Zoom In (`+`), Zoom Out (`-`), Fit to Screen, `100%` actual size, and percentage indicator (`25%` to `400%`).
  - Allow pan when zoomed beyond viewport bounds (spacebar+drag or drag pan mode).
- **Expected Behaviour:** Flip modifies image output state (and is undoable). Zoom and pan are viewport-only controls and do *not* alter the exported image dimensions.
- **Error & Edge Cases:**
  - Clamp zoom strictly between min (`25%`) and max (`400%`).
  - Resetting zoom centers the image inside the canvas viewport cleanly.
- **Acceptance Criteria:**
  - Zoom never mutates saved image metadata.
  - Flip toggles reflect accurately in both preview and final export.

---

### 5.11 Brightness, Contrast, and Saturation
- **Description:** Real-time tonal adjustment sliders for fine-tuning exposure, contrast, and color intensity.
- **User Story:** *As a content creator, I want to adjust brightness, contrast, and saturation to quickly fix lighting without complex color grading tools.*
- **Functional Requirements:**
  - Sliders for Brightness (`-100` to `+100`), Contrast (`-100` to `+100`), and Saturation (`-100` to `+100`), defaulting to `0`.
  - Show exact numeric value beside each slider with double-click or per-slider reset icon to return to `0`.
  - Apply real-time preview in the canvas and translate values to equivalent Cloudinary transformation parameters on save/export.
- **Expected Behaviour:** Dragging a slider previews changes at 60fps; releasing the slider commits one undo history entry (avoiding flooding the stack per pixel drag).
- **Error & Edge Cases:**
  - Extreme values must not produce broken canvas rendering or invalid Cloudinary URLs.
- **Acceptance Criteria:**
  - Exported Cloudinary output visually matches the editor preview.
  - Slider values persist when reopening a saved project.

---

### 5.12 Image Filters
- **Description:** Curated, tasteful one-click filter presets powered by Cloudinary transformation pipelines.
- **User Story:** *As a user, I want to apply clean photo filters quickly so my images look cohesive and polished.*
- **Functional Requirements:**
  - Provide curated presets such as: `Original`, `Vivid`, `Warm`, `Cool`, `Matte`, `Grayscale`, `Sepia`, `High Contrast`, `Soft Fade`.
  - Render small thumbnail previews of the active image with each filter applied.
  - Support switching between filters non-destructively and combining with basic tonal sliders.
- **Expected Behaviour:** Clicking a preset immediately updates the main canvas and highlights the active filter card with a violet border.
- **Error & Edge Cases:**
  - If a Cloudinary filter preview fails to load, gracefully fall back to CSS approximation and notify on export.
- **Acceptance Criteria:**
  - Selecting `Original` removes the active filter cleanly without resetting unrelated edits like crop.

---

### 5.13 Undo and Redo
- **Description:** Client-side history stack enabling safe, multi-step reversal and re-application of edits.
- **User Story:** *As an editor, I want to undo and redo my actions so I can experiment freely without losing good results.*
- **Functional Requirements:**
  - Maintain bounded `past[]`, `present`, and `future[]` stacks (minimum 30–50 steps).
  - Support toolbar buttons and keyboard shortcuts (`Ctrl/Cmd + Z` for Undo, `Ctrl/Cmd + Shift + Z` or `Ctrl/Cmd + Y` for Redo).
  - Disable buttons visually when stack is empty.
- **Expected Behaviour:** Any new edit made after undoing clears the `future[]` redo stack to maintain deterministic history.
- **Error & Edge Cases:**
  - Slider drags commit only on pointer release (`onChangeEnd`).
  - Pressing undo at the initial state is a safe no-op.
- **Acceptance Criteria:**
  - Undo/redo works consistently across crop, rotate, flip, adjustments, filters, and background removal.

---

### 5.14 Image Resizing
- **Description:** Dedicated resize tool and editor capability powered by Cloudinary transformations.
- **User Story:** *As a user, I want to resize an image to exact pixel dimensions or percentages while keeping aspect ratio intact.*
- **Functional Requirements:**
  - Input fields for Width (`px`) and Height (`px`) plus an aspect-ratio lock toggle (on by default).
  - Quick presets (e.g., Instagram Square `1080×1080`, YouTube Thumbnail `1280×720`, Full HD `1920×1080`, Story `1080×1920`).
  - Show before/after dimensions and estimated file size.
  - Process output using Cloudinary server-side resize transformations.
- **Expected Behaviour:** Changing width automatically computes height when aspect ratio is locked.
- **Error & Edge Cases:**
  - Prevent negative, zero, decimal, or excessively large dimensions (e.g., > `8000 px`).
  - Warn users when upscaling significantly beyond original dimensions (potential quality loss).
- **Acceptance Criteria:**
  - Downloaded file matches requested pixel dimensions accurately.

---

### 5.15 Image Compression
- **Description:** Lossy and smart compression workflow powered by Cloudinary quality optimization (`q_auto` and manual quality levels).
- **User Story:** *As an e-commerce seller or web developer, I want to reduce image file size with minimal visible quality loss so my pages load faster.*
- **Functional Requirements:**
  - Quality selector slider (`10%` to `100%`) plus smart presets: `Auto (Balanced)`, `Small File`, `High Quality`.
  - Display original file size, compressed file size, and exact percentage saved.
  - Provide visual side-by-side / slider preview before download.
- **Expected Behaviour:** Adjusting quality fetches/updates the compressed preview and recalculates output size.
- **Error & Edge Cases:**
  - If compression produces a larger file than the original (rare edge case on already tiny images), inform the user and offer the original file.
- **Acceptance Criteria:**
  - Compression statistics reflect real bytes returned by Cloudinary, never fabricated estimates.

---

### 5.16 Image Format Conversion
- **Description:** Seamless conversion between common web image formats using Cloudinary (`f_jpg`, `f_png`, `f_webp`).
- **User Story:** *As a user, I want to convert my image between JPG, PNG, and WEBP formats so it meets website or platform requirements.*
- **Functional Requirements:**
  - Support conversion targets: `JPG`, `PNG`, `WEBP`.
  - Clearly show original format and target format with resulting file size.
  - Warn users when converting a transparent PNG/WEBP to JPG (transparency will be flattened to white or user-selected background color).
- **Expected Behaviour:** Selecting target format converts via Cloudinary and prepares a ready-to-download asset.
- **Error & Edge Cases:**
  - Handle unsupported source formats or conversion timeouts with a clear retry message.
- **Acceptance Criteria:**
  - Downloaded file has the exact extension, MIME type, and valid header of the selected format.

---

### 5.17 Image Export and Download
- **Description:** Final export modal/drawer allowing users to configure filename, format, quality, and download directly.
- **User Story:** *As a user, I want to export my finished image with full control over format and quality so I can use it immediately.*
- **Functional Requirements:**
  - Configurable filename (sanitized for filesystem safety).
  - Format selector (`PNG`, `JPG`, `WEBP`), quality slider (for lossy formats), and output dimensions summary.
  - Trigger browser file download cleanly via backend/Cloudinary `fl_attachment` URL.
  - Record export event in project metadata.
- **Expected Behaviour:** Clicking "Download Image" shows a brief preparing indicator and triggers the browser download dialog automatically.
- **Error & Edge Cases:**
  - Popup blockers or cross-origin restrictions must be handled using proper attachment headers/blob download fallback.
  - Handle expired signed URLs by regenerating via the backend.
- **Acceptance Criteria:**
  - Exported image reflects every active transformation accurately.

---

### 5.18 Project History
- **Description:** Searchable, filterable archive of all user projects and saved editing states.
- **User Story:** *As a user, I want to review, reopen, or delete my previous projects so I don't have to re-edit images from scratch.*
- **Functional Requirements:**
  - Paginated list/grid view of user projects with thumbnail, title, date edited, format, and file size.
  - Search by project title and filter by tool/type or format.
  - Actions: Reopen in Editor, Download latest export, Rename, Delete (with confirmation modal).
- **Expected Behaviour:** Reopening a project restores both the original image and its last saved `editState`.
- **Error & Edge Cases:**
  - No search matches -> clear "No matching projects" state with button to clear filters.
  - Empty history -> helpful CTA to upload first image.
- **Acceptance Criteria:**
  - Users can only view and modify their own projects (`userId` ownership enforced on every API call).

---

### 5.19 Cloudinary Integration
- **Description:** Centralized media storage, CDN delivery, and server-side transformation layer.
- **User Story:** *As an architect, I want all uploads and transformations standardized through Cloudinary so the app remains fast, reliable, and scalable.*
- **Functional Requirements:**
  - Organize assets into structured folders (e.g., `pixora/{userId}/originals`, `pixora/{userId}/processed`).
  - Use signed upload presets or backend-mediated uploads to prevent unauthorized storage abuse.
  - Build deterministic transformation URLs for resize, compression, filters, and format conversion.
  - Delete orphaned assets from Cloudinary when a user deletes a project or account.
- **Expected Behaviour:** All image URLs served to the client use HTTPS and CDN optimization headers.
- **Error & Edge Cases:**
  - Cloudinary rate limits or credentials failure return structured `502`/`503` errors without crashing the Node server.
- **Acceptance Criteria:**
  - API secret (`CLOUDINARY_API_SECRET`) exists strictly on the backend.

---

### 5.20 Subscription Management
- **Description:** Tiered plan management (Free, Pro, Business) governing quotas, max upload size, and access to premium tools.
- **User Story:** *As a user, I want to clearly see my current plan, usage limits, and upgrade or cancel options.*
- **Functional Requirements:**
  - Display current plan, billing status, renewal/expiry date, and real usage bars.
  - Allow upgrading from Free to Pro/Business via Razorpay checkout.
  - Support cancellation of active subscription at period end without abruptly wiping existing projects.
- **Expected Behaviour:** Successful payment immediately updates `users.subscriptionPlan` and unlocks upgraded quotas in the UI.
- **Error & Edge Cases:**
  - Downgrading or expiring keeps existing projects accessible for view/download while enforcing Free-tier limits on *new* operations.
- **Acceptance Criteria:**
  - Backend middleware enforces plan quotas independently of frontend UI checks.

---

### 5.21 Razorpay Payment Integration (Test Mode)
- **Description:** Checkout order creation, client modal execution, HMAC signature verification, and webhook handling in Razorpay Test Mode.
- **User Story:** *As a customer, I want a reliable, transparent checkout experience to upgrade my Pixora AI plan.*
- **Functional Requirements:**
  - Backend creates Razorpay order (`POST /api/payments/create-order`) using server-side plan pricing (never trust client-supplied amount).
  - Frontend opens Razorpay Checkout modal using Test Mode Key ID.
  - Backend verifies `razorpay_signature` using HMAC-SHA256 (`POST /api/payments/verify`) before marking payment `paid`.
  - Support Razorpay webhook endpoint to reconcile asynchronous payment events.
  - Record all transactions in MongoDB `payments` collection.
- **Expected Behaviour:**
  - Verified payment redirects to `/payment-success` with order summary.
  - Failed or cancelled payment redirects to `/payment-failure` with clear reason and retry CTA.
- **Error & Edge Cases:**
  - Invalid HMAC signature -> reject upgrade, log security warning, mark payment suspicious/failed.
  - Duplicate webhook delivery -> handle idempotently using unique `paymentId`/`orderId`.
  - User closes Razorpay modal -> no plan mutation occurs.
- **Acceptance Criteria:**
  - Razorpay Secret Key is strictly backend-only.
  - Test Mode badge/indicator is clearly visible during testing/staging.

---

### 5.22 User Profile and Settings
- **Description:** Account preferences, profile details, password updates, and connected auth management.
- **User Story:** *As a user, I want to update my name, avatar, password, and account preferences from one settings page.*
- **Functional Requirements:**
  - Edit display name and profile avatar (uploaded via Cloudinary).
  - Change password (requires current password; hidden/optional for Google-only accounts).
  - View connected Google OAuth status and subscription summary.
  - Provide explicit account deletion flow with typed confirmation (removes user data and Cloudinary assets).
- **Expected Behaviour:** Saved updates persist immediately and reflect in the top navigation bar across the app.
- **Error & Edge Cases:**
  - Incorrect current password rejects password update with clear error.
  - Account deletion requires re-confirmation and invalidates session immediately.
- **Acceptance Criteria:**
  - Changes persist across reload and logout/login cycles.

---

### 5.23 Admin Dashboard and User Management
- **Description:** Role-restricted management console for platform administrators to monitor real usage and manage users.
- **User Story:** *As an admin, I want to view user accounts, manage account statuses, and monitor real platform metrics.*
- **Functional Requirements:**
  - Accessible strictly to users with `role: 'admin'`.
  - Real-time KPI summary derived from MongoDB: total users, active subscriptions, total projects, AI background removals executed, total successful payments.
  - Paginated user table with search, plan filter, and status filter (`Active` / `Suspended`).
  - Admin actions: suspend/reactivate user, inspect user usage summary, adjust role (with safeguards preventing self-lockout).
- **Expected Behaviour:** Non-admin attempts to visit `/admin` are redirected or shown an access-denied view; API calls return `403`.
- **Error & Edge Cases:**
  - Prevent the last active admin from suspending or demoting themselves.
- **Acceptance Criteria:**
  - All admin metrics are computed from live database queries—zero fake or hardcoded numbers.

---

## 6. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Performance** | Initial dashboard load < 2.5 s; canvas interactions respond within < 100 ms; API endpoints (excluding third-party AI calls) respond in < 500 ms p95. |
| **Security** | HTTPS everywhere; strict CORS allowlist (Vercel origin only); Helmet security headers; rate limiting on auth, upload, and AI routes; server-side input validation; no secrets in frontend bundles. |
| **Scalability** | Stateless Express API on Render allowing horizontal scaling; media served via Cloudinary CDN; indexed MongoDB queries (`userId`, `email`, `updatedAt`). |
| **Reliability** | Graceful error handling for Cloudinary, ClearBackdrop API, and Razorpay outages; idempotent webhook processing; no silent failures. |
| **Accessibility** | WCAG 2.1 AA contrast ratios; full keyboard navigation for dialogs, toolbar, and editor shortcuts; visible focus rings; meaningful `alt` text and ARIA labels. |
| **Compatibility** | Latest two versions of Chrome, Edge, Firefox, and Safari; responsive layouts from `360px` mobile up to `2560px` desktop. |
| **Privacy & Compliance** | Users own their uploaded images; deleting a project/account removes stored media; transparent Terms & Privacy links in footer. |
| **Observability** | Structured server logging (request ID, status code, duration, error stack) excluding sensitive payloads/tokens; health-check endpoint (`GET /api/health`). |

---

## 7. UI/UX & Branding Requirements

### 7.1 Branding Direction
Pixora AI must look and feel like a professionally designed commercial creative SaaS product:
- Premium, minimal, dark-first interface inspired by modern creative tools.
- Violet/purple used intentionally for primary actions, active states, and focus rings—not everywhere.
- Clean typography, disciplined spacing scale (4px/8px grid), crisp 1px borders, subtle micro-transitions (150–200ms).
- Crisp, uniform iconography (e.g., Lucide Icons).
- Fully responsive without breaking the core editing flow.

### 7.2 Color Palette & Design Tokens

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--bg-primary` | `#111114` | Primary app background & editor canvas backdrop |
| `--bg-surface` | `#18181D` | Panels, sidebars, cards, modals |
| `--bg-elevated` | `#222229` | Hover states, dropdowns, active tool pills |
| `--border-subtle` | `#2B2B34` | Hairline dividers, panel borders |
| `--accent-primary` | `#8B5CF6` | Primary CTAs, active tabs, focus rings, sliders |
| `--accent-secondary` | `#A78BFA` | Hover accents, inline links, subtle highlights |
| `--text-primary` | `#F5F5F7` | Headings, primary labels, active icons |
| `--text-secondary` | `#A1A1AA` | Helper text, secondary labels, metadata |
| `--status-success` | `#22C55E` | Saved state, successful payments, active badges |
| `--status-warning` | `#F59E0B` | Quota warnings, transparency flattening notices |
| `--status-error` | `#EF4444` | Validation errors, destructive actions, failures |
| `--bg-light` | `#F5F5F7` | Light-surface contrast preview / marketing light sections |

### 7.3 Typography System
- **Primary UI Font:** `Inter` (weights: `400` Regular, `500` Medium, `600` SemiBold, `700` Bold).
- **Monospace Font:** `JetBrains Mono` (for pixel dimensions, zoom percentage, file sizes, numeric slider values).
- **Scale:**
  - Page Title / H1: `28px–32px` (SemiBold/Bold, tight tracking `-0.02em`)
  - Section Heading / H2: `20px–22px` (SemiBold)
  - Card Title / H3: `15px–16px` (Medium/SemiBold)
  - Body: `14px` (Regular, line-height `1.5`)
  - UI Labels / Controls: `12px–13px` (Medium)
  - Micro / Metadata: `11px` (Medium, uppercase tracking only where helpful)

### 7.4 Branding Deliverables
1. **Pixora AI Logo:** Clean geometric mark evoking framing/layers/aperture paired with crisp `Pixora AI` wordmark.
2. **Logo Variations:** Full horizontal lockup (dark & light backgrounds), icon-only mark, monochrome mark.
3. **Favicon Set:** `favicon.ico`, `16×16`, `32×32`, `180×180` Apple touch icon, SVG icon.
4. **Design Tokens:** Centralized Tailwind theme config mapping exact hex colors, spacing, radii (`6px` controls, `10px` panels, `12px` modals), and shadows.
5. **Component Styling Guidelines:** Consistent specs for buttons (primary, secondary, ghost, danger), inputs, sliders, tooltips, dropdowns, modals, badges, and empty states.

### 7.5 Design Philosophy (Mandatory Guardrails)
Pixora AI must feel genuinely designed and built by an experienced human product design and engineering team.

**Strictly Avoid:**
- Generic AI-generated SaaS templates.
- Excessive gradients or rainbow highlights.
- Unnecessary glowing effects / neon drop shadows.
- Random floating blobs, orbs, or decorative shapes.
- Fake statistics, placeholder testimonials, or fabricated customer counts.
- Generic marketing fluff copy.
- Excessive or distracting animations.
- Decorative elements without functional purpose.

**Principle:** Every single UI component must earn its place through a clear functional purpose. The image editor must feel like a real creative application—never a generic admin dashboard.

---

## 8. Image Editor Workspace Architecture

### 8.1 Layout Blueprint

```text
+------------------------------------------------------------------------------+
| TOP TOOLBAR: Logo | Project Title | Undo Redo | Zoom | Compare | Reset | Export |
+-------+--------------------------------------------------------+-------------+
| LEFT  |                                                        | RIGHT       |
| TOOLS |                                                        | PROPERTIES  |
|       |                 CENTRAL IMAGE CANVAS                   | &           |
| Select|                                                        | ADJUSTMENTS |
| Crop  |              (checkerboard when transparent)           | PANEL       |
| Rotate|                                                        |             |
| Flip  |           [Original / Edited Split Handle]             | Contextual  |
| Adjust|                                                        | controls    |
| Filter|                                                        | for active  |
| BG RM |                                                        | tool        |
| Resize|                                                        |             |
| Compr.|                                                        | Dimensions  |
| Conv. |                                                        | & File Info |
+-------+--------------------------------------------------------+-------------+
```

### 8.2 Workspace Zones
1. **Top Toolbar (`52px` height):**
   - Left: Compact Pixora AI icon (back to dashboard), editable project title, save status dot (`Saved` / `Saving...`).
   - Center: Undo, Redo, Zoom out / percentage / Zoom in / Fit, Before/After Compare toggle.
   - Right: Reset All button (with confirmation if edits exist) and primary **Export** button (`#8B5CF6`).
2. **Left Toolbar (`64px` icon rail):**
   - Vertical list of tool icons with tooltips and active violet pill indicator: Crop & Rotate, Flip, Adjust (Brightness/Contrast/Saturation), Filters, AI Background Remover, Resize, Compress, Convert.
3. **Central Image Canvas (`flex-1`, `#111114` backdrop):**
   - Centers the active image with comfortable padding.
   - Renders subtle dark transparency checkerboard when background is removed.
   - Supports pan when zoomed, interactive crop handles in crop mode, and keyboard shortcuts.
4. **Right Properties & Adjustments Panel (`300px` width, collapsible on smaller screens):**
   - Context-sensitive controls matching the selected left tool (e.g., sliders in Adjust, presets in Filters, ratio buttons in Crop, target format in Convert).
   - Bottom pinned metadata strip displaying current dimensions (`W × H`), format, and file size.

### 8.3 Preview, Comparison & System States
- **Original vs. Edited Preview:** Hold-to-peek ("Show Original") button in top bar for instant full-frame comparison.
- **Before/After Comparison:** Toggleable split-view slider dividing the canvas vertically between Original (left) and Edited (right).
- **Loading & Processing States:**
  - Upload progress bar with percentage inside canvas.
  - AI Background Removal overlay with subtle progress label ("Removing background..."), keeping the image visible underneath and disabling conflicting tools.
- **Empty State:** Clean centered drop zone with supported format note (`JPG, PNG, WEBP`) and "Upload Image" primary button. No clutter.
- **Error State:** Actionable inline banner inside the workspace (e.g., "Could not remove background. Your original image is safe.") with a Retry button.

---

## 9. Application Pages & Route Specifications

| Page | Route | Access | Core Requirements |
| :--- | :--- | :--- | :--- |
| **Landing Page** | `/` | Public | Clear value proposition, tagline (*Edit. Enhance. Create.*), focused editor preview, core features overview, pricing summary, honest copy (zero fake stats), Login/Get Started CTAs. |
| **Login Page** | `/login` | Public | Email/password form, Google OAuth button, link to Forgot Password and Registration, inline error feedback. |
| **Registration Page** | `/register` | Public | Name, email, password form with strength hint, Google OAuth button, Terms link, validation states. |
| **Forgot Password** | `/forgot-password` | Public | Email submission form, generic success confirmation message, reset-token landing state (`/reset-password`). |
| **Dashboard** | `/dashboard` | Auth | Quick-launch tool cards, drag-and-drop upload CTA, recent projects grid, real quota/usage summary. |
| **Image Editor** | `/editor` & `/editor/:projectId` | Auth | Full creative workspace described in Section 8 with save, undo/redo, compare, and export. |
| **Background Remover** | `/tools/background-remover` | Auth | Focused drag-and-drop ClearBackdrop AI workflow, transparent/solid background preview, PNG download, quota indicator. |
| **Image Resize** | `/tools/resize` | Auth | Upload/select image, width/height inputs, aspect lock, social presets, Cloudinary resize & download. |
| **Image Compressor** | `/tools/compress` | Auth | Upload/select image, quality slider/presets, real before/after byte savings, preview & download. |
| **Format Converter** | `/tools/convert` | Auth | Upload/select image, source-to-target format selector (`JPG`/`PNG`/`WEBP`), transparency warning, download. |
| **Pricing Page** | `/pricing` | Public/Auth | Clear comparison of Free, Pro, and Business tiers, Razorpay checkout trigger for upgrades, Test Mode notice when applicable. |
| **Payment Success** | `/payment-success` | Auth | Confirmation badge (`#22C55E`), order ID, activated plan details, CTAs to Dashboard or Editor. |
| **Payment Failure** | `/payment-failure` | Auth | Clear failure status, reason summary (if available), Retry Payment button, support reference. |
| **Profile Settings** | `/settings` | Auth | Update name/avatar, change password, view Google OAuth link, subscription summary, delete account flow. |
| **Project History** | `/history` | Auth | Paginated, searchable, filterable project list with reopen, download, rename, and delete actions. |
| **Admin Dashboard** | `/admin` | Admin | Live platform metrics from MongoDB, paginated user table, search/filter, suspend/reactivate user actions. |
| **404 Page** | `*` | Public | Minimal, on-brand "Page not found" view with navigation back to Landing or Dashboard. |

---

## 10. Monetization & Subscription Architecture

| Feature / Quota | Free Plan | Pro Plan | Business Plan |
| :--- | :--- | :--- | :--- |
| **Max Upload Size** | 10 MB | 25 MB | 50 MB |
| **AI Background Removals** | 5 / month | 100 / month | 500 / month |
| **Core Editing (Crop, Adjust, Filters)** | Unlimited | Unlimited | Unlimited |
| **Resize / Compress / Convert** | Standard | Unlimited | Unlimited |
| **Saved Projects** | Up to 15 | Unlimited | Unlimited |
| **Priority Processing** | Standard | Priority | Priority |
| **Billing (Razorpay Test Mode)** | ₹0 | Configured in backend | Configured in backend |

*Note: Exact commercial pricing amounts are configured on the backend environment/database to remain the single source of truth during Razorpay order creation.*

---

## 11. Risks, Mitigations & Constraints

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| ClearBackdrop API downtime or slow response | Blocks AI background removal | Graceful timeouts, clear error state, retry option, never deduct quota on failure. |
| Cloudinary bandwidth/storage overages | Higher infra cost | Enforce file size & project limits by plan; delete assets when projects are deleted. |
| Forged payment confirmation requests | Unauthorized plan upgrades | Mandatory server-side HMAC-SHA256 verification and idempotent Razorpay webhooks. |
| Large image canvas sluggishness on mobile | Poor UX | Preview optimized Cloudinary display size on canvas; apply full-resolution transform on export. |
| Free-tier cold starts on Render backend | Initial API latency | Display clean loading skeletons and keep `/api/health` lightweight. |

---

## 12. Release Phases & Out of Scope

### 12.1 Recommended Implementation Phases
1. **Phase 1 — Foundation & Auth:** Repo scaffolding, Tailwind design tokens, MongoDB Atlas schemas, JWT + Google OAuth, Cloudinary signed upload setup.
2. **Phase 2 — Core Workspace & Tools:** Dashboard, drag-and-drop upload, Image Editor workspace (crop, rotate, flip, zoom, adjust, filters, undo/redo, compare, export).
3. **Phase 3 — AI & Utility Tools:** ClearBackdrop API integration, dedicated Resize, Compress, and Format Converter pages, Project History.
4. **Phase 4 — Monetization & Admin:** Pricing page, Razorpay Test Mode checkout & webhooks, Profile Settings, Admin Dashboard.
5. **Phase 5 — Polish & Deployment:** Responsive QA, accessibility audit, Vercel frontend & Render backend deployment, end-to-end verification.

### 12.2 Out of Scope (v1.0)
- Multi-layer PSD-style compositing and text/sticker overlays.
- Real-time collaborative multi-user editing.
- Video editing or animated GIF frame editing.
- Native iOS/Android mobile apps (responsive web only in v1.0).
- Live-mode Razorpay payouts (Test Mode only for v1.0).
- Public REST API for third-party developers.
