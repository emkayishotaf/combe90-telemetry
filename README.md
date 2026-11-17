# Combe 90 Engineering — 3D IoT Fuel Telemetry & Digital Twin

An interactive 3D WebGL digital twin and forecourt telemetry suite engineered for **Combe 90 Engineering (Pty) Ltd** (South Africa).

Designed for B2B commercial fuel depots, retail forecourts, and mining bulk storage (SABS 089-2 and SANS 10089 compliant).

---

## 🌟 Key Features

* **Interactive Three.js 3D Digital Twin:**
  * Real-time 3D cylindrical underground storage tank (UST) with dished end-caps and reinforcing ribs.
  * Orbit, pan, and zoom controls with smooth camera transitions (Side Cutaway, Isometric 3D, Forecourt Top-Down).
  * 3D Hotspot quick focus: Magnetostrictive probe, Submersible Turbine Pump (STP), and Interstitial Leak Detection sump.
  * Dynamic 3D fluid mesh that physically reacts to refueling, leaks, and water ingress.
  * CAD structural wireframe inspection mode.

* **Multi-Tank Switcher (Stitch UI):**
  * **UST-01:** Main Logistics Diesel 50ppm (50,000 L)
  * **UST-02:** Auxiliary Fleet Diesel 50ppm (45,000 L)
  * **UST-03:** Forecourt Unleaded Petrol 95 (40,000 L)
  * **AST-04:** Bulk Heavy Fuel Oil (100,000 L)

* **Automatic Tank Gauging (ATG) & Telemetry:**
  * Magnetostrictive dual-float probe simulation (fuel product float + bottom water float at ±0.1mm resolution).
  * Temperature Compensation (TC volume normalized to 15°C per ASTM standards).
  * 24-hour Dip History Sparkline Trend chart.

* **Forecourt Dispenser Stream:**
  * Live simulated RFID Automated Vehicle Identification (AVI) and driver authorization feed (GIR terminal protocol).

* **Forecourt Simulator Toolbar:**
  * ⛽ **Simulate Vehicle Refuel:** Dispenses fuel and logs RFID transaction.
  * ⚠️ **Trigger Water Ingress Alert:** Simulates water accumulation above the 25mm safety limit (prompts fuel polishing).
  * 🚨 **Simulate Off-Hours Siphoning:** Simulates unauthorized tank level drop with instant alarm borders and negative variance.
  * 🔊 **Synthesized Web Audio FX:** Real-time tactile telemetry sound effects via the Web Audio API.

---

## 🚀 Getting Started

Simply open `index.html` in any modern web browser (Chrome, Safari, Edge, Firefox):

```bash
open index.html
```

Or serve via any static HTTP server:

```bash
# Using Node
npx serve .
# Or Python
python3 -m http.server 8080
```

---

## 🛡️ License & Attribution

Developed as a technical demonstration portfolio for **Combe 90 Engineering (Pty) Ltd** | Level 1 B-BBEE.
