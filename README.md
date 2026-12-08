# RESQ AI — Autonomous Emergency Response & Supply Chain Logistics Swarm

RESQ AI is a full-stack, multi-agent emergency response and supply chain coordination platform built for disaster command centers. It demonstrates how five specialised AI agents collaborate through a Central AI Orchestrator to analyse severe flood emergencies, audit and allocate regional supplies, validate vehicle capacities without double-booking, compute detour routes avoiding blocked roads, and coordinate emergency deliveries in real time.

> **Simulation & Safety Notice:** Weather telemetry, vehicle GPS coordinates, road-block alerts, and route ETAs in the built-in Hyderabad flood scenario are clearly labelled **simulated demonstration data**. Suggested routes are advisory only and never guaranteed safe; real emergency operations require verified field intelligence and human commander approval.

---

## 1. Problem Statement

During urban flash floods, cyclones, and major supply chain disruptions, emergency response teams face:
- Damaged road infrastructure and flooded bridges/underpasses
- Fragmented regional depot inventory (water, food, medicine, emergency kits)
- Limited transport fleet with heterogeneous carrying capacities
- Rapidly escalating severity across multiple affected zones
- Risk of vehicle overloading or duplicate vehicle assignments

---

## 2. Solution Overview

RESQ AI combines **deterministic operational algorithms** (for priority scoring, inventory allocation, vehicle capacity & duplicate-lock enforcement, and Dijkstra blocked-road detour routing) with **Google Gemini AI** (for situation analysis, natural-language explanations, and unified command briefings). When `GEMINI_API_KEY` or `MONGODB_URI` is not provided, the system runs cleanly in a clearly labelled **Rule-Based Demonstration Mode** and **Demonstration Memory Store**.

---

## 3. Multi-Agent Architecture

```
                     +-----------------------------------+
                     |     Emergency Command Dashboard   |
                     |   (React + Vite + Leaflet + UI)   |
                     +-----------------+-----------------+
                                       | REST API (/api/*)
                                       v
                     +-----------------------------------+
                     |       Central AI Orchestrator     |
                     |  - Coordinates structured I/O     |
                     |  - Prevents duplicate assignments |
                     |  - Produces unified response plan |
                     +--+------+-------+-------+------+--+
                        |      |       |       |      |
        +---------------+      |       |       |      +---------------+
        v                      v       v       v                      v
+---------------+    +-----------+ +---------+ +-----------+   +---------------+
| Agent 1:      |    | Agent 2:  | | Agent 3:| | Agent 4:  |   | Agent 5:      |
| Weather       |    | Supply    | | Vehicle | | Route     |   | Delivery      |
| Intelligence  |    | Management| | Mgmt    | | Intel     |   | Coordination  |
+---------------+    +-----------+ +---------+ +-----------+   +---------------+
```

### AI Agent Responsibilities

1. **Weather Intelligence Agent** (`server/agents/weatherAgent.js`): Monitors simulated rainfall/wind telemetry, computes deterministic priority scores (`Critical > High > Medium > Low`), emits flood-risk alerts, and flags blocked road corridors.
2. **Supply Management Agent** (`server/agents/supplyAgent.js`): Audits regional supplier inventory (water, food, medicine, emergency kits), matches supply availability with prioritized emergencies, allocates stock deterministically, and flags unfulfilled shortfalls.
3. **Vehicle Management Agent** (`server/agents/vehicleAgent.js`): Evaluates fleet availability, enforces strict `carryingCapacity` caps, selects optimal nearby vehicles, and locks assigned vehicles to prevent duplicate assignments.
4. **Route Intelligence Agent** (`server/agents/routeAgent.js` & `server/utils/geo.js`): Runs Dijkstra shortest-path routing across the Hyderabad road graph while strictly excluding blocked road corridors, estimating simulated distance and ETA.
5. **Delivery Coordination Agent** (`server/agents/deliveryAgent.js`): Generates structured delivery orders linking supplier, vehicle, supplies, and planned route; manages status transitions (`Pending` → `Assigned` → `In Transit` → `Delivered` / `Delayed`) and releases vehicles upon completion.
6. **Central AI Orchestrator** (`server/agents/orchestrator.js`): Executes the 7-step workflow (both step-by-step and full simulation), validates zero duplicate vehicle bookings, and synthesizes a unified response plan with Gemini/rule-based explanations.

---

## 4. Technology Stack

- **Frontend:** React 18, Vite 6, Tailwind CSS v4, Lucide React, Recharts, Leaflet + OpenStreetMap
- **Backend:** Node.js 22, Express.js, Helmet, CORS, REST APIs
- **Database:** MongoDB Atlas (via Mongoose) with automatic Demonstration Memory fallback
- **AI:** Google Gemini API (`@google/genai`) on backend only, with Rule-Based Demonstration fallback
- **Deployment:** Docker + Google Cloud Run

---

## 5. Installation & Environment Setup

### Prerequisites
- Node.js 20+ (tested on Node v22.21.1)
- npm 10+

### Install Dependencies
```bash
npm run install:all
```

