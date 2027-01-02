# Honda Brio i-VTEC — Spatial Telemetry Web App

A responsive, OLED-ready **3D Spatial Vehicle Telemetry & Route Analytics** web app designed as the live companion dashboard for **BrioJDMCarHome**. Built as a single self-contained HTML file, it deploys directly to **GitHub Pages** and adapts seamlessly across **iPhone, Android, iPad, tablet, and desktop** displays.

---

## Key Features

### Full-Bleed 3D Vector Map (`MapLibre GL JS`)
* **True 3D Perspective:** Hardware-accelerated dark vector (`Carto Dark Matter GL`), daylight street vector (`Carto Voyager GL`), and satellite (`Esri World Imagery`) styles with toggleable `3D` (`56°` tilt) and `2D` camera modes.
* **Map-Aligned Navigation Pointer:** Uses `rotationAlignment: "map"` and `pitchAlignment: "map"` with shortest-arc heading interpolation and track-based bearing calculation (`computeTrackHeading()`), ensuring the pointer always faces the direction of travel on turns.
* **Always-Visible Violation Legend:** Floating glass pill displaying **Normal** (Blue), **Zone** (Yellow), and **Global** (Red) route colors, dynamically anchored beside the sidebar on desktop/landscape and below the speed capsule on mobile.
* **One-Tap Native Maps Handoff:** Launches **Apple Maps** (`maps://`) on iOS, `geo:` intents on Android, or **Google Maps** on desktop directly at the vehicle's live coordinates.

### Smart Route Cleaning & OSRM Road Snapping
* **Kalman + Stationary Drift Filter:** Smooths noisy head-unit GPS points and eliminates lateral parking jitter.
* **Multi-Segment Trip Splitting:** Automatically splits routes across time gaps (`> 5 min`) or distance jumps (`> 1.5 km`) so separate drives never connect with straight lines.
* **Chunked OSRM Map Matching:** Supports `radiuses=45`, `timestamps`, and `tidy=true` to snap recorded drives cleanly onto real roads in **Route** view without flickering during live polling.

### Speed Zones & Live OSM Overpass Integration
* **33 Static West Bengal Speed Zones:** Prioritizes known corridors across **NH19, SH13, GT Road, Kona Expressway, EM Bypass, New Town, Vidyasagar Setu, and Nivedita Setu**.
* **Live OSM Overpass Lookup:** Queries OpenStreetMap for roads outside static zones and caches results locally (`brio_osm_grid_cache_v1`, up to 400 grid cells) so historical violation segments remain accurate in reports.

### Trading-Style Velocity Chart & Trip Replay
* **Interactive Speed vs. Limit Graph (`Chart.js`):** Displays recorded velocity against the active speed-limit step line; tap any point on the curve to fly the map directly to that spot.
* **Floating Replay Scrubber:** Play back any selected day's route in 3D at `1x`, `2x`, or `4x` speed with live timestamp and speed readouts.

### Detailed Trip Report & Break Detection (`> 15 min`)
* **Chronological Journey Breakdown:** Splits each day's drive into **Drive Legs** and **Breaks** whenever the car stops or has a gap of **more than 15 minutes** (`900 s`).
* **Automatic Reverse Geocoding:** Resolves where each break was taken via OpenStreetMap Nominatim (cached locally in `brio_break_geo_cache_v1`).
* **One-Tap Locate & Exports:** Jump directly to any break or speed-limit violation on the map, or export the full report as **CSV** or **GPX**.

