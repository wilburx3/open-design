---
name: "eCare Vault Design System Agent Skill"
description: "Authoritative design guidelines and components for eCare Vault branding tasks"
user-invocable: true
---

# eCare Vault Design System Agent Skill

This skill provides an intelligent coding or design agent with all the necessary guidelines, design patterns, CSS variables, and branding elements to build eCare Vault brand-compliant pages, presentations, and applications.

## What is Inside
- **Canonical Design Guidelines:** Expressed in `DESIGN.md` and `guide.md`.
- **CSS Token Manifest:** Located in `colors_and_type.css` with dark mode support.
- **Preview Specimens:** Interactive specimens located in `preview/` for color, typography, spacing, shadows, and button components.
- **Applied App UI Kit:** Located in `ui_kits/app/` showcasing split-screen and collaboration-driven dashboards using React/Babel and Tailwind-compatible utility classes.
- **Templates & Decks:** Section-based layouts, standard footers, and presentation frameworks in `system/artifacts/`.

## Source Context
- **Source URL:** https://ecarevault.com/
- **Brand Guide Origin:** `eCare_Vault_Style_Guide.pptx` (uploaded Brand Style Guide).
- **Core Messaging:** "Connect. Collaborate. Care." and "The cross-system collaboration layer to support the populations you serve. All in real time."

## When to Use This Skill
- Building marketing pages, pricing pages, and forms for eCare Vault.
- Designing eCare Vault PowerPoint slides or internal presentation decks.
- Developing medical/collaboration software prototypes utilizing the eCare Vault branding.
- Auditing existing interfaces for color, typography, radius, and padding compliance.

## How to Use
1. **Apply the Color Tokens:** Ensure all layouts bind to `:root` CSS custom properties from `colors_and_type.css`.
2. **Typography Contracts:** Render titles/headers in `Georgia, serif` and all lists/labels/body text in `Calibri, Arial, sans-serif`.
3. **Card Layout Structure:** Place main content in boxes styled with `--brand-color-bg-layout` (`#F4F6F9`), `--brand-border-radius` (`8px`), and a top accent bar utilizing primary or accent color variables.
4. **Theme Toggling:** Ensure dark mode maps perfectly by applying the `.dark` class to target panels or parent nodes.

## Design System Highlights
- **Primary Accent:** eCare Orange (`#FF6E0B` / `oklch(70.6%, 0.197, 45.6)`)
- **Primary Brand:** eCare Navy (`#073F82` / `oklch(37.7%, 0.125, 256.8)`)
- **Deep Navy Backgrounds:** `#032154` (`oklch(26.4%, 0.100, 260.1)`)
- **Baseline Spacing:** Strict 8px baseline grid multiplier (`--brand-size-xs` is 8px, `--brand-size` is 16px, etc.)
- **Card Radius:** Consistent 8px corners (`--brand-border-radius`)
- **Accent Bars:** 0.04" to 0.06" height color borders on top of active card widgets.
