<div align="center">
  <img src="docs/prahari-hud-v4.svg" alt="Prahari — SIH 2026 Tactical Geo-Intelligence Banner" width="100%" />

  <h3>Smart Tourist Safety Monitoring &amp; Incident Response System — SIH 2026.</h3>

  <p>
    <img src="https://img.shields.io/badge/SIH%202026-MINISTRY%20OF%20DONER-905831?style=for-the-badge" alt="SIH 2026 Ministry of DoNER" />
    <img src="https://img.shields.io/badge/REACT-19.2-0A0A0A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19.2" />
    <img src="https://img.shields.io/badge/TYPESCRIPT-6.0-1A1A1A?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript 6.0" />
    <img src="https://img.shields.io/badge/VITE-8.2-0A0A0A?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite 8.2" />
    <img src="https://img.shields.io/badge/FRAMER%20MOTION-13.1-905831?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion 13.1" />
  </p>
  <p>
    <img src="https://img.shields.io/badge/SUPABASE-POSTGRESQL%20%2B%20RLS-10B981?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase PostgreSQL + RLS" />
    <img src="https://img.shields.io/badge/GOOGLE%20GEMINI-2.5%20FLASH-1A1A1A?style=for-the-badge&logo=googlegemini&logoColor=4285F4" alt="Google Gemini 2.5 Flash" />
    <img src="https://img.shields.io/badge/LEAFLET%20%2B%20OSRM-GEO--INTELLIGENCE-905831?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet + OSRM" />
  </p>
</div>

---

## Overview

**Prahari (प्रहरी)** is built strictly for **Smart India Hackathon (SIH 2026)** under the **Ministry of Development of North Eastern Region (MDoNER)** problem statement: *"Smart Tourist Safety Monitoring & Incident Response System using AI, Geo-Fencing, and Blockchain-based Digital ID."* Designed with an obsidian-and-bronze dual-perspective interface, it connects **live spatial geo-fencing**, **SHA-256 cryptographic Inner Line Permits (ILP)**, **Gemini 2.5 Flash** risk telemetry, **OSRM safe route planning**, and an **offline `sms:112` emergency beacon** backed by **Supabase PostgreSQL**.

<div align="center">
  <img src="docs/prahari-lifecycle-v2.svg" alt="Prahari End-to-End Safety Lifecycle" width="100%" />
</div>

<br />

<div align="center">
  <img src="docs/prahari-mesh-v2.svg" alt="Prahari Dual-Perspective System Architecture" width="100%" />
</div>

---

## Key Features

| Module | Description |
| :--- | :--- |
| **Editorial Landing & Role Auth** | Animated hero, feature showcase, and dual Tourist/Admin authentication (`Landing.tsx`, `Hero.tsx`, `Features.tsx`, `Login.tsx`, `useAuth.ts`). |
| **Tourist Command Dashboard** | Central traveler hub displaying active **SHA-256 QR permits**, live **Leaflet** map context, and quick-access safety tools (`TouristDashboard.tsx`, `TouristLayout.tsx`). |
| **Live Geo-Fence & SOS** | Real-time GPS tracking against administrative `geo_zones` from Supabase with instant **SOS alert** dispatch to `sos_alerts` (`GeoFencePage.tsx`, `TouristLayout.tsx`). |
| **Blockchain Digital Pass (ILP)** | Tamper-evident `SHA256` permit generation with `react-qr-code` passes, traveler profiles, and instant checkpoint verification (`TouristLayout.tsx`, `TravelerProfilePage.tsx`). |
| **AI Incident Sentinel** | Real-time **Open-Meteo** weather telemetry paired with **Gemini 2.5 Flash** regional risk briefings and hazard advisories (`SentinelPage.tsx`, `gemini.ts`). |
| **Safe Route Planner** | Multi-modal routing via **Nominatim** smart AI geocoding + **OSRM** (`router.project-osrm.org`) with safety scoring and flight/transit fallbacks (`SafeRoutePlannerPage.tsx`). |
| **AI Itinerary Planner** | Destination-aware day-by-day travel schedules with expandable timelines and persistent prep checklists (`ItineraryPlannerPage.tsx`). |
| **Offline Emergency Beacon** | Low-connectivity fallback broadcasting coordinates to `emergencies` and generating `sms:112` distress payloads (`OfflineBeaconPage.tsx`). |
| **Authority Command Center** | Live police & tourism dashboard with **QR Permit Scanner** (`@yudiel/react-qr-scanner`), `geo_zones` management, SOS dispatch queue, and incident logs (`AdminDashboard.tsx`, `IncidentHistoryPage.tsx`). |

---

## SIH 2026 Problem Statement Alignment

| SIH 2026 Requirement | Prahari Implementation |
| :--- | :--- |
| **Ministry & Domain** | **Ministry of Development of North Eastern Region (MDoNER)** — Travel & Tourism Safety. |
| **AI-Based Risk & Anomaly Monitoring** | **Gemini 2.5 Flash** (`gemini.ts`) + **Open-Meteo** weather feeds (`SentinelPage.tsx`) for predictive hazard alerts and safe route scoring. |
| **Geo-Fencing & Zone Alerts** | Interactive **Leaflet** maps (`GeoFencePage.tsx`) synced with Supabase `geo_zones` to monitor safe corridors and restricted borders. |
| **Blockchain / Cryptographic Digital ID** | `crypto-js` `SHA256` hashed **Inner Line Permits** (`ilp_permits`) rendered as scannable QR passes and verified in `AdminDashboard.tsx`. |
| **Rapid Incident & Offline Response** | One-tap `sos_alerts` dispatch + `OfflineBeaconPage.tsx` (`emergencies` sync and `sms:112` fallback for remote valleys). |

---

## Tech Stack

- **Frontend:** React `19.2`, TypeScript `6.0`, Vite `8.2`, Tailwind CSS `3.4`, Framer Motion `13.1`, React Router `7.18`
- **Maps & Geo-Intelligence:** Leaflet `1.9`, React-Leaflet `5.0`, OSRM Routing API, OpenStreetMap Nominatim, Open-Meteo API
- **AI & Cryptography:** `@google/genai` (`gemini-2.5-flash`), `crypto-js` (`SHA256`), `react-qr-code`, `@yudiel/react-qr-scanner`
- **Backend & Database:** Supabase (`@supabase/supabase-js` `2.112`) — PostgreSQL, Auth, Row-Level Security (`tourists`, `traveler_profiles`, `admin_users`, `ilp_permits`, `geo_zones`, `sos_alerts`, `emergencies`)

---

## Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/mayankraj7640204-ops/Prahari.git
cd Prahari/frontend

# 2. Install dependencies
npm install

# 3. Configure environment variables in frontend/.env.local
# VITE_SUPABASE_URL=your_supabase_project_url
# VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
# VITE_GEMINI_API_KEY=your_gemini_api_key

# 4. Start the development server
npm run dev
```

---

<div align="center">
  <img src="docs/prahari-footer-v1.svg" alt="Thank You for Exploring Prahari — SIH 2026" width="100%" />
</div>
