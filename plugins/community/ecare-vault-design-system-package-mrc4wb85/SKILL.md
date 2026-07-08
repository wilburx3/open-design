# eCare Vault — Design System Package

*Connect. Collaborate. Care.*

Welcome to the eCare Vault Design System Package. This system provides a unified, highly consistent design language, token structure, and component layout library for eCare Vault. It is compiled directly from the eCare Vault Style Guide.

---

## Product Overview
eCare Vault is a secure, cloud-based clinical-grade cross-system collaboration platform designed to dismantle care coordination silos. Operating primarily across web and presentation surfaces, eCare Vault unites multi-system practitioners (including nurses, speech therapists, educators, psychologists, and legal guardians) within a single secure workspace. 

The platform’s core capabilities include:
- **HIPAA- & FERPA-Secure Communication Feeds:** Real-time chat channels built to protect private patient data.
- **Multidisciplinary Team Alignment:** Instant mapping of patient-focused milestones, intervention tasks, and stakeholder alignment indicators.
- **Roster & Care Coordination Management:** Simplified interfaces for tracking multiple client directories.

---

## Source Context
This design package is compiled from our repository and source evidence:
- **Brand Style Guide Origin:** assets/eCare_Vault_Style_Guide.pptx (Uploaded PowerPoint Style Guide)
- **Primary Web Presence:** https://ecarevault.com/
- **Source Evidence File:** context/source-context.md

---

## Package Contents
This workspace acts as a self-contained, distributable design system package:

- DESIGN.md — Authoritative rules, design principles, components, motion variables, and layout anti-patterns.
- colors_and_type.css — Standard CSS custom properties defining colors, typography, spacing, border-radius, shadows, and interactive motion variables.
- brand.json — Structured JSON schema defining raw colors, type, voice/tone, layout postures, and brand assets for programmatic ingestion.
- guide.md — Fully expanded programmatic and human-readable style guide.
- SKILL.md — Agent-invocable guidelines containing context, workflows, and token specifics.
- preview/ — Interactive visual testing cards showcasing system compliance.
- ui_kits/app — Live clinical applied user interface modeling patient workspace, live HIPAA chat feeds, role view toggles, and care stats.

---

## Preserved Assets
- **Typography Assets:** Display headings utilize `Georgia` (Standard Web-safe Serif). Body and interactive control typography utilize `Calibri` (Standard Web-safe Sans-Serif). Fallbacks are explicitly configured in colors_and_type.css.
- **Primary Color Tokens:** Exact PowerPoint extracted hex codes mapped to CSS variables and calculated OKLch tokens (retained programmatically inside brand.json and guide.md).
- **Layout Specs:** Conserved 8px spacing baseline grid scale, 8px border-radius parameters, and 2px top container card accent borders.
- **Source-Backed Elements:** Assets under assets/ are preserved as clinical design system requirements.

---

## Preview Cards
Every generated preview card under the preview/ directory is designed to test and showcase specific sections of the style guide:

- preview/colors-primary.html — Showcases primary color swatches (eCare Orange, eCare Navy, Deep Navy background, Brand Blue links).
- preview/colors-secondary.html — Displays secondary/status colors (Bright Blue, Light Blue, Teal success, Warm Orange alert).
- preview/typography-specimens.html — Visualizes typographic header scales (Georgia) and body scales (Calibri).
- preview/spacing-tokens.html — Visualizes the strict 8px baseline grid layout padding blocks.
- preview/shadows.html — Illustrates standard elevation depths and accent borders.
- preview/components-buttons.html — Highlights interactive button states (primary, success, danger, warning) in light and dark mode toggles.

---

## ui_kits/app
- **Applied App Space:** Located under ui_kits/app/index.html.
- **Concept:** Patient-centered coordination panel showcasing real-time caregiver-to-guardian HIPAA-secure messaging, interactive view switching (Caregiver/Admin), active rosters, and dynamic care goal progress states. See ui_kits/app/README.md for full implementation details.

---

## Reuse Workflow
To consume, reuse, review, inspect, or copy this design system inside an external web application or frontend component library:

### 1. Import CSS Custom Properties
Include the main stylesheet within your document’s head to load tokens:
```html
<link rel="stylesheet" href="colors_and_type.css">
```

### 2. Apply Brand Custom Properties
Map core variables directly to your markup or layout components:
```css
.coordination-card {
  background-color: var(--brand-color-bg-container);
  border: var(--brand-line-width) solid var(--brand-color-border-secondary);
  border-radius: var(--brand-border-radius);
  font-family: var(--brand-font-family); /* Calibri */
  color: var(--brand-color-text);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.04);
}
.coordination-card-title {
  font-family: var(--brand-font-family-display); /* Georgia */
  color: var(--brand-color-primary); /* eCare Navy */
}
```

### 3. Support Theme/Dark Mode Toggle
Apply the `.dark` class to any parent element or the root `<html>` tag to dynamically switch to Deep Navy style mode:
```html
<div class="coordination-card dark">
  <h2 class="coordination-card-title">Secured Dashboard</h2>
</div>
```

## Provenance

Formalized by Open Design from candidate f88245ff-52af-4e17-8b2d-102359b6c36b.
