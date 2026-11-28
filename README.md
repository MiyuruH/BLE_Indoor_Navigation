<div align="center">
  <img src="BLE_Navigation_With_Map/public/icons/pwa-192x192.png" alt="NavSense Indoor Navigation Logo" width="110" />

  <h1>NavSense — Smart Room Tracker</h1>
  <p><strong>BLE &amp; Gyroscope Indoor Wayfinding System · Offline-First Progressive Web App</strong></p>
  <p>
    <em>Faculty of Technology · Rajarata University of Sri Lanka (RUSL)</em>
  </p>

  <p>
    <a href="#-what-is-navsense">Overview</a> ·
    <a href="#-the-problem-we-solve">Problem &amp; Solution</a> ·
    <a href="#-key-features">Key Features</a> ·
    <a href="#️-how-it-works-ground-up-architecture">Ground-Up Architecture</a> ·
    <a href="#-hardware-setup-esp32-ble-beacons">Hardware Setup</a> ·
    <a href="#-software-setup--how-to-run">Run Locally</a> ·
    <a href="#️-how-to-map-a-new-building-from-scratch">Build Your Own Map</a>
  </p>

  <p>
    <img alt="React 19" src="https://img.shields.io/badge/React-19.2-38bdf8?style=for-the-badge&logo=react&logoColor=white" />
    <img alt="Vite 7" src="https://img.shields.io/badge/Vite-7.3-8b5cf6?style=for-the-badge&logo=vite&logoColor=white" />
    <img alt="Web Bluetooth LE" src="https://img.shields.io/badge/Web_Bluetooth-BLE_5.0-0284c7?style=for-the-badge&logo=bluetooth&logoColor=white" />
    <img alt="ESP32 Firmware" src="https://img.shields.io/badge/ESP32-Arduino_BLE-e11d48?style=for-the-badge&logo=espressif&logoColor=white" />
    <img alt="Offline PWA" src="https://img.shields.io/badge/PWA-100%25_Offline-10b981?style=for-the-badge&logo=pwa&logoColor=white" />
    <img alt="License" src="https://img.shields.io/badge/License-Apache_2.0-f59e0b?style=for-the-badge" />
  </p>
</div>

---

## 🌟 What Is NavSense?

**NavSense (Smart Room Tracker)** is a full-stack **Bluetooth Low Energy (BLE) and IMU Gyroscope Indoor Navigation System** engineered to guide students, staff, and visitors inside multi-room campus buildings where satellite GPS fails.

Instead of relying on heavy native mobile apps or cloud positioning servers, NavSense runs **100% inside the browser as an installable, offline-ready Progressive Web App (PWA)**. It pairs low-cost **ESP32 BLE room beacons** with on-device **1D Kalman RSSI filtering**, **log-distance path-loss ranging**, **walkable-corridor graph localization**, **real-time Dijkstra shortest-path routing**, and **3D gyroscope heading fusion**.

<div align="center">
  <img src="BLE_Navigation_With_Map/public/assets/NavSense at Rajarata University.png" alt="NavSense Interactive 2D Floor Plan & Turn-by-Turn Guidance" width="860" />
</div>

---

## 🎯 The Problem We Solve

| Challenge Inside Buildings | Why Outdoor GPS Fails | How NavSense Solves It |
| :--- | :--- | :--- |
| **Signal Attenuation & Multipath** | Concrete roofs, steel beams, and walls block and scatter satellite signals indoors. | **Local ESP32 BLE Beacons** installed inside rooms broadcast low-energy RF packets directly to the user's phone. |
| **No Room or Corridor Awareness** | GPS has 5–20 m indoor drift and cannot tell which side of a wall or doorway you are on. | **Walkable Graph Map-Matching** constrains position estimates to actual rooms, doorways, and corridor segments. |
| **Noisy Indoor Radio Signals** | Human movement and reflections cause raw BLE RSSI values to jump by $\pm 10\text{ dBm}$. | **1D Scalar Kalman Filter + Velocity Guard** smooths RSSI fluctuations and prevents sudden position teleports. |
| **Disorienting Static Maps** | Users struggle to tell whether to turn left or right when walking down symmetric hallways. | **Gyroscope Heading Cone + Junction Auto-Alignment** rotates the map at turns while keeping room labels upright. |
| **Dead Wi-Fi / Cellular Zones** | Deep interior corridors and basements often have poor mobile data coverage. | **Workbox Service Worker PWA** precaches the entire app, floor plan, and routing engine for **100% offline use**. |

