<div align="center">

# SAFE-FLOOD (SAVE-FLOOD)

**Mobile-first offline-resilient flood response web app for Bang Phlat District, Bangkok — featuring Online/Offline OLED Crisis mode switching, a 13-chapter searchable survival manual, simulated Mesh Radio chat, live GPS/weather telemetry, and a Morse SOS beacon.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2DD4BF?style=flat-square&logo=github&logoColor=white)](https://zhermos.github.io/SAVE-FLOOD/)
[![HTML5](https://img.shields.io/badge/HTML5-Mobile_First_SPA-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Offline Manual](https://img.shields.io/badge/Survival_Manual-13_Chapters-F59E0B?style=flat-square)](#13-chapter-offline-survival-manual)

<p>
  <a href="https://zhermos.github.io/SAVE-FLOOD/">Live Demo</a> &middot;
  <a href="#overview">Overview</a> &middot;
  <a href="#architecture">Architecture</a> &middot;
  <a href="#quick-start">Quick Start</a> &middot;
  <a href="#deployment">Deployment</a> &middot;
  <a href="#testing">Testing</a> &middot;
  <a href="#limitations">Limitations</a> &middot;
  <a href="#references">References</a>
</p>

</div>

> [!IMPORTANT]
> **Disaster-Preparedness Simulation Prototype (Bang Phlat District, Bangkok / เขตบางพลัด).**
> The Peer-to-Peer **Mesh Chat** and satellite/radio handshake transitions are client-side simulations demonstrating decentralized **MANET** disaster-communication concepts. For real zero-infrastructure emergencies, install dedicated native mesh apps such as **Briar** or **Bridgefy** in advance.

---

## Overview

**SAFE-FLOOD** (hosted under repository `SAVE-FLOOD`) is a mobile-first Thai flood-response single-page application built for residents of **Bang Phlat District, Bangkok**. It demonstrates continuous emergency usability across two operating modes—an **Online Telemetry Mode** (live weather, water-level dashboard, and GPS evacuation distance tracking) and an **Offline Crisis Mode** (high-contrast yellow/black OLED battery-saving UI with adaptive bottom navigation, a **13-chapter local survival manual** powered by a Thai/English synonym router, simulated **Neighborhood Mesh Radio**, and an **International Morse SOS Beacon**).

> **Live Demo:** [https://zhermos.github.io/SAVE-FLOOD/](https://zhermos.github.io/SAVE-FLOOD/)

### Key Features

- **Online / Offline Network Mode Switcher (800 ms Handshake):** Simulates switching between Grid Connect (orange/blue theme displaying weather and water-level cards) and Crisis Disconnect (high-contrast yellow/black OLED battery-saving theme).
- **Adaptive Bottom Navigation:** Hides the bottom bar in Online mode so users focus on live dashboard telemetry, and surfaces quick thumb-friendly navigation (`view-dashboard`, `view-chat`) in Offline Crisis mode.
- **Unified Command Chat Center:** Merges the **Offline Survival Manual Search** and simulated **Mesh Radio Feed** into a single mobile screen with one-thumb category shortcuts and pinned messages (`pinMeshMessage`).
- **13-Chapter Offline Survival Manual (`chatbotDatabase`):** Practical Thai emergency protocols with a synonym/partial-keyword router (`matchesKeywords`) accepting Thai phrases, English terms (e.g., `cpr`, `breaker`, `gas`), and fallback suggestions.
- **Live GPS & WMO Weather Telemetry:** Uses browser Geolocation with Haversine distance calculation (`getHaversineDistance`) and fetches live weather conditions decoded via `getWMOWeatherDescription`.
- **International Morse SOS Beacon:** One-tap full-screen strobe and simulated LED torch pulse transmitting `· · · — — — · · ·` (S-O-S) via `playMorsePattern()`, cancellable by tapping anywhere or pressing `Escape`.

---

## Table of Contents

- [Overview](#overview)
  - [Key Features](#key-features)
- [Architecture](#architecture)
  - [13-Chapter Offline Survival Manual](#13-chapter-offline-survival-manual)
  - [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Deployment](#deployment)
- [Testing](#testing)
- [Security & Privacy Notes](#security--privacy-notes)
- [Limitations](#limitations)
- [References](#references)
- [Author](#author)

---

## Architecture

```mermaid
flowchart LR
    A["Online / Offline Toggle (800 ms Handshake)"] --> B["view-dashboard (Telemetry, GPS Haversine, Weather)"]
    A --> C["view-chat (Unified Command Chat Center)"]
    B --> D["SOS Morse Beacon (Screen Strobe + Flash Sim)"]
    C --> E["Synonym & Keyword Router (matchesKeywords)"]
    E --> F["13-Chapter Local Manual (chatbotDatabase)"]
    C --> G["Simulated Mesh Radio Feed (escapeHTML + Pin)"]
```

### 13-Chapter Offline Survival Manual

| Category | Module Keys (`chatbotDatabase`) | Chapters |
| :--- | :--- | :---: |
| First Aid | `first-aid-shock`, `first-aid-wounds`, `first-aid-bites`, `first-aid-cpr` | `4` |
| Evacuation | `evac-swiftwater`, `evac-bag`, `evac-center` | `3` |
| Electrical & Gas Safety | `safety-breaker`, `safety-gas` | `2` |
| Living & Sanitation | `living-water`, `living-waste` | `2` |
| Emergency Contacts | `contacts-national`, `contacts-local` | `2` |
| **Total** | **Locally embedded in `app.js`** | **`13`** |

### Project Structure

```text
.
├── index.html          # Mobile-first layout (view-dashboard, view-chat, SOS overlay, mode toggle)
├── app.js              # 13-chapter manual, synonym router, GPS/Haversine, WMO weather, SOS Morse, Mesh sim
├── styles.css          # Theme transitions (Online vs. Offline OLED), glow cards & responsive rules
└── README.md
```

---

## Quick Start

### Prerequisites

- Modern web browser (desktop DevTools mobile viewport e.g. `390×844` or mobile browser recommended)
- Local HTTP server or HTTPS origin (required by browsers for the **Geolocation API**)

### Run Locally

```bash
git clone https://github.com/Zhermos/SAVE-FLOOD.git
cd SAVE-FLOOD
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

---

## Deployment

- **GitHub Pages *(active)*:** Deployed directly from `main` with zero build step — live at [https://zhermos.github.io/SAVE-FLOOD/](https://zhermos.github.io/SAVE-FLOOD/).
- **Vercel / Netlify / Cloudflare Pages:** Connect the repository with no build command and publish root `.`.
- **True Offline PWA Upgrade Path:** To support cold launches with zero internet signal, self-host Tailwind CSS / Font Awesome assets and add a **Web App Manifest** plus a **Service Worker** caching `index.html`, `styles.css`, and `app.js`.

---

## Testing

No automated test runner is configured in this repository. Run this mobile-first QA checklist after edits:

| Check | Expected Result |
| :--- | :--- |
| Online ↔ Offline toggle | Plays 800 ms handshake, switches palette to OLED Crisis theme, and reveals adaptive bottom navigation |
| Synonym manual search | Queries such as `cpr`, `เบรกเกอร์`, `งู`, `แก๊ส`, and `power` resolve to the matching chapters across all 13 entries |
| Mesh Chat & XSS safety | Sending messages appends safely via `escapeHTML()` and allows message pinning (`pinMeshMessage`) |
| SOS Morse Beacon | Triggers `· · · — — — · · ·` strobe cleanly and exits immediately on tap or `Escape` key |
| GPS & Weather handling | Gracefully handles granted and denied Geolocation permissions and updates Haversine distances |

---

## Security & Privacy Notes

- **HTML Escaping:** User-entered Mesh Chat strings pass through `escapeHTML()` before DOM insertion to mitigate XSS injection.
- **Location Privacy:** GPS coordinates retrieved via `startGPSTracking()` are used client-side for Haversine distance computation and weather fetches.

---

## Limitations

1. **Simulated Mesh Networking:** Web browsers cannot natively create Bluetooth/Wi-Fi peer-to-peer MANET meshes; Mesh Chat is an interactive UI simulation.
2. **CDN Assets Without Service Worker:** Although the 13-chapter manual database is stored directly in `app.js`, external CDN styling (`tailwindcss`, `font-awesome`, Google Fonts) is loaded over the network unless cached or self-hosted.
3. **Device Torch Hardware Access:** Full LED camera flash pulsing is simulated visually on-screen due to standard mobile browser API limitations.

---

## References

1. ITU-R M.1677-1. *International Morse Code* (`SOS`: `· · · — — — · · ·`).
2. World Meteorological Organization (WMO). *Weather Interpretation Codes (WW).*
3. [Briar](https://briarproject.org/) & [Bridgefy](https://bridgefy.me/) — real-world Bluetooth/Wi-Fi mesh messaging applications for disaster scenarios.
4. Department of Disaster Prevention and Mitigation (DDPM), Thailand — Emergency Hotline `1784`.

---

## Author

**Zhermos** — [github.com/Zhermos](https://github.com/Zhermos)
