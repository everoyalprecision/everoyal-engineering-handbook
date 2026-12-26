# 01 — O-Ring and Gasket Groove Geometry for IP65/IP67 Robot Housings

> **Engineering reference ranges:** Verify all groove widths, depths, compression percentages, and elastomer durometers against the seal supplier handbook (e.g., ISO 3601-2 / elastomer supplier gland tables) and the controlled part drawing.

## 1. Seal Architecture Selection

| Seal Type | Typical IP Target | Best Fit in Robot Housings | Primary CNC DFM Driver |
| --- | --- | --- | --- |
| Static axial (face) O-ring in machined dovetail or rectangular groove | IP65–IP67 | Access covers, sensor bezels, battery lids, split joint shells | Groove bottom flatness, continuous contour toolpath, corner radius >= 3x cord diameter |
| Static radial (bore/piston) O-ring | IP66–IP67 | Cylindrical actuator caps, wrist/ankle joint end-bells | Bore concentricity, lead-in chamfer (15–20 deg), burr-free cross-holes |
| Die-cut flat elastomer gasket (silicone, EPDM, FKM, microcellular urethane) | IP65 | Large rectangular electrical cabinets, low-clamp-force sheet/plate lids | Uniform bolt pitch, compression limiter/hard-stop boss, flat mating flange |
| Formed-in-place gasket (FIPG / dispensed silicone) | IP65–IP67 | Complex 3D perimeter ribs with tight flange width | Consistent land width (>= 3.0 mm reference), clean degreased surface, no sharp steps |

## 2. Static Axial O-Ring Groove Reference Parameters

For standard static face seals using 70 Shore A NBR, EPDM, FKM, or silicone O-rings (engineering reference ranges; verify on part drawing and seal supplier spec):

| Parameter | Typical Engineering Reference Range | DFM Note |
| --- | --- | --- |
| Static squeeze (compression) | 15% to 25% of cord cross-section (CS) | Below 15% risks low-pressure weeping; above 30% increases cover warp on thin-wall aluminum lids |
| Maximum gland fill | 70% to 85% of groove cross-sectional area | Leave volume for elastomer thermal expansion and fluid swell; never design for full cavity fill |
| Groove width (rectangular static face) | 1.30x to 1.45x nominal CS | Wider than CS to allow lateral deformation under compression |
| Groove depth (static face) | 0.75x to 0.85x nominal CS | Set to achieve target squeeze at metal-to-metal flange closure |
| Bottom internal corner radius | 0.25 mm to 0.80 mm (per CS) | Match standard bull-nose or corner-radius endmill to avoid custom tooling |
| Top edge break / deburr | 0.10 mm to 0.25 mm max | Prevent cutting the elastomer during assembly while keeping full seating land |
| Minimum centerline bend radius (plan view) | >= 3x nominal CS (prefer >= 4x CS) | Tighter corners cause O-ring bunching and local over-compression |
| Groove wall draft (if required) | 0 deg to 5 deg | Straight walls are standard for CNC milling; keep wall taper symmetrical |

### Common Cord Diameters in Robot Enclosures

| Nominal CS (mm) | Reference Groove Depth (mm) | Reference Groove Width (mm) | Typical Flange Width Allowance |
| --- | --- | --- | --- |
| 1.78 (AS568-0xx) | 1.35–1.45 | 2.35–2.55 | >= 5.5 mm |
| 2.00 (ISO 3601 metric) | 1.50–1.65 | 2.65–2.85 | >= 6.0 mm |
| 2.62 (AS568-1xx) | 2.00–2.15 | 3.45–3.70 | >= 7.5 mm |
| 3.53 (AS568-2xx) | 2.70–2.90 | 4.65–5.00 | >= 10.0 mm |

*All values are engineering reference ranges; confirm exact tolerances against the elastomer supplier table and worst-case stack-up on the part drawing.*

## 3. Metal-to-Metal Hard Stop & Bolt Pitch

1. **Always design metal-to-metal closure outside or inboard of the groove.** Elastomer compression should be governed by machined flange contact, not fastener torque alone.
2. **Place bolts outside the seal perimeter** whenever flange space allows. If a bolt must pass inside the wet zone, add a captive sealing washer or separate boss O-ring and call out the spotface finish on the drawing.
3. **Bolt pitch reference for thin aluminum covers (3–6 mm lid thickness):** keep center-to-center fastener spacing within 35–55 mm along straight spans, and add a fastener near each corner radius to prevent flange bowing between bolts.
4. **External vs. internal pressure side:** For IP67 immersion (external water pressure), seat the O-ring against the **inner groove wall** (inner diameter of groove slightly smaller than O-ring ID, or groove OD matched to O-ring OD for internal pressure) so pressure assists seating rather than unseating the cord.

## 4. Radial Seal Lead-In Chamfers

For cylindrical actuator end-caps and sensor barrels:
- Specify a **15 deg to 20 deg lead-in chamfer** on the mating bore mouth with surface roughness Ra <= 0.8 um to 1.6 um (reference range).
- Ensure chamfer start diameter clears the uncompressed O-ring OD by at least 0.5 mm.
- Eliminate sharp intersections where set-screw holes, vent ports, or keyways cross the seal installation path.
