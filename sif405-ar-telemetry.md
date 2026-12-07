---
layout: post
title: 'Live Industrial Telemetry in AR (SIF-405)'
description: 'Individual Project Portfolio 1 (Sprints 1–3) — Ongoing Industrial AR Project'
image: assets/images/xr-banner.jpg
nav-menu: false
show_tile: false
---

> **Project Status:** **In Progress** · Documenting **Sprints 1–3** (Individual Project Portfolio 1). Sprint 4 delivery, physical lab validation, usability testing, and peer-feedback responses will extend this page for **IPP 2** submission.

## Project Overview

In collaboration with a three-person Scrum team (Elyas Torgul, Fernando Brenes, and Juan Manuel Carrasco Arandia), we are building an **Augmented Reality (AR) live telemetry dashboard** for the **SIF-405 industrial capping station** as part of the MIA (Master's in Industrial Analytics) Program's course "Industrial Project with Extended Reality" at Uppsala University. The system extracts real-time machine variables (such as station status, lid feeder inventory, and production counts) from the station's PLC (via OPC UA) and SMC API, orchestrates and stores time-series telemetry in **InfluxDB v2** using **Node-RED**, and overlays live and historical JSON data onto a standalone **Meta Quest** application built in **Unity**.

| Attribute | Details |
| :--- | :--- |
| **Role & Focus** | Data Pipeline & Project/Delivery (Scrum Master in Sprint 1), with cross-layer XR App contributions |
| **Core Stack** | Node-RED, InfluxDB v2 (Flux), OPC UA, SMC API, Unity (C#), Meta Quest, Jira, GitHub |
| **Current Scope** | Sprints 1–3 Complete (27 Oct – 7 Dec 2026); Sprint 4 In Planning |
| **Sprint Demos** | [Sprint 1 Demo](https://www.youtube.com/watch?v=ENkEVmrIUig) · [Sprint 2 Demo](https://www.youtube.com/watch?v=S_WR_V6tJ1U) · [Sprint 3 Demo](https://www.youtube.com/watch?v=qZhd7-mhbNw) |


![System Architecture](assets/images/xr-architecture.webp)  
*Figure 1: End-to-end telemetry architecture connecting the SIF-405 station to the Meta Quest headset.*

---

## 1. Individual Contribution Tracking (Sprints 1–3)

### Role Evolution Across Sprints
My role evolved intentionally alongside the project's maturity:
* **Sprint 1 (Foundation & Scrum Master):** Focused on project infrastructure, Agile setup in Jira, local full-stack environment configuration, and local network/firewall accessibility.
* **Sprint 2 (Core Data Pipeline & Integration):** Shifted into backend data engineering, routing live PLC telemetry through Node-RED into InfluxDB and bridging the data layer to Unity.
* **Sprint 3 (Dynamic API Architecture & Stretch-Goal Lead):** Designed the parameterized historical query API connecting InfluxDB to the Quest trend chart, and led the team's stretch-goal work (selectable time windows and QR spatial anchoring).

---

### Sprint 1 — End-to-End Thin Slice & Project Setup
* **Jira Items:** `G3-51` (Jira workspace & Scrum Master setup), `G3-13` (`G3-14`, `G3-15`, `G3-16` — full toolchain setup), `G3-29` (`G3-30`, `G3-31`, `G3-32` — network access on port 1880), `G3-37` (`G3-38`, `G3-39`, `G3-40` — Unity starter app in editor)
* **What I Delivered:**
  * Created and configured the team's Scrum space in Jira with Epics (*Data Pipeline*, *XR App*, *Project & Delivery*), sprints, and reporting views (`G3-51`).
  * Installed and verified the full local stack: Node.js, Node-RED (`node-red-contrib-opcua`, `node-red-contrib-influxdb`), InfluxDB v2 (org, bucket, API token), Prosys OPC UA Browser, and Unity with Android Build Support (`G3-13`–`G3-16`).
  * Exposed Node-RED on TCP port 1880 over the lab network and validated the Unity starter scene locally in the editor (`G3-29`, `G3-37`).
* **Challenge & Solution:**
  * *Challenge:* External devices on the lab network initially could not reach the Node-RED mock endpoint (`GET /api/test`) hosted on the laptop.
  * *Solution:* Configured an inbound Windows Firewall rule allowing TCP port 1880, switched the lab network profile to Private, verified the host IP via `ipconfig`, and confirmed reachability from a secondary device on the network (`G3-30`–`G3-32`).


![Sprint 1 Evidence1](assets/images/sprint1-evidence1.png)  
*Figure 2a: Sprint 1 Jira structure.*

![Sprint 1 Evidence2](assets/images/sprint1-evidence2.png)  
*Figure 2b: Working starter project with mock data.*

---

### Sprint 2 — Live PLC Pipeline & Database-to-Unity Bridge
* **Jira Items:** `G3-58` (`G3-67`, `G3-68` — live data persistence in InfluxDB), cross-layer work on the PLC Node-RED pipeline and connecting InfluxDB/Node-RED data to Unity (`G3-72`, `G3-73`, `G3-74`)
* **What I Delivered:**
  * Built the PLC data ingestion pipeline in Node-RED and configured the InfluxDB v2 output node (organization, bucket, API token) to persist live machine variables (`G3-58`, `G3-67`, `G3-68`).
  * Connected the live data pipeline to Unity via `UnityWebRequest` JSON fetching so real station telemetry rendered on the Meta Quest canvas (`G3-72`–`G3-74`).
* **Challenge & Solution:**
  * *Challenge:* Collaborating on large Unity project files in GitHub and keeping repository documentation structured created friction during handoffs between the data pipeline and XR app.
  * *Solution:* Held alignment sessions with teammates to walk through variable extraction and data formatting end-to-end, ensuring the live JSON structure matched what Unity expected on the Quest.


![Sprint 2 Evidence1](assets/images/sprint2-evidence1.png)  
*Figure 3a: Node-RED PLC pipeline writing live SIF-405 telemetry to InfluxDB (`G3-58`, `G3-67`, `G3-68`).*

![Sprint 2 Evidence2](assets/images/sprint2-evidence2.png)  
*Figure 3b: InfluxDB Data Explorer showing written data.*

---

### Sprint 3 — Dynamic Historical API & Stretch-Goal Leadership
* **Jira Items:** `G3-86` (Dynamic `/history?minutes=X` Node-RED endpoint), `G3-90` (Lead stretch-goal selection and implementation: user-selected time windows & QR anchoring)
* **What I Delivered:**
  * Engineered the parameterized Node-RED `/history` endpoint so Unity can dynamically request variable time windows (`5`, `15`, or `30` minutes) from InfluxDB via Flux (`G3-86`).
  * Led the stretch-goal track (`G3-90`): coordinated the selection and implementation of **user-selected historical time windows** (tested and working) and **QR code spatial anchoring** (`Sif405QrAnchor.cs`, implemented and queued for physical lab calibration in Sprint 4).
* **Challenge & Solution:**
  * *Challenge:* Integrating Node-RED flows developed independently across three laptops caused broken requests because endpoint names diverged across exports, and InfluxDB API tokens were stripped upon flow import.
  * *Solution:* Standardized the `/history?minutes=X` API contract with Fernando (Unity `StationApiClient.RequestHistory(minutes)`) and Elyas (AR dashboard UI), allowing all three layers to integrate cleanly in parallel, and documented token/IP reconfiguration steps for Sprint 4.


![Sprint 3 Evidence1](assets/images/sprint3-evidence1.png)  
*Figure 4a: Dynamic `/history` Node-RED flow (`G3-86`)*

![Sprint 3 Evidence2](assets/images/sprint3-evidence2.png)  
*Figure 4b: Unity Inspector's QR Anchoring script as stretch-goal implementation (`G3-90`).*

---

## 2. Technical Contribution Deep Dive: Dynamic Historical Telemetry Middleware (`G3-86`)

### The Problem
In Sprint 3, the AR dashboard moved beyond instantaneous values to display a **trend chart** directly inside the Meta Quest headset. Operators needed the flexibility to inspect machine behavior over different time horizons (**5, 15, or 30 minutes**) while standing at the SIF-405 station. The challenge was connecting the **Data Pipeline (InfluxDB v2)** to the **XR App (Unity C#)** without coupling the headset directly to database internals or duplicating backend logic.

### What I Built & How It Works
I implemented a parameterized HTTP middleware endpoint in Node-RED (`GET /history?minutes=X`) that acts as a clean contract between InfluxDB and Unity:

1. **Query Parameter Extraction:** An HTTP-In node listens on `/history` and reads `msg.req.query.minutes` (defaulting safely if omitted).
2. **Dynamic Flux Generation:** A Function node injects the requested window into a Flux `range(start: -Xm)` query targeting the SIF-405 InfluxDB bucket.
3. **Payload Normalization:** The raw time-series records returned by InfluxDB are reshaped into a lightweight `HistoryResponse` JSON structure optimized for Unity's JSON parser and coroutine-based `StationApiClient.RequestHistory(minutes)`.

```javascript
// 1. Read and sanitize ?minutes= from the URL query string
const raw = msg.req && msg.req.query ? msg.req.query.minutes : null;
let minutes = parseInt(raw, 10);

if (isNaN(minutes) || minutes <= 0) {
    minutes = 30; // Safe fallback for missing, zero, or invalid input
} else if (minutes > 240) {
    minutes = 240; // Cap at StationConfig's max window
}

// Preserve the validated window so the final formatter can include it in the JSON
msg.historyMinutes = minutes;

// 2. Dynamically scale the aggregation window to keep ~60 points max for Quest performance
// e.g., 10 min -> 10s buckets | 30 min -> 30s buckets | 60 min -> 60s buckets
const windowSec = Math.max(10, Math.round((minutes * 60) / 60));

// 3. Build the Flux query (replace bucket and measurement names if different)
const bucket = "xr_g3_b";
const measurement = "sif400_plc";

msg.query = `
from(bucket: "${bucket}")
  |> range(start: -${minutes}m)
  |> filter(fn: (r) => r._measurement == "${measurement}")
  |> filter(fn: (r) =>
    r._field == "MESINV_SIF405_usiFeeder1Cap" or
    r._field == "MESINV_SIF405_usiFeeder2Cap" or
    r._field == "MESPAOEE_uiGoodUnits" or
    r._field == "MESPAOEE_uiTotalUnits" or
    r._field == "MES_bAlarm" or
    r._field == "MES_bBusy" or
    r._field == "MESPAOEE_udiIdleTime" or
    r._field == "MESPAEA_rVoltage"
  )
  |> aggregateWindow(every: ${windowSec}s, fn: last, createEmpty: false)
  |> yield(name: "last")
`;

return msg;
```

### Alternatives Considered & Architectural Reasoning
Before committing to a parameterized Node-RED endpoint, I evaluated three approaches:

| Approach | Pros | Cons | Decision |
| :--- | :--- | :--- | :--- |
| **1. Direct InfluxDB queries from Unity** | Eliminates a middleware hop. | Exposes InfluxDB API tokens inside the Quest APK; requires complex Flux/CSV parsing in C#; tightly couples Unity to DB schema. | **Rejected** |
| **2. Separate static endpoints (`/history5`, `/history15`, `/history30`)** | Simple to wire initially. | Duplicates Node-RED flows; adding any new time window requires backend redeployment and invites naming drift. | **Rejected** |
| **3. Parameterized Node-RED endpoint (`GET /history?minutes=X`)** | Keeps DB credentials server-side; single maintainable flow; lets the AR UI add or adjust time windows without rewriting the backend. | Requires input validation and edge-case handling (planned for hardening in Sprint 4). | **Selected** |

### Evidence & Cross-Layer Impact
Because the API contract was cleanly decoupled, all three teammates worked in parallel during Sprint 3: I built the dynamic Flux endpoint (`G3-86`), Fernando wired the Unity coroutine client and trend chart (`G3-87`, `G3-92`), and Elyas designed the AR dashboard panels (`G3-85`, `G3-88`).


![Technical Deep Dive Evidence1](assets/images/deep-dive-history-endpoint1.png)  
*Figure 5a: Parameterized `/history?minutes=X` request and sample JSON response.*

![Technical Deep Dive Evidence2](assets/images/deep-dive-history-endpoint2.png)  
*Figure 5b: Rendered history in Unity.*

---

## 3. Self-Assessment & Sprint 4 Plan

### What Went Well & Why
* **Full-stack onboarding paid off later:** Having every team member set up the entire pipeline individually in Sprint 1 gave us a shared vocabulary across OPC UA, Node-RED, InfluxDB, and Unity. That foundation allowed us to split by layer in Sprint 3 and integrate the `/history` endpoint, Unity client, and UI panel in parallel.
* **Real data early:** Getting live PLC and SMC API telemetry flowing into InfluxDB in Sprint 2 meant Sprint 3 visualizations were built against real station behavior rather than static mocks.

### What Was Difficult & Why
* **Multi-laptop integration and APK build fragility:** Sharing Node-RED flows and Unity scenes across three laptops cost more time than expected (endpoint names drifted across exports, InfluxDB tokens did not persist on import) and Unity lock files complicated Git collaboration. This came to a head before the Sprint 3 demo: an APK build error on my machine prevented me from testing QR anchoring on the headset, forcing us to fall back to deploying directly over USB from other team member's laptop.
* **Cross-layer code comprehension with AI-assisted development:** During the Sprint 3 review, the teacher asked how the Unity code behind the history charts works under the hood after we confirmed we had used AI assistance. Neither my teammates nor I could explain it in detail. Dividing work by layer without reviewing each other's AI-assisted code created a clear technical blind spot.

### Concrete Plan for Sprint 4 (Drawing on Sprint 1–3 Review Feedback & Retrospectives)
Our Sprint 4 plan directly addresses the feedback from all three sprint reviews alongside the technical gaps identified in our retrospectives:

1. **Cross-Layer Code Walkthroughs ("Under the Hood" Ownership — Sprint 3 Review Feedback):**
   * *Feedback received:* The teacher emphasized that we must understand how our code works under the hood, especially when using AI assistance, rather than treating AI-created scripts as black boxes.
   * *Sprint 4 Action:* Hold a team code-review session at the start of Sprint 4 to walk through every core component; specifically the Unity history chart rendering and `StationApiClient` C# code, so every member can explain the full pipeline end-to-end.
2. **Integrate Operator Refill Instructions from Project 1 (Sprint 2 & Sprint 3 Review Feedback):**
   * *Feedback received:* Reiterated in both Sprint 2 and Sprint 3 reviews, incorporating Project 1's tutorial approach (for example, step-by-step lid refill instructions when a feeder runs empty) will make the AR overlay much more actionable.
   * *Sprint 4 Action:* Build and wire clear, step-by-step lid refill instructions into the alarm/empty-feeder workflow before final delivery.
3. **Fix Local APK Builds & Physically Validate QR Anchoring (`G3-96`, `G3-108`–`G3-109` — Sprint 3 Review Feedback):**
   * *Feedback / Demo finding:* Local APK build failures blocked QR anchoring validation during the Sprint 3 review and forced a USB-tethered fallback from a single laptop.
   * *Sprint 4 Action:* Troubleshoot and document the Unity Android APK build configuration so any team member can deploy standalone builds, then physically test and calibrate `Sif405QrAnchor.cs` (`localOffset` and `localRotation`) on the SIF-405 station.
4. **Add KPI Gauges & Visual Polish (Sprint 1 Review Feedback):**
   * *Feedback received:* In Sprint 1, the teacher suggested incorporating dedicated gauges and clearer KPI visualizations.
   * *Sprint 4 Action:* Refine the XR dashboard with KPI gauges alongside the feeder level bars and trend charts during our final UI pass.
5. **Eliminate Integration Friction & Harden the Data Pipeline (`G3-93`, `G3-99`–`G3-102`):**
   * Maintain **one canonical exported Node-RED flow** with fixed endpoint names and a concise setup README (token and IP configuration) in GitHub.
   * Verify continuous InfluxDB recording of all 7 SIF-405 fields (`Feeder1Cap`, `Feeder2Cap`, `GoodUnits`, `TotalUnits`, `bAlarm`, `bBusy`, `IdleTime`) and test edge cases (empty buckets, missing/invalid `minutes` parameters).
6. **External Usability Testing & Connection Resilience (`G3-95`, `G3-97`, `G3-112`–`G3-115` — Sprint 3 Review Reminder):**
   * Conduct a structured usability test with at least one tester outside our group using real recorded InfluxDB history, and validate non-blocking disconnect/reconnect recovery using `/debug/offline` and `/debug/online`.

---

## 4. Roadmap — Coming in IPP 2

Because this portfolio documents an ongoing project, the following sections will be added in **IPP 2**:
* **Sprint 4 Contribution Log:** Full traceability of Sprint 4 deliverables, including the cross-layer code review, Project 1 refill instructions, KPI gauges, and physical QR anchoring calibration.
* **Usability Testing Insights:** Findings from external user testing at the SIF-405 station and the resulting UX refinements.
* **Peer Review Feedback & Response:** Concrete improvements made to this portfolio based on peer reviews received.
* **Final Demo Video & Reflection:** Complete end-to-end showcase of the finished SIF-405 AR monitoring application.
