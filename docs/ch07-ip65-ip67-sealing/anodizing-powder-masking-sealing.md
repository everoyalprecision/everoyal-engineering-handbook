# 03 — Anodizing, Powder Coating, and Masking on Sealing Faces

> **Engineering reference ranges:** Coating buildup and masking zones must be explicitly indicated on the part drawing (cross-hatched or color-coded masking view). Confirm exact film thickness tolerances with the finishing specification (e.g., MIL-A-8625F / ISO 7599).

## 1. Finish Compatibility on Sealing Surfaces

| Surface Finish | On O-Ring Groove Floor / Mating Land? | Engineering Guidance |
| --- | --- | --- |
| Type II sulfuric anodizing (approx. 5–25 um total thickness) | Generally acceptable for static IP65/IP67 seals | Provides corrosion protection in outdoor/wet robot service; check buildup impact on narrow groove width and sealing-face Ra |
| Type III hardcoat anodizing (approx. 25–60 um, verify spec) | Use with caution; verify Ra and groove width | Thicker hardcoat increases surface roughness slightly and narrows groove width by approx. 1.0x total film thickness (0.5x per wall); hone or mask if drawing requires Ra <= 0.8 um |
| Chromate / TCP clear conversion (MIL-DTL-5541) | Acceptable for conductive EMI + environmental seals | Negligible dimensional buildup; preferred when the mating flange also requires electrical grounding / EMI gasket continuity |
| Powder coating (approx. 50–120 um typical) | **Mask off sealing grooves and mating lands** | High thickness variation, orange-peel texture, and heavy edge buildup at groove corners prevent reliable metal-to-metal closure and O-ring squeeze control |

## 2. Dimensional Buildup Rules for Anodized Grooves

Per general anodizing dimensional-change rules (approx. 50% penetration into the aluminum substrate and 50% outward buildup, varying with alloy and bath):
- **Groove depth change:** Approximately neutral to +0.5x film thickness if both the top flange and groove floor are anodized equally (differential change is small unless one surface is masked).
- **Groove width narrowing:** Each sidewall builds outward by approx. 0.5x film thickness T, so total groove width narrows by approximately **1.0x T**.
- **Rule of thumb:** If Type III hardcoat (e.g., 50 um nominal) is applied inside a narrow 2.35 mm groove, pre-machine the groove slightly wider (or mask the groove if corrosion protection is handled by chromate conversion) and state **pre-plate vs. post-plate dimensions** explicitly on the drawing.

## 3. Masking Keep-Out Rules for Powder-Coated Robot Housings

1. **Keep powder coating at least 1.5 mm to 3.0 mm away** from the outer edge of the O-ring groove and metal-to-metal contact land.
2. **Never terminate a powder-coat masking tape edge inside the O-ring groove** or directly across the metal-to-metal flange seating ring—tape-edge paint ridges lift the lid and reduce O-ring squeeze.
3. **Combined anodize + powder workflow:** For outdoor mobile robots, apply chromate conversion or Type II anodizing across the full part for corrosion resistance, then mask the sealing flange and O-ring groove prior to powder coating the exterior cosmetic surfaces.
4. **Racking points:** Call out allowable anodizing/powder racking holes (e.g., non-critical threaded holes or hidden internal bosses) on the drawing so rack contact marks never land on a sealing face.

## 4. Single-Factory Contract & Partner-Finishing QC Handoff

Suzhou Everoyal Precision Co., Ltd. machines aluminum housings at its sole self-operated CNC facility in Wuzhong District, Suzhou, Jiangsu, China, and coordinates anodizing, conversion coating, and powder coating through qualified finishing partner shops under a single-factory contract. To avoid finish-stage rejects on IP65/IP67 housings:
- **Pre-finish checkpoint (at machining facility):** Verify groove width/depth, flange flatness, Ra, and burr-free edges before parts leave the machining floor; record pre-finish critical dimensions when tight tolerances depend on coating buildup.
- **Masking travelers:** Attach a visual masking map showing masked grooves, grounding pads, and allowable rack holes to the finishing work order.
- **Post-finish incoming QC (back at machining facility):** Inspect for mask bleed, tape adhesive residue, rack marks on sealing lands, and post-finish groove width/flatness before final packing or assembly.
