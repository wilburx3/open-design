# eCare Vault — Applied UI Kit App

This directory contains a live, responsive, applied healthcare-collaboration dashboard simulating the eCare Vault patient-centered experience.

## Source
This UI kit represents the core cross-system collaboration capabilities of eCare Vault based on the official PowerPoint Style Guide (`eCare_Vault_Style_Guide.pptx`) and active web portal properties. It serves as a programmatic model of how to align patient rosters, care team messaging feeds, and milestone metrics inside a secure, compliant visual environment.

## Structure
The applied interface is split between a core shell and reusable component modular blocks:
- `ui_kits/app/index.html` — Fully functional, interactive HTML5 interface styled via Tailwind CSS utility wrappers and integrated directly with relative design tokens from `../../colors_and_type.css`.
- `ui_kits/app/components/` — Sub-directory reserved for modular React JSX or HTML structures.
  - `ui_kits/app/components/App.jsx` — Core container wrapper coordinating global caregiver/admin roles.
  - `ui_kits/app/components/Sidebar.jsx` — Multi-system case roster panel showcasing active patients and status badges.
  - `ui_kits/app/components/ChatArea.jsx` — Secure, HIPAA-compliant real-time thread panel.
  - `ui_kits/app/components/MessageBubble.jsx` — Stylized, state-dependent speech bubbles distinguishing caregiver and guardian logs.
  - `ui_kits/app/components/InputBar.jsx` — Compact typing input with strict secure alignment validations.

## Usage
To copy, compose, use, import, create, or build with this clinical dashboard inside other patient care management projects:

1. **Include relative custom properties:**
   Make sure the parent document references the master stylesheet:
   ```html
   <link rel="stylesheet" href="../../colors_and_type.css">
   ```

2. **Mount interactive states:**
   Use the DOM manipulation templates within `index.html`'s `<script>` block to copy and compose dynamic actions:
   - Run `toggleRole('admin' | 'caregiver')` to instantly update header metrics, status labels, and context layouts.
   - Run `sendChatMessage()` to create secure conversation balloons into the chat feed container.

## Design Notes
- **Color Mappings:** The interface directly binds to the primary and secondary PPTX color codes:
  - Main Accent Headers: `#073F82` (`bg-ecareNavy`)
  - Accent Actions: `#FF6E0B` (`bg-ecareOrange`)
  - Status Indicators: `#19B29F` (Teal)
- **Typographic Layouts:** Uses Georgia (`font-display`) for page/section headers and Calibri (`font-body`) for tables, lists, text inputs, and badges based on slide guide principles.
- **Borders & Corners:** Elements use a strict 8px standard corner radius and 2px top container card accent borders.
