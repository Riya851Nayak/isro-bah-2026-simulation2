# A2I-WaveShield: High-Speed Hybrid Wavefront Sensor & Adaptive Optics Pipeline

Developed as an advanced algorithmic solution for **ISRO Bharatiya Antariksh Hackathon 2026 (Problem Statement 09)**. This framework provides real-time atmospheric turbulence characterization and wavefront phase reconstruction under strict sub-millisecond timelines.

---

## 💡 Core Innovation & Overview

Traditional Shack-Hartmann Wavefront Sensor (SH-WFS) processing chains rely on standard pixel blob detectors which drastically slow down or fail under noisy, blurred, or low-contrast time-series astronomical data. 

**A2I-WaveShield** completely re-engineers this pipeline:
1. **Spatial Grid Detection Engine:** Uses an optimized neural network (YOLOv8-Nano Core) to natively filter image noise and pinpoint sub-aperture spot centroids $(X_c, Y_c)$ instantaneously.
2. **Hybrid Physics Layer:** Offloads heavy mathematical multi-point calculations to a pre-compiled low-level C-Engine linked via Python C-Extensions (`ctypes`), completely bypassing interpretation delays.
3. **Hardware-Aligned Output:** Directly maps physical lenslet positions to Deformable Mirror (DM) layouts using **Fried Geometry**, ensuring the loop executes well under ISRO's critical **10 ms** constraint.

---

## 🛠️ System Architecture Diagram

The execution flow runs sequentially across the following modular layers:

```text
[ Raw Time-Series Frames (.bmp) ] ──► Ingested via science-grade camera
                │
                ▼
   [ Django Backend Gateway ] ───► Coordinates file stream payloads
                │
                ▼
   [ Object Detection Core ]  ───► Extracts Centroid Coordinates (Xc, Yc)
                │
                ▼
   [ Low-Level Math Module ]  ───► Runs Zernike Polynomial Phase Maps (C-Engine)
                │
                ▼
 [ Deformable Mirror Mapping ]───► Generates Actuator Stroke Grid Maps (Fried Geometry)
                │
                ▼
  [ Interactive Dashboard ]   ───► Renders live Turbulence Heatmaps (r0, t0 Logs)

🚀 Key Features
Noise-Resilient Centroiding: Neural network grids extract spot centers accurately even during intense atmospheric disruptions.
Hybrid Execution for Speed: Offloads matrix calculations to low-level compiled C environments to maintain sub-millisecond processing latencies (~2.5ms).
Fried Geometry Actuator Mapping: Perfectly maps wavefront fields into explicit Deformable Mirror adjustment instructions A(x_i, y_i), neutralizing inter-actuator physical crosstalk.
Statistical Parameter Logging: Real-time extraction of the Fried Parameter (r0) and Coherence Time (t0) to monitor changing turbulence strength.