---

## ✨ Key Features

- **🗺️ Interactive 2D Architectural Floor Plan (`1102 × 1672` SVG Canvas)**
  - Smooth 1-finger pan, 2-finger pinch-to-zoom, manual $90^\circ$ rotation, and counter-rotated upright room labels.
  - Tap **any room** (`No. 300` – `No. 305`) or tap **anywhere along a corridor** to drop a custom destination pin and route immediately.
  - Auto-hiding bottom drawer on mobile devices for maximum map visibility (`100dvh` viewport).

- **📡 Multi-Beacon BLE Localization & Authentication**
  - Supports single-beacon pairing (`requestDevice` + `watchAdvertisements`), zero-click startup auto-restore (`getDevices`), and simultaneous multi-beacon scanning (`requestLEScan`).
  - Validates authorized room identifiers (`No. 300` – `No. 305`) and verifies the project BLE Service UUID.
  - Live BLE diagnostics drawer displaying smoothed RSSI ($\text{dBm}$), estimated metric distance ($\text{m}$), authentication badge, and signal freshness.

- **🧮 Continuous Real-Time Dijkstra Routing & 60 FPS Polyline Trimming**
  - Models the building entrance, corridor junctions, doorways, and room interiors as a weighted walkable graph.
  - Dynamically trims the glowing animated route polyline from the user's live gliding position (`requestAnimationFrame` at 60 FPS) and computes remaining distance in meters and walk time in seconds.

- **🧭 Google Maps-Style Turn-by-Turn Banner & Gyroscope Sensor Fusion**
  - Announces immediate actions (*"Exit No. 300 and turn left into corridor"*, *"Go straight, then turn right toward Right Junction"*) and final doorway orientation (*"Destination No. 304 will be on your right"*).
  - **Singularity-Free 3D ZXY Rotation Matrix** extracts compass/gyroscope heading across flat and upright phone postures without Euler gimbal lock at $\beta = 90^\circ$.
  - Steady corridor locking: the map aligns to your active corridor leg and rotates cleanly at junctions while the blue directional cone tracks your live phone turns.

- **🎓 Built-In Interactive 4-Step Simulator (`ProjectGuide`)**
  - Includes an in-app multi-floor interactive tutorial simulator (`1st Floor`, `2nd Floor`, `3rd Floor`) so new users and evaluators can test BLE localization, routing, compass rotation, and offline mode even without physical beacon hardware.

---

## 🏗️ How It Works (Ground-Up Architecture)

### 1. System Pipeline

```mermaid
flowchart LR
    subgraph Hardware["1 · ESP32 Beacon Layer"]
        B1["ESP32 Beacon (No. 300)"]
        B2["ESP32 Beacon (No. 301..305)"]
    end

    subgraph Sensing["2 · Web Bluetooth & IMU"]
        ADV["BLE Advertisement Stream<br/>(Name + UUID + Raw RSSI)"]
        IMU["DeviceOrientation IMU<br/>(alpha, beta, gamma)"]
    end

    subgraph Engine["3 · On-Device Localization & Routing Engine"]
        KAL["1D Kalman Filter<br/>(Q = 0.09, R = 3.2)"]
        DIST["Log-Distance Path-Loss<br/>(TX = -59 dBm, n = 2.5)"]
        LOC["Walkable-Edge Solver<br/>(1 / 2 / 3+ Beacon WCL)"]
        DIJ["Live Dijkstra Router &<br/>Turn-by-Turn Generator"]
        GYRO["ZXY Matrix Heading &<br/>Junction Auto-Align"]
    end

    subgraph UI["4 · React 19 + Offline PWA UI"]
        MAP["60 FPS SVG Floor Plan<br/>User Cone & Route Flow"]
        HUD["Turn-by-Turn Banner &<br/>BLE Diagnostics Sheet"]
    end

    B1 & B2 -. "2.4 GHz BLE (20–40 ms)" .-> ADV
    ADV --> KAL --> DIST --> LOC --> DIJ
    IMU --> GYRO
    DIJ --> MAP & HUD
    GYRO --> MAP
```

