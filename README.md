# 🩺 SmartGlycoAI — Project Portal & Documentation

<p align="center">
  <a href="https://smartglycoai.vercel.app/">
    <img src="https://img.shields.io/badge/Live%20Portal-smartglycoai.vercel.app-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Portal">
  </a>
  <a href="https://github.com/asoeiropt/IPM-6-APP">
    <img src="https://img.shields.io/badge/Mobile%20App-Flutter%20%2F%20Dart-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter App Repo">
  </a>
  <img src="https://img.shields.io/badge/Progress-100%25%20Completed-0D9488?style=for-the-badge" alt="100% Completed">
  <img src="https://img.shields.io/badge/UI-Tailwind%20CSS%20%7C%20Bento%20UI-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
  <a href="./LICENSE.md">
    <img src="https://img.shields.io/badge/License-Proprietary%20Academic%20Evaluation-b91c1c?style=for-the-badge" alt="License">
  </a>
</p>

Official project portal and interactive documentation for **SmartGlycoAI**, an AI-assisted Type 1 Diabetes (T1D) decision-support and telemonitoring platform developed for the **Human-Computer Interaction (Interação Pessoa-Máquina — IPM 2026/2027)** course at **NOVA School of Science and Technology (NOVA FCT)**.

🔗 **Live Portal:** [smartglycoai.vercel.app](https://smartglycoai.vercel.app/)  
📱 **Application Repository:** [github.com/asoeiropt/IPM-6-APP](https://github.com/asoeiropt/IPM-6-APP)  
⬇️ **Latest Android APK (v2.0):** [app-release.apk](https://github.com/asoeiropt/IPM-6-APP/releases/download/v2.0/app-release.apk)

---

## 🚀 About SmartGlycoAI

Managing Type 1 Diabetes requires constant mental math to balance carbohydrate intake, physical activity, glucose trends, and insulin dosing. **SmartGlycoAI** reduces this daily cognitive burden across two dedicated interfaces (**Patient App** & **SmartGlyco Pro Clinician Console**):

- **AI Computer Vision Food Scanner & Manual Entry** — Meal recognition and carbohydrate estimation from a plate photo, complemented by a fast manual bolus calculator with barcode scanning, contextual tags (Post-Workout / Sick / Stress), and high-dose safety warnings (≥ 15 U).
- **CGM Biometric Integration & Predictive Alerts** — Real-time glucose curves, Insulin on Board (IOB) tracking, and proactive hypoglycemia alerts with one-tap fast-carb correction logging.
- **Care Hub, Editable Diary & Real-Time SOS** — Editable meal/correction history, centralized appointment scheduling, real-time patient-clinician chat, and a guarded SOS emergency alert workflow synced via Firestore.
- **Clinical Console (*SmartGlyco Pro*)** — Responsive desktop/web and mobile dashboard for endocrinologists featuring SOS triage, AGP/CGM analytics (24h/7d/30d, TIR, GMI, CV%), therapeutic parameter adjustments (I:C ratio, ISF, target, basal), and clinical notes.
- **Accessibility First** — Instant **PT / EN** switching and a global **High-Contrast Mode** designed for users experiencing visual fatigue or diabetic retinopathy.

This repository hosts the **complete web portal** documenting all **6 stages** of the Human-Centered Design lifecycle, from initial research and paper prototyping to heuristic evaluation, post-evaluation fixes, and final presentation materials.

---

## ✨ Portal Highlights & UX Engineering

Built with a **Bento UI** and **Glassmorphism** aesthetic focused on evaluator usability, the portal includes:

- **🎬 Language-Aware Product Showreel (`index.html`):** Compact video trigger opening a lightbox player that dynamically switches between the **English** (`v1.0-media-eng`) and **Portuguese** (`v1.0-media`) showreels based on the active portal language.
- **🌐 Bilingual Interface (`EN` / `PT-PT`):** Header language dropdown combining a tailored European Portuguese (`PT-PT`) UI translation map with automatic page translation.
- **🌗 System / Light / Dark Theme Switcher:** Dropdown selector supporting OS preference auto-detection (`System`) plus explicit `Light` and `Dark` modes persisted in `localStorage`.
- **📱 Dual-Mode Prototype Access (`stage4.html`):** Side-by-side **Live Embedded Flutter Web Emulator** (inside a realistic CSS smartphone frame) and **Native Android APK (v2.0)** access via a scannable QR Code modal and direct GitHub Release link.
- **🔍 Interactive Heuristic Evaluation Dashboard (`stage5.html`):** Filterable table of the 17 usability issues identified in Group 7's *Domus Room* prototype with severity filters, Nielsen heuristic dropdown, live search, violation distribution chart, and annotated screenshot lightbox.
- **✅ Post-Evaluation Results & Final Presentation (`stage6.html`):** Structured **P1–P6** post-evaluation fixes matrix, clinical design justifications, live demo walkthrough script, and complete download archive for Stage 6 and both Stage 5 reports (created & received).
- **🪄 Session-Aware "Magic Move" Splash Screen & Mini Preloader:** Hero-to-header logo animation on first visit (`sessionStorage`), paired with a lightweight preloader for inner navigation.
- **🎨 Micro-Interactions & Utilities:** Cursor-tracking Bento spotlight glow, 3D perspective card tilt, AOS scroll animations, keyboard-navigable image lightbox (`←`, `→`, `ESC`), searchable Medical/HCI glossary (`glossary.html`), one-click copyable commands, automated *Previous / Next Stage* navigation, and a unified footer with live GitHub REST API *"Last Updated"* tracking.

---

## 📈 Project Milestones (100% Completed)

| Phase | Stage | Deliverable | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1** | **Stage 1** | Project Proposal, Cognitive Load Analysis & Market Competition | ✅ Completed |
| **Phase 1** | **Stage 2** | User & Task Analysis (Interviews, Personas, Tasks, Scenarios & User Journey Map) | ✅ Completed |
| **Phase 1** | **Stage 3** | 1st Prototype (7 Sketches, 11 Paper Mock-up Photos, 3 Storyboards & Pilot Observations) | ✅ Completed |
| **Phase 2** | **Stage 4** | Functional Computational Prototype (Flutter Web Embed, APK v2.0 & Wizard of Oz Setup) | ✅ Completed |
| **Phase 2** | **Stage 5** | Heuristic Evaluation of *Domus Room* (Group 7) — 17 Issues & Interactive Report | ✅ Completed |
| **Phase 2** | **Stage 6** | Evaluation Results (P1–P6 Fixes), Design Justifications & Final Presentation | ✅ Completed |

---

## 🔑 Prototype Demo Accounts

To test the embedded Web emulator (`stage4.html`) or the Android APK (`v2.0`), use password **`1234`** for all demo profiles:

| Role | Profile | E-mail / Username | Password |
| :--- | :--- | :--- | :---: |
| **Patient** | João Antunes | `joao@smartglyco.pt` (or `joao`) | `1234` |
| **Patient** | Maria Silva | `maria@smartglyco.pt` (or `maria`) | `1234` |
| **Endocrinologist** | Dr. Joana Sílvia (*SmartGlyco Pro*) | `joana@smartglyco.pt` (or `medica`) | `1234` |

---

## 📂 Repository Structure

```text
smartglycoai_website/
├── index.html          # Main Project Portal dashboard, Showreel modal & 100% milestone tracker
├── stage1.html         # Stage 1: Project Proposal, cognitive load comparison & market analysis
├── stage2.html         # Stage 2: Interviews, personas, task analysis, scenarios & journey map
├── stage3.html         # Stage 3: 7 initial sketches, 11 paper prototype photos, storyboards & findings
├── stage4.html         # Stage 4: Functional Prototype (Flutter Web iframe, APK v2.0 QR & Wizard of Oz)
├── stage5.html         # Stage 5: Interactive Heuristic Evaluation report (Domus Room — Group 7)
├── stage6.html         # Stage 6: Post-evaluation fixes (P1–P6), design justifications & demo guide
├── ui-ux.html          # HCI Theory (HTA, Norman's Principles & Gulfs, Nielsen, A11y & AI Simulator)
├── app.html            # Cross-platform tech stack, Abowd & Beale cycle & version galleries
├── glossary.html       # Searchable & filterable Medical and HCI terminology glossary
├── developers.html     # Team profiles, roles & Assignment 1 deliverables
├── 404.html            # Custom Bento UI fallback error page
├── main.js             # Global logic (Theme, EN/PT-PT, Showreel, Lightbox, Stage 5 table, Footer, GitHub API)
├── LICENSE.md          # Proprietary Academic Evaluation License & Clinical Disclaimer
├── vercel.json         # Vercel hosting and routing configuration
├── .gitignore          # Ignores local heavy media assets (video/ hosted on GitHub Releases)
├── web/                # Compiled Flutter Web prototype embedded in stage4.html
├── docs/               # Submitted PDF reports (Stages 1–6, Stage 5 received report & Assignment 1)
└── img/                # Branding assets, app version screenshots, Stage 3 & Stage 5 figures
```

---

## 💻 Running Locally

Because `stage4.html` embeds a compiled **Flutter Web** application via an `<iframe>`, opening the HTML files directly from disk (`file:///`) triggers browser **CORS blocks** on Flutter's internal assets (`FontManifest.json`, `manifest.json`). Serve the root directory with a local HTTP server instead:

```bash
# 1. Clone the repository
git clone [https://github.com/asoeiropt/smartglycoai_website.git](https://github.com/asoeiropt/smartglycoai_website.git)
cd smartglycoai_website

# 2. Start a local Python HTTP server
python -m http.server 8000
```

Then open **`http://localhost:8000`** in your browser.

### Updating the Embedded Flutter Web Build
When syncing a new build from [IPM-6-APP](https://github.com/asoeiropt/IPM-6-APP):
1. Run `flutter build web --release` in the Flutter project.
2. In `build/web/index.html`, change `<base href="/">` to **`<base href="./">`** so assets resolve relatively inside `web/`.
3. Replace the `web/` folder in this repository and push to trigger automatic Vercel deployment.

---

## 🛠️ Tech Stack

- **Portal Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+)
- **Visual & Motion Layer:** AOS (Animate On Scroll), CSS Radial Glows, Custom 3D Tilt & Cursor Spotlight
- **Embedded Functional Prototype:** Flutter & Dart (Web build + Android APK v2.0 + Firebase Firestore)
- **Media & Distribution:** Vercel (CI/CD via GitHub) & GitHub Releases (APK and EN/PT Showreel MP4 hosting)
- **Prototyping & Design:** Figma, Hand-drawn Paper Prototypes, Wizard of Oz Methodology

---

## 👥 Team & Academic Context

Developed by **Group 6** for **Interação Pessoa-Máquina (IPM 2026/2027)** at **NOVA School of Science and Technology (NOVA FCT)** — Lab Class P1, supervised by **Prof. Teresa Romão**.

| Member | Student Nº | Core Focus |
| :--- | :---: | :--- |
| **Afonso Lopes Soeiro** | 77314 | Core UI, Alerts & Project Portal |
| **Martim Alcobia Nunes** | 77307 | Camera Scanner & AI Flow |
| **Matteo Philippe Demetri** | 76831 | Clinical Console, Reports & Testing |
| **Rodrigo Teixeira Alves Silva Simões** | 77481 | Diary, Data Persistence & Test Materials |

---

## 📜 License & Medical Disclaimer

Copyright © 2026 **SmartGlycoAI Team (Group 6 — NOVA FCT)**. All Rights Reserved.

This repository is distributed under the **[Proprietary Academic Evaluation License](./LICENSE.md)** strictly for academic grading and evaluation within IPM 2026/2027.

> **⚠️ Clinical Disclaimer:** SmartGlycoAI is strictly an **academic HCI prototype** and is **NOT** a certified medical device (EU MDR / FDA / INFARMED). All glucose values, carbohydrate estimates, insulin calculations, and predictive alerts are simulated and must never be used for real medical diagnosis or insulin dosing.

---

<p align="center">
  <i>&copy; 2026 SmartGlycoAI — Academic Project developed at NOVA FCT.</i>
</p>
