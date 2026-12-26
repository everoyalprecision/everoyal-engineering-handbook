# 04 — Incoming Inspection and RFQ Drawing Checklist for Sealed Robot Housings

Use this checklist before releasing drawings for RFQ and when defining incoming quality control (IQC) acceptance criteria for IP65/IP67 machined housings.

## 1. Drawing Callout Checklist (Before RFQ)

- [ ] **Ingress target stated:** Explicitly specify IP65, IP66, or IP67 (IEC 60529) and whether the part will undergo pressure-decay, vacuum-decay, or immersion testing at assembly.
- [ ] **Seal part number & elastomer called out:** Reference the O-ring size (AS568 / ISO 3601) or gasket drawing, durometer, and material so groove dimensions can be cross-checked during DFM review.
- [ ] **Groove dimensions with explicit tolerances:** Width, depth, bottom corner radius, and top edge break clearly dimensioned (avoid relying solely on general block tolerances for groove depth).
- [ ] **Surface roughness & lay symbol:** Ra limit specified on both the groove floor and the mating cover face, with lay direction note ("concentric / parallel to seal path; no radial tool marks").
- [ ] **Flange flatness GD&T:** Flatness callout on the mating flange relative to datum structure, matching cover stiffness.
- [ ] **Pre-finish vs. post-finish dimension rule:** State clearly whether listed tolerances apply before or after anodizing/coating.
- [ ] **Visual masking map:** Masking boundaries for powder coating, anodizing, and EMI grounding pads shown on a dedicated sheet or hatched view, including allowed racking points.

## 2. Machining & Post-Finish Inspection Methods

| Feature | Recommended Inspection Method | Practical QC Note |
| --- | --- | --- |
| Groove width & position | CMM probing or calibrated pin/gauge blocks | Check at multiple points around perimeter and at corner radii |
| Groove depth | Depth micrometer or CMM | Measure relative to the immediate adjacent metal-to-metal mating land |
| Flange flatness | CMM or calibrated granite surface plate + feeler/dial indicator | Check unclamped (free state) unless drawing specifies restrained condition |
| Surface roughness (Ra) | Stylus profilometer | Measure **perpendicular** to the primary machining lay to capture true peak-to-valley risk |
| Visual defects (burrs, scratches, mask bleed) | Low-magnification visual check under oblique lighting | Reject any transverse scratch crossing the sealing band |
| Leak-test readiness (optional assembly check) | Dry air pressure-decay or submersion fixture (per customer spec) | Confirm test pressure, dwell time, and allowable decay rate in the RFQ if supplier-side leak testing is requested |

## 3. Minimal RFQ Data Package

Include the following files when requesting a DFM review and quotation:
1. **3D CAD:** STEP (AP214 or AP242) of both the housing and mating cover (or interface envelope).
2. **2D PDF Drawing:** Complete GD&T, Ra/lay symbols, thread callouts, finish spec, and masking diagram.
3. **Material & Finish Spec:** Exact alloy/temper (e.g., 6061-T6, 7075-T6), finish standard (e.g., MIL-A-8625 Type II Class 2 Black), and any secondary hardware (threaded inserts, dowel pins).
4. **Inspection & Packaging Notes:** Required inspection report scope (critical dimensions, material cert, finish cert) and protective packaging requirements for cosmetic/sealing faces.