---

### 2. Mathematical & Algorithmic Foundation

All core algorithms are implemented in pure, zero-dependency JavaScript inside [`src/utils/indoorNavigation.js`](BLE_Navigation_With_Map/src/utils/indoorNavigation.js):

#### A. 1D Scalar Kalman Filter for RSSI Smoothing (`kalmanUpdateRssi`)
To eliminate indoor multipath spikes while staying responsive to walking speed, each beacon's RSSI stream is filtered recursively:

$$\hat{P}_{k|k-1} = P_{k-1} + Q, \qquad K_k = \frac{\hat{P}_{k|k-1}}{\hat{P}_{k|k-1} + R}$$

$$\hat{x}_k = \hat{x}_{k-1} + K_k \left(z_k - \hat{x}_{k-1}\right), \qquad P_k = (1 - K_k)\hat{P}_{k|k-1}$$

where $z_k$ is the raw RSSI measurement ($\text{dBm}$), $Q = 0.09$ is the process variance, and $R = 3.2$ is the measurement noise variance.

#### B. Log-Distance Path-Loss Ranging (`rssiToDistanceMeters`)
Filtered RSSI is converted into an estimated physical distance $d$ (clamped to $[0.35\text{ m},\; 25\text{ m}]$):

$$d = 10^{\frac{\text{TX}_{1\text{m}} - \text{RSSI}_{\text{Kalman}}}{10 \cdot n}}$$

calibrated with $\text{TX}_{1\text{m}} = -59\text{ dBm}$ (measured RSSI at $1\text{ m}$) and indoor path-loss exponent $n = 2.5$ ($40\text{ px} = 1\text{ m}$ on the SVG floor plan).

#### C. Adaptive Multi-Beacon Position Solver (`solveRealtimeBeaconPosition`)
Depending on how many live beacons are within range (`BEACON_TIMEOUT_MS = 15000`), the solver adapts automatically:
1. **Single Beacon ($N = 1$)**: Linearly interpolates the user's position between the room interior node (`D_ROOM*`) and its adjacent corridor junction (`N_ROOM*`) using $t = \text{clamp}((d_1 - 0.9) / 5.5,\; 0,\; 1)$.
2. **Two Beacons ($N = 2$)**: Computes inverse-distance weights $w_i = \frac{1}{d_i^{2.2} + 0.35}$ and interpolates along the shortest walkable graph path connecting the two room anchors.
3. **Three or More Beacons ($N \ge 3$)**: Computes the 2D **Weighted Centroid Localization (WCL)** coordinate from the top 4 strongest beacons:
   $$(x_{\text{WCL}}, y_{\text{WCL}}) = \left(\frac{\sum w_i x_i}{\sum w_i},\; \frac{\sum w_i y_i}{\sum w_i}\right)$$
   and projects the point onto the closest walkable graph edge (`snapPointToEdges`), guarded by a maximum per-cycle velocity step (`220 px`) to reject RF multipath jumps.

#### D. 3rd Floor Walkable Navigation Graph (`floorplanData.js`)

