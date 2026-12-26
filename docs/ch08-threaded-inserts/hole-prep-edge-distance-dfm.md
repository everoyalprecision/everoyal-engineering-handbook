# 02 — Hole Prep, Edge Distance, and Wall Thickness DFM

> **Engineering reference ranges:** All values below are general DFM planning ranges for M3–M8 hardware in 6061-T6 / 7075-T6 / 5052 aluminum. Verify exact tap drill sizes, STI tap pitch diameters, counterbore depths, and minimum edge distances against the insert manufacturer datasheet and part drawing.

## 1. Boss OD, Wall Thickness, and Edge Distance Guidelines

| Insert Type | Recommended Min. Boss OD (Reference) | Min. Edge Distance (Centerline to Free Edge) | Key Structural Risk if Undersized |
| --- | --- | --- | --- |
| Direct-tapped aluminum (M3–M8) | >= 2.0x nominal screw D | >= 1.5x nominal screw D | Thread stripping or wall bulging under clamp load |
| Helicoil (M3–M8, 1.5D length) | >= 2.0x to 2.2x nominal screw D (min. ~1.5–2.0 mm radial wall outside STI tap major dia) | >= 1.5x to 2.0x nominal screw D | Boss cracking during STI tapping or fastener preload |
| Keensert (thin-wall / heavy-duty) | >= 2.5x to 3.0x nominal screw D (verify outer thread major dia + wall allowance) | >= 2.0x to 2.5x nominal screw D | Driving locking keys splits thin aluminum walls or distorts adjacent O-ring grooves |
| PEM self-clinching nut (in 5052-H32) | N/A (sheet panel) | Per PEM datasheet (typically >= 1.5x–2.0x mounting hole dia) | Edge bulging / bowing of sheet perimeter during arbor press clinching |

## 2. Blind-Hole Depth, Countersink, and Chip Clearance

Blind holes in CNC-machined robot housings are the #1 source of broken STI taps and proud (non-recessed) inserts:

1. **Drill depth vs. insert nominal length:**
   - For a **1.5D Helicoil**, allow **nominal insert length + 2.5 to 3.5 full thread pitches** for bottoming STI tap lead + chip clearance (verify exact Q-dimension from manufacturer table).
   - If using standard plug taps instead of bottoming taps, add additional drill depth to clear the chamfered lead threads.
2. **Entry countersink (chamfer):**
   - Machine a **120 deg (or 90 deg per spec) entry countersink** to approx. STI tap major diameter + 0.25–0.50 mm before tapping. This prevents burrs from raising the mating face and guides the insert installation mandrel cleanly.
3. **Recess depth below mating face:**
   - Install Helicoils **0.75 to 1.5 pitches below the housing surface** (reference range) so the top coil never protrudes above a sealing flange or datum pad.
   - Install Keenserts flush to **0.25–0.50 mm below the surface** (verify manufacturer counterbore depth) before driving the locking keys.
4. **Through-hole vs. blind-hole preference:** Whenever ingress protection (IP65/IP67) does not forbid it, prefer through-holes for easier chip evacuation, simpler STI tapping, and reliable tang verification.

## 3. Sheet-Metal Hardness & Alloy Limits for PEM Hardware

- Self-clinching nuts rely on the host aluminum being **softer** than the clinching ring so the aluminum cold-flows into the undercut.
- **5052-H32** and **6061-T4** accept standard stainless-steel or carbon-steel PEM hardware cleanly.
- **6061-T6** is near the upper hardness boundary for standard stainless PEM inserts—verify the exact PEM series maximum sheet hardness rating (e.g., HRB 70 vs. HRB 80) and specify hardened stainless or alloy-steel clinch nuts when clinching into T6 temper.
- **7075-T6** is too hard for standard self-clinching nuts and will crack or fail push-out; use machined bosses with Helicoil or Keensert instead.
