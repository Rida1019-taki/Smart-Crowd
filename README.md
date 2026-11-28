<div align="center">

# 🏟️ SmartCrowd
### Next-Gen AI Stadium Crowd Density & Safety Intelligence Platform

[![Next.js](https://img.shields.io/badge/Next.js-16.2.7-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.4-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Computer Vision](https://img.shields.io/badge/AI-YOLO_Crowd_Vision-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](#-ai-vision-pipeline)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center">
  A high-performance real-time crowd management and security dispatch system built for sports stadiums and major public events. Powered by Next.js 16 App Router, React 19, and computer vision AI for automated head-counting, density alerts, and bottleneck prevention.
</p>

[Key Capabilities](#-key-capabilities) • [System Architecture](#-system-architecture) • [AI Vision Pipeline](#-ai-vision-pipeline) • [Platform Modules](#-platform-modules) • [Getting Started](#-getting-started) • [Author](#-author)

</div>

---

## 📌 Executive Overview

Large-scale venues (football stadiums, concert arenas, transit hubs) face critical crowd surges and gate congestion risks. Manual monitoring and static CCTV feeds lack automated hazard detection, often delaying security interventions during bottlenecks.

**SmartCrowd** is an enterprise command-and-control platform designed to safeguard massive public gatherings. Integrating Next.js 16 App Router with computer vision inference models, it continuously computes person counts, spatial gaps (in cm), and threshold saturation states across stadium zones, entrance gates, and evacuation routes.

---

## ✨ Key Capabilities

- 🤖 **Computer Vision Density Inference:** Automated photo and video upload pipeline connecting to YOLO detection endpoints to extract real-time `personCount`, `density`, and `avgGapCm`.
- 🗺️ **Interactive Stadium Live-Map:** Visual spatial monitoring of gates, VIP lounges, food courts, grandstand sectors, and perimeter fencing.
- 🚨 **Command & Dispatch Dashboard (`/command`):** Real-time incident reporting, alert broadcast, and security team dispatch coordination.
- 🚪 **Smart Egress & Evacuation Monitoring (`/exit`):** Bottleneck anticipation during final whistle egress to ensure emergency route compliance.
- 📈 **Historical Analytics & Timeline:** Detailed time-series graphs tracking crowd buildup trends from pre-game ingress to stadium clearance.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    VideoSource["CCTV Streams / Video Uploads / Aerial Drones"]
    
    subgraph Ingestion ["Next.js API Gateway (App Router)"]
        APICheck["/api/check (Image Analysis)"]
        APIVideo["/api/check/video (Job Polling)"]
        APIYolo["/api/yolo (Model Interface)"]
    end

    subgraph VisionEngine ["Computer Vision Engine"]
        YOLO["YOLO Object Detector (Head & Body Counting)"]
        DensityCalc["Density & Inter-Person Gap Estimator"]
    end

    subgraph Dashboard ["Operator Command Center"]
        LiveMap["Interactive Stadium Map (/live-map)"]
        SecurityPortal["Security Dispatch (/security)"]
        CommandHub["Command Center (/command)"]
        EgressMonitor["Evacuation Monitor (/exit)"]
    end

    VideoSource --> Ingestion
    Ingestion --> VisionEngine
    VisionEngine --> Ingestion
    Ingestion --> Dashboard
```

---

## 🔬 AI Vision Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor SecurityOperator as Stadium Operator
    participant UI as SmartCrowd Web App
    participant API as Next.js API Route (/api/check/video)
    participant Vision as YOLO Inference Engine

    SecurityOperator->>UI: Upload CCTV Clip / Sector Feed
    UI->>API: POST /api/check/video (Multipart FormData)
    API->>Vision: Dispatch Video Chunk to Inference Queue
    Vision-->>API: Async Job Ticket (jobId)
    loop Poll Job Status
        UI->>API: GET /api/check/video/[jobId]
        API-->>UI: Status (Progress % / In-Flight)
    end
    Vision-->>API: Return Metrics (personCount, density, avgGapCm, full)
    API-->>UI: Render Sector Heatmap & Ingress Warning
```

### Telemetry Output Contract:
```typescript
type Result = {
  full: boolean;          // True when capacity threshold is reached
  density: number;       // People per square meter (ppl/m²)
  personCount: number;   // Absolute detected count
  capacity: number;      // Maximum authorized capacity of zone
  avgGapCm?: number;     // Average physical distance between individuals
};
```

---

## 🧭 Platform Modules

| Route | Module Name | Primary Objective |
|:---|:---|:---|
| `/` | **Instant AI Analyzer** | Drag-and-drop image & video tester with immediate metrics readout |
| `/command` | **Command & Control** | Central dashboard synthesizing warnings, cameras, and personnel |
| `/live-map` | **Interactive Vector Map** | Dynamic spatial view of gates, pedestrian flows, and hotspots |
| `/stadium` | **Sector Breakdown** | Zone-by-zone seat occupancy and turnstile traffic |
| `/security` | **Security Operations** | Patrol assignment, radio dispatch, and incident logging |
| `/exit` | **Evacuation Safety** | Real-time exit clearance status and congestion warnings |
| `/analytics`| **Crowd Intelligence** | Peak ingress timelines, flow rates, and historical logs |
| `/fan` | **Fan Guidance** | Directional flow helpers to balance queue lines across gates |

---

## 💻 Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router & React Server Components)
- **Library:** [React 19](https://react.dev/)
- **Language:** [TypeScript 5](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Inference:** YOLO-backed Video & Image Processing APIs
- **Linting:** ESLint 9

---

## 🚀 Getting Started

### Prerequisites
* **Node.js 20+** or **Node.js 22**
* **npm** or **pnpm**

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rida1019-taki/Smart-Crowd.git
   cd Smart-Crowd
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```

4. **Open in browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