```mermaid
flowchart LR
    START(["START<br/>Main Entrance<br/>(55, 137)"]) --- N_ROOM1["N_ROOM1<br/>Hallway near No. 300<br/>(185, 137)"]
    N_ROOM1 --- D_ROOM1(["D_ROOM1<br/>Room No. 300<br/>(185, 689)"])
    N_ROOM1 --- MAIN_CROSS["MAIN_CROSS<br/>Main Junction<br/>(795, 137)"]
    MAIN_CROSS --- N_ROOM6["N_ROOM6<br/>Hallway near No. 305<br/>(1449, 137)"]
    N_ROOM6 --- D_ROOM6(["D_ROOM6<br/>Room No. 305<br/>(1449, 689)"])
    MAIN_CROSS --- N_ROOM2_4["N_ROOM2_4<br/>Left Junction<br/>(795, 485)"]
    N_ROOM2_4 --- D_ROOM2(["D_ROOM2<br/>Room No. 301<br/>(517, 485)"])
    N_ROOM2_4 --- D_ROOM4(["D_ROOM4<br/>Room No. 303<br/>(1081, 485)"])
    N_ROOM2_4 --- N_ROOM3_5["N_ROOM3_5<br/>Right Junction<br/>(795, 890)"]
    N_ROOM3_5 --- D_ROOM3(["D_ROOM3<br/>Room No. 302<br/>(517, 890)"])
    N_ROOM3_5 --- D_ROOM5(["D_ROOM5<br/>Room No. 304<br/>(1081, 890)"])
```

---

## 📂 Repository Structure

```text
BLE_Indoor_Navigation/
├── BLE_Becon/                                   # ESP32 Arduino BLE Beacon Firmware
│   ├── beacon_1/
│   │   └── beacon_1.ino                         # Room No. 300 BLE Advertiser Sketch
│   └── beacon_2/
│       └── beacon_2.ino                         # Room No. 305 BLE Advertiser Sketch
│
├── BLE_Navigation_With_Map/                     # React 19 + Vite 7 Offline-First PWA
│   ├── public/
│   │   ├── assets/                              # Campus crests & blueprint preview images
│   │   └── icons/                               # Generated PWA & Apple Touch icons
│   ├── scripts/
│   │   └── generate-icons.mjs                   # Zero-dependency PNG icon generator
│   ├── src/
│   │   ├── components/
│   │   │   ├── SplashScreen.jsx / .css          # 2s architectural launch screen
│   │   │   ├── LandingPage.jsx / .css           # Full-screen section-paged product landing page
│   │   │   ├── IndoorNavigator.jsx              # Main indoor navigation controller & 60 FPS loop
│   │   │   ├── FloorPlanMap.jsx / .css          # Interactive SVG floor plan, route flow & user cone
│   │   │   ├── TopHud.jsx / .css                # Top header, BLE pill & turn-by-turn banner
│   │   │   ├── MapFabStack.jsx / .css           # Floating floor tile, compass, rotate & zoom buttons
│   │   │   ├── ControlSheet.jsx / .css          # Auto-hiding bottom drawer / desktop sidebar
│   │   │   └── ProjectGuide.jsx / .css          # Interactive 4-step multi-floor tutorial simulator
│   │   ├── data/
│   │   │   └── floorplanData.js                 # Nodes, graph edges, room polygons & BLE whitelist
│   │   ├── hooks/
│   │   │   ├── useBleBeacons.js                 # Web Bluetooth scanning, Kalman updates & lifecycle
│   │   │   └── useGyroCompass.js                # DeviceOrientation IMU fusion & junction alignment
│   │   ├── pwa/
│   │   │   ├── PwaControls.jsx                  # Install prompt banner, offline badge & SW updater
│   │   │   └── pwa.css
│   │   ├── utils/
│   │   │   └── indoorNavigation.js              # Kalman filter, path-loss, WCL, Dijkstra & ZXY math
│   │   ├── App.jsx / App.css                    # View router (Splash -> LandingPage <-> IndoorNavigator)
│   │   └── main.jsx / index.css                 # React root & global resets
│   ├── index.html                               # Mobile viewport-fit=cover entry HTML
│   ├── package.json                             # Minimal dependency manifest (React 19 + Vite 7)
│   └── vite.config.js                           # Vite + Workbox generateSW PWA configuration
│
├── indoor_nav_start_change.html                 # Standalone single-file HTML/Leaflet floorplan prototype
├── LICENSE                                      # Apache License 2.0
└── README.md                                    # Project documentation
```

---

## 🔌 Hardware Setup (ESP32 BLE Beacons)