### Fluidic UI, Welcome Screen & Themes
* **Welcome / Connecting Splash:** Displays an animated Honda `H` emblem with expanding radar rings while establishing the telemetry link, auto-dismissing once `LIVE` / `PARKED` / `READY` arrives (with tap-to-skip and a `5.5 s` timeout).
* **Light, Dark & Night Red Modes:** Includes an Apple Maps–inspired **Light Mode**, pure OLED **Dark Mode**, and a low-glare **Night Red Cockpit** filter—all synced to the map style and chart gridlines.
* **Water-Drop Micro-Animations:** Radial tap ripples, circular theme-switch wave transitions, spring-gliding segmented tab pill, and a liquid sheen on the coolant thermal bar.
* **Zero-Duplication Responsive Layout:** Swipeable **Peek / Half / Full** bottom sheet on mobile (`< 768px`) and a detached floating glass inspector sidebar on iPad/desktop (`>= 768px`).

---

## Live Alerts & Signal-Gap Protection
* **Engine Start / Stop:** Prevents false mid-highway engine-start alerts caused by brief cellular dead spots (`NO SIGNAL` / `SIGNAL LOST`) by freezing `prevEngineState` during gaps, requiring `< 15 km/h` for implicit GPS-only start transitions, and enforcing a **10-minute cooldown**.
* **Overspeed Alerts:** Triggers toast, chime, vibration, and browser notifications (with a 45-second cooldown) when exceeding the active zone, OSM, or custom global limit.

---

## Quick Start & GitHub Pages Deployment

1. **Host on GitHub Pages:**
   * Commit `index.html` to the root (or `docs/`) of your GitHub repository.
   * Enable **Settings → Pages → Deploy from a branch** (`main` / `/root`).
2. **Connect to Your Backend:**
   * Open the deployed URL on your phone or desktop.
   * Tap the **Settings** (`⚙`) icon.
   * Enter your **Google Apps Script `/exec` URL**, **Secret PIN** (e.g., `3977`), **Max Limit (`km/h`)**, and **Polling Interval** (`10s` / `20s` / `30s`).
   * Tap **Save**—settings are stored privately in `localStorage` on each device.
3. **Preview Without a Backend:**
   * Tap **Demo** on the setup banner or inside **Settings** to load a sample NH19/GT Road drive with an 18-minute break and overspeed episode.

---

## Controls & Shortcuts

| Control | Action |
| :--- | :--- |
| **`3D` / `2D`** | Toggle tilted 3D perspective camera vs. flat top-down map |
| **Arrow (`Follow`)** | Recenter and lock camera to vehicle heading |
| **Route Toggle** | Switch between live vehicle follow and full recorded route view |
| **Layers** | Cycle **Dark Vector**, **Street Vector**, and **Satellite** map styles |
| **Sun / Moon** | Switch between **Dark Mode** and **Light Mode** |
| **Bell** | Mute / unmute live Engine & Overspeed notifications |
| **Settings (`⚙`)** | Configure Apps Script endpoint, PIN, limits, and alert toggles |

---

## Local Storage Keys

| Key | Purpose |
| :--- | :--- |
| `brio_tracker_url` | Google Apps Script `/exec` endpoint URL |
| `brio_tracker_key` | Secret PIN / authentication key |
| `brio_tracker_maxspd` | Custom global speed-limit threshold (`km/h`) |
| `brio_tracker_poll` | Live refresh interval (`ms`) |
| `brio_tracker_engalt` / `spdalt` / `sndalt` | Alert & sound/haptic preferences |
| `brio_tracker_alertlog` | Recent 30 live alert events |
| `brio_osm_grid_cache_v1` | Cached OSM Overpass speed-limit lookups |
| `brio_break_geo_cache_v1` | Cached Nominatim break location names |
| `brio_light_mode_v1` / `brio_night_red_mode` | Active visual theme state |

---

## Tech Stack

* **Maps:** MapLibre GL JS `4.7.1` (Carto GL Vector Tiles & Esri World Imagery)
* **Charts:** Chart.js `4.4.3`
* **Styling:** Tailwind CSS (CDN) + Custom CSS Glassmorphism & Spring Keyframes
* **Routing & Geocoding:** OSRM Public Match API, OpenStreetMap Overpass API, Nominatim Reverse Geocoding