### Configure Environment Variables
Copy `.env.example` to `.env` in the project root (or `server/.env`):
```env
PORT=8080
NODE_ENV=development
MONGODB_URI=your_mongodb_atlas_connection_string
GEMINI_API_KEY=your_google_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
CLIENT_ORIGIN=*
```
> **Security:** Never place `GEMINI_API_KEY` in `client/` or expose it with `VITE_` prefixes. All Gemini calls execute strictly on the Node.js backend.

### Run Locally (Development)
Start backend and frontend together:
```bash
npm run dev
```
- Frontend dev server: `http://localhost:5173`
- Backend API server: `http://localhost:8080`

### Run Production Build Locally
```bash
npm run build
npm start
```
Open `http://localhost:8080`.

---

## 6. End-to-End Hyderabad Flood Simulation Instructions

The platform includes a built-in Hyderabad severe flood demonstration dataset:
- **3 Affected Areas:** Musi Riverbank – Malakpet (`Critical`), Kukatpally – Nizampet Basin (`High`), LB Nagar – Saroornagar (`Medium`)
- **3 Regional Suppliers:** Uppal Regional Relief Depot, Madhapur Medical & Supply Hub, Shamshabad Central Logistics Warehouse
- **3 Emergency Vehicles:** `VEH-HYD-101` (1500 cap), `VEH-HYD-102` (1150 cap), `VEH-HYD-103` (800 cap)
- **2 Blocked Roads:** `Chaderghat Musi Bridge Road` (`BLK-01`), `Hitech City-Kukatpally Nala Road` (`BLK-02`)

### Controls in Top Command Bar
1. **START EMERGENCY RESPONSE**: Resets to the clean Hyderabad scenario and runs **Step 1** (Weather Intelligence Agent).
2. **RUN NEXT STEP**: Advances one step at a time through Steps 2–7 so judges can inspect every agent's structured input, output, and inter-agent communication.
3. **RUN FULL SIMULATION**: Automatically executes all 7 steps and publishes the Unified Emergency Response Plan.
4. **Reset**: Restores the initial Hyderabad seed state.

---

## 7. API Documentation

Base URL: `/api`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service health, DB mode, AI mode, and simulation status |
| `GET` | `/api/dashboard` | Aggregated KPIs, simulation state, and full snapshot |
| `GET` | `/api/emergencies` | List all emergencies sorted by priority score |
| `POST` | `/api/emergencies` | Create a new emergency request (validated) |
| `PATCH` | `/api/emergencies/:id` | Update emergency severity, status, or supply requirements |
| `DELETE` | `/api/emergencies/:id` | Delete an emergency request |
| `GET` | `/api/suppliers` | List regional suppliers and stock levels |
| `POST` | `/api/suppliers` | Add a new regional supplier |
| `PATCH` | `/api/suppliers/:id` | Update supplier inventory or operational status |
| `GET` | `/api/vehicles` | List fleet vehicles, loads, and assignments |
| `POST` | `/api/vehicles` | Register a new fleet vehicle |
| `PATCH` | `/api/vehicles/:id` | Update vehicle availability or location |
| `GET` | `/api/deliveries` | List delivery orders and planned routes |
| `PATCH` | `/api/deliveries/:id/status` | Transition status (`Pending`, `Assigned`, `In Transit`, `Delivered`, `Delayed`) |
| `GET` | `/api/agents/activities` | List chronological AI agent activity logs |
| `GET` | `/api/blocked-roads` | List simulated blocked road corridors |
| `POST` | `/api/simulation/start` | Reset and execute Step 1 of Hyderabad simulation |
| `POST` | `/api/simulation/next-step` | Execute next simulation step (Steps 2–7) |
| `POST` | `/api/simulation/run-full` | Run complete 7-step simulation end-to-end |
| `POST` | `/api/simulation/reset` | Reset simulation to initial state |
| `POST` | `/api/orchestrator/coordinate` | Coordinate unfulfilled active emergency requests |

---

## 8. Testing

Run the automated backend unit & orchestration test suite:
```bash
npm test
```
Covers:
- Emergency prioritisation (`Critical > High > Medium > Low`)
- Deterministic priority inventory allocation & shortfall tracking
- Vehicle carrying capacity validation (anti-overloading)
- Duplicate vehicle assignment prevention
- Blocked-road avoidance routing logic
- Delivery status transitions & fleet release
- Full 7-step end-to-end orchestrator workflow

---

## 9. Google Cloud Run Deployment

The included `Dockerfile` builds the React frontend (`client/dist`) and serves both the static SPA and Express REST API on `PORT=8080` (`0.0.0.0`).

```bash
# 1. Authenticate and set your GCP project
gcloud config set project YOUR_GCP_PROJECT_ID

# 2. Build & deploy directly from source using Cloud Build + Cloud Run
gcloud run deploy resq-ai \
  --source . \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated \
  --port 8080 \
  --set-env-vars "NODE_ENV=production,GEMINI_MODEL=gemini-2.5-flash" \
  --set-secrets "GEMINI_API_KEY=GEMINI_API_KEY:latest,MONGODB_URI=MONGODB_URI:latest"
```
*(Or pass `MONGODB_URI` and `GEMINI_API_KEY` via Cloud Run environment variables / Secret Manager in the Cloud Console.)*