Each room beacon is an **ESP32 development board** running a lightweight, non-connectable BLE advertisement loop. All beacons share a **common project Service UUID** (so the web app can filter out unrelated Bluetooth devices) while advertising a **unique room name** (`"No. 300"` through `"No. 305"`).

### 1. Equipment Needed
- 1 to 6 **ESP32 Development Boards** (e.g., ESP32-WROOM-32, NodeMCU-32S, or ESP32-C3)
- Micro-USB / USB-C data cables & 5V USB power adapters (or power banks for corridor placement)
- **Arduino IDE 2.x** with the **esp32 by Espressif Systems** board package installed

### 2. Flash the Firmware
1. Open [`BLE_Becon/beacon_1/beacon_1.ino`](BLE_Becon/beacon_1/beacon_1.ino) or [`BLE_Becon/beacon_2/beacon_2.ino`](BLE_Becon/beacon_2/beacon_2.ino) in **Arduino IDE**.
2. Set `kBeaconName` on line 4 to the room where you are placing the ESP32 (`"No. 300"`, `"No. 301"`, `"No. 302"`, `"No. 303"`, `"No. 304"`, or `"No. 305"`):
   ```cpp
   #include <BLEDevice.h>
   #include <BLEServer.h>

   static const char *kBeaconName = "No. 300"; // Change per room: "No. 300" .. "No. 305"
   static const char *kServiceUuid = "4fafc201-1fb5-459e-8fcc-c5c9c331914b";
   ```
   > **Tip:** Both [`beacon_1.ino`](BLE_Becon/beacon_1/beacon_1.ino) and [`floorplanData.js`](BLE_Navigation_With_Map/src/data/floorplanData.js) filter by `namePrefix: "No."` as well as `BLE_SERVICE_UUID`. Keeping `kServiceUuid` in your sketch identical to `BLE_SERVICE_UUID` in [`src/data/floorplanData.js`](BLE_Navigation_With_Map/src/data/floorplanData.js) enables full `✓ UUID` hardware authentication badge verification.
3. Select **Tools → Board → ESP32 Arduino → ESP32 Dev Module**, choose your COM port, and click **Upload**.
4. Open **Serial Monitor (`115200 baud`)** to confirm:
   ```text
   Starting BLE beacon...
   Beacon No. 300 is Ready!
   ```
5. Mount the powered ESP32 inside the room near doorway height (~1.5 m – 2.0 m) for optimal line-of-sight RSSI propagation.

---

## 💻 Software Setup & How to Run

### 1. Prerequisites
- **Node.js**: `v20.19+` or `v22.12+`
- **npm**: `v10+`
- **Browser**: **Google Chrome** or **Microsoft Edge** (Desktop or Android) for Web Bluetooth support.
  *(Note: You can test the interactive map, manual room location, routing, gyroscope, and tutorial simulator in any modern browser without BLE hardware.)*

### 2. Install & Start the Development Server

```bash
# 1. Clone the repository
git clone https://github.com/miyuranga-madusanka/BLE_Indoor_Navigation.git
cd BLE_Indoor_Navigation/BLE_Navigation_With_Map

# 2. Install dependencies
npm install

# 3. Start the Vite development server
npm run dev
```

Open **`http://localhost:5173`** in Chrome or Edge:
- Click **"Start Navigation"** on the landing page (or navigate directly to **`http://localhost:5173/?view=map`**).

### 3. Available NPM Scripts

Run these commands inside the [`BLE_Navigation_With_Map/`](BLE_Navigation_With_Map) directory:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Launches the hot-reloading Vite development server (with dev Service Worker enabled). |
| `npm run build` | Builds the optimized production bundle and Workbox Service Worker (`dist/sw.js`). |
| `npm run preview` | Serves the production build locally to test offline caching and PWA installation. |
| `npm run icons` | Regenerates all PWA & Apple Touch icons via [`scripts/generate-icons.mjs`](BLE_Navigation_With_Map/scripts/generate-icons.mjs). |

---

## 📱 Enabling Live Multi-Beacon BLE Scanning on Mobile & Desktop

