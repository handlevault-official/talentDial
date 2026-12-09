# HandleVault · `talentDial`

![HandleVault talentDial Hero Banner](assets/talentdial.svg)

[![Open Live View on GitHub Pages](https://img.shields.io/badge/Open_Live_View-GitHub_Pages-1d4ed8?style=for-the-badge&logo=github)](https://handlevault-official.github.io/talentDial/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e?style=for-the-badge)](LICENSE)
[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-b45309?style=for-the-badge&logo=ko-fi)](https://ko-fi.com/handlevaultofficial)

> Double-wheel pacing and workflow dial for **Human Resources & Talent Ops** — plan and pace job briefs & sourcing, interview & screening loops, offer & onboarding prep, and new hire start dates from a single local-first interface.

## 🌐 Open Live View

- **Live View (`index.html`):** [https://handlevault-official.github.io/talentDial/](https://handlevault-official.github.io/talentDial/)
- **Favicon (`favicon.svg`):** [https://handlevault-official.github.io/talentDial/favicon.svg](https://handlevault-official.github.io/talentDial/favicon.svg)
- **Icon `152x152`:** [https://handlevault-official.github.io/talentDial/icon-152.png](https://handlevault-official.github.io/talentDial/icon-152.png)
- **Icon `192x192`:** [https://handlevault-official.github.io/talentDial/icon-192.png](https://handlevault-official.github.io/talentDial/icon-192.png)
- **Icon `512x512`:** [https://handlevault-official.github.io/talentDial/icon-512.png](https://handlevault-official.github.io/talentDial/icon-512.png)
- **Web App Manifest (`manifest.json`):** [https://handlevault-official.github.io/talentDial/manifest.json](https://handlevault-official.github.io/talentDial/manifest.json)

> **GitHub Pages:** Deployed via GitHub Actions (**Static HTML** workflow in `.github/workflows/static.yml`) directly from the `main` branch with `.nojekyll` at the root.

---

## Table of Contents

- [How the Double-Wheel Dial Works](#how-the-double-wheel-dial-works)
- [Workflow Modes & Checkpoint Profiles](#workflow-modes--checkpoint-profiles)
- [Key Capabilities](#key-capabilities)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License & Support](#license--support)

---

## How the Double-Wheel Dial Works

1. **Outer Stage Dial** — Drag the outer wheel (or use arrow keys, `-1 Day` / `+1 Day` buttons, or the date input) to shift your target hiring or onboarding milestone date (`15°` per day).
2. **Inner Checkpoint & Buffer Ring** — Displays live calculated checkpoint dates around the dial and lets you drag the inner ring to flex your **Hiring & Notice Buffer** (`-7d` to `+14d`).
3. **Center Tap Hub** — Shows the active talent ops mode, anchor date, and ISO readout; tap the hub to step forward `+1` day.
4. **Copyable Talent & Hiring Brief** — Formats dated checkpoints into a ready-to-paste summary for ATS notes, hiring manager syncs, Slack threads, or onboarding checklists.

---

## Workflow Modes & Checkpoint Profiles

| Mode | Pacing Focus | Computed Checkpoints |
| :--- | :--- | :--- |
| **01 Job Brief & Sourcing** | Role intake, job board posting & candidate pipeline | Role Intake & JD Lock · Job Board & ATS Live · Active Sourcing Wave · Shortlist Target |
| **02 Interview & Screening Loop** | Recruiter screen, technical/case rounds & panel debrief | Recruiter Screen · Hiring Mgr / Case Round · Cross-Functional Panel · Debrief Target |
| **03 Offer & Onboarding Prep** | Comp approval, offer close, background check & IT setup | Comp & Finance Sign-Off · Verbal & Written Offer · Checks & Contract Signed · Pre-Boarding Target |
| **04 Start Date & Ramp** | Pre-Day-1 provisioning, Day-1 orientation & 30-day ramp | Welcome Kit & Access · Day-1 Orientation · Manager & Buddy Sync · Ramp Milestone |

---

## Key Capabilities

- **Zero-Backend, Local-First:** All state, dial positions, buffer offsets, and preferences stay local in your browser (`localStorage` under `handlevault_talentdial_v1`).
- **Self-Contained Static App:** `index.html` runs directly in modern browsers or over GitHub Pages with no Node.js or build step required.
- **PWA & Favicon Ready:** Includes `favicon.svg`, `manifest.json`, and app icons (`152x152`, `192x192`, `512x512`) for clean desktop tab branding and home-screen installation.

---

## Quick Start

### Option 1: Open Live on GitHub Pages
Open [https://handlevault-official.github.io/talentDial/](https://handlevault-official.github.io/talentDial/) in any modern browser and optionally install it via your browser's **Install / Add to Home Screen** option.

### Option 2: Direct Local Browser Open
Clone or download this repository and open `index.html` directly in your browser.

```bash
git clone [https://github.com/handlevault-official/talentDial.git](https://github.com/handlevault-official/talentDial.git)
cd talentDial

Project Structure
talentDial/
├── .github/
│   ├── FUNDING.yml                  # Ko-fi funding configuration (handlevaultofficial)
│   └── workflows/
│       └── static.yml               # GitHub Actions Static HTML deployment workflow
├── assets/
│   └── talentdial.svg               # Hero banner graphic (all-lowercase filename)
├── .gitignore                       # Minimal OS and editor ignore rules
├── .nojekyll                        # Serves static files on GitHub Pages without Jekyll
├── favicon.svg                      # Vector browser tab favicon
├── icon-152.png                     # PWA icon (152x152)
├── icon-192.png                     # PWA icon (192x192)
├── icon-512.png                     # PWA icon (512x512)
├── index.html                       # Self-contained talentDial application
├── LICENSE                          # MIT License
├── manifest.json                    # Web App Manifest configuration
└── README.md                        # Project documentation

Troubleshooting
GitHub Pages shows 404: Confirm Settings → Pages → Build and deployment → Source is set to GitHub Actions and that the Deploy static content to Pages workflow succeeded on the main branch.
Hero banner not showing in README: Confirm the file inside assets/ is named talentdial.svg (all lowercase) and contains valid static SVG markup without <script> or <foreignObject> tags.
License & Support
Copyright & License: © 2026 HandleVault. Released under the MIT License.
Support: Support HandleVault tools on Ko-fi (see also .github/FUNDING.yml).