Web Bluetooth requires a **Secure Context (`HTTPS` or `localhost`)**. For continuous background RSSI advertisement watching across multiple ESP32 beacons:

1. Open **Google Chrome** on Android or Desktop and paste the following into the address bar:
   ```text
   chrome://flags/#enable-experimental-web-platform-features
   ```
2. Set it to **Enabled** and relaunch Chrome.
3. In the NavSense map screen:
   - Tap **`+ Add Beacon`** in the top bar (or open the **BLE Beacons** tab) to pair an ESP32 beacon via `watchAdvertisements()`, **or**
   - Tap **`Scan Nearby`** on Android Chrome to simultaneously monitor all nearby `No. 300 – No. 305` beacons via `requestLEScan()`.
4. **Testing on a Real Phone During Local Development**:
   - **Option A (USB Port Forwarding)**: Connect your Android phone via USB, open `chrome://inspect/#devices` on your PC, and forward port `5173` → `localhost:5173`.
   - **Option B (VS Code Dev Tunnels)**: Forward port `5173` in VS Code (pre-configured in [`vite.config.js`](BLE_Navigation_With_Map/vite.config.js) with `allowedHosts: ['.devtunnels.ms', '.github.dev']` and `useCredentials: true`).

---

## 🛠️ How to Map a New Building or Floor from Scratch

Want to adapt NavSense for another floor or a completely different building? Follow this 4-step blueprint:

1. **Define Your Floor Dimensions & Polygons ([`src/data/floorplanData.js`](BLE_Navigation_With_Map/src/data/floorplanData.js))**
   - Set `MAP_WIDTH` and `MAP_HEIGHT` (in SVG units, where `PX_PER_METER = 40` in [`indoorNavigation.js`](BLE_Navigation_With_Map/src/utils/indoorNavigation.js)).
   - Update `buildingShell`, `corridorPolygon`, and the `rooms` array with each room's `[y, x]` polygon vertices, `center: [cx, cy]`, and `door: [dx, dy]` coordinates.
2. **Build the Walkable Corridor Graph ([`src/data/floorplanData.js`](BLE_Navigation_With_Map/src/data/floorplanData.js))**
   - Add corridor junctions (`N_*`) and room interior nodes (`D_*`) to `nodes` (`[y, x]`), human-readable names to `NODE_LABELS`, and bidirectional walkable connections to `graph`.
3. **Register Your Beacons ([`src/data/floorplanData.js`](BLE_Navigation_With_Map/src/data/floorplanData.js))**
   - Add each room's normalized beacon name to `AUTHORIZED_BEACONS`:
     ```js
     export const AUTHORIZED_BEACONS = {
       no300: { canonicalName: 'No. 300', targetNode: 'D_ROOM1' },
       // Add new rooms here...
     };
     ```
4. **Calibrate RF Path-Loss Constants ([`src/utils/indoorNavigation.js`](BLE_Navigation_With_Map/src/utils/indoorNavigation.js))**
   - Measure your ESP32's average RSSI at a distance of $1\text{ meter}$ and set `RSSI_TX_POWER_1M` (default `-59 dBm`) and `RSSI_PATH_LOSS_N` (default `2.5` for standard academic corridors).

---

## ☁️ Production Build & Offline PWA Deployment

```bash
cd BLE_Navigation_With_Map
npm run build
npm run preview
```

- **Static HTTPS Hosting**: Deploy the generated [`BLE_Navigation_With_Map/dist/`](BLE_Navigation_With_Map) folder to **Vercel**, **Netlify**, **Firebase Hosting**, **Cloudflare Pages**, or **GitHub Pages**.
- **100% Offline Verification**: Open the deployed site once, open Chrome DevTools → **Application → Service Workers**, check **Offline**, and reload — the landing page, floor map, Dijkstra router, and interactive guide all run seamlessly from local cache.

---

## 📄 License & Attribution

Copyright © 2026 **NavSense Project** (Faculty of Technology, Rajarata University of Sri Lanka) & Contributors.

Licensed under the **Apache License, Version 2.0**. See [`LICENSE`](LICENSE) for full details.
