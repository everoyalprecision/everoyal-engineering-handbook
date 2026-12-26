# 02 — Surface Finish, Toolpath Lay, and Machining DFM on Sealing Faces

> **Engineering reference ranges:** Surface roughness, flatness, and lay callouts must be specified on the controlled part drawing. Values below are general CNC machining DFM references.

## 1. Surface Roughness Targets by Sealing Surface

| Feature | Reference Ra Target (um) | Why It Matters |
| --- | --- | --- |
| Static O-ring groove bottom (liquid / IP67) | Ra 0.8 to 1.6 | Controls micro-leakage paths under elastomer contact |
| Static O-ring mating lid face | Ra 0.8 to 1.6 | Mating face must match or exceed groove bottom finish |
| Static O-ring groove sidewalls | Ra 1.6 to 3.2 | Secondary contact; avoids tearing elastomer during installation |
| Vacuum or gas-tight sensor housing groove | Ra 0.4 to 0.8 | Tighter finish required for low-viscosity gas sealing |
| Flat die-cut elastomer gasket flange | Ra 1.6 to 3.2 | Mild micro-texture helps prevent gasket extrusion under clamp load |

## 2. Toolpath Lay Direction (Critical Leak-Path Rule)

Surface roughness alone (Ra) does not guarantee an IP67 seal. **Toolpath lay direction** is equally decisive:

- **Preferred lay:** Concentric or perimeter-following contour passes that run **parallel to the seal centerline**. Any micro-cusp stays contained along the seal path rather than bridging across it.
- **Avoid radial or raster cross-scratches:** Linear zig-zag face milling across a rectangular sealing flange creates microscopic channels running perpendicular to the O-ring, allowing capillary weeping under IP67 immersion.
- **No plunge or retract marks inside the groove:** Program helical ramps or arc lead-in/lead-out transitions on the non-critical side wall or outside the primary contact band, never plunging straight down on the groove floor.

## 3. Machining Strategy & Step-Over Control

1. **Dedicated finishing tool:** Reserve a sharp, dedicated carbide endmill (or corner-radius endmill matching the groove bottom fillet) exclusively for the final groove floor and sealing face pass.
2. **Single-pass groove width where practical:** For narrow grooves (2.3–3.5 mm), rough with a smaller cutter and finish the walls + floor in a continuous climb-milling contour pass to avoid a center step seam on the groove bottom.
3. **Flatness across split flanges:**
   - Rough all deep internal pockets before semi-finishing and finishing the sealing flange so residual aluminum plate stress releases before the final skim pass.
   - Reference flange flatness target for IP65/IP67 machined covers: **0.05 mm to 0.10 mm over 150 mm** (engineering reference range; tighten or relax based on lid stiffness and O-ring cross-section).
4. **Thin-wall clamp distortion:** Avoid high side-vise clamping force directly onto thin perimeter walls during the final sealing-face pass; use vacuum plates, low-force toe clamps, or sacrificial fixture tabs so the flange does not spring back out of flatness when unclamped.

## 4. Deburring & Edge Handling

- **Zero hanging burrs** on groove top edges or intersecting fastener holes. A single aluminum sliver trapped under an O-ring will fail an IP67 pressure-decay test.
- Use controlled CNC chamfer milling (0.10–0.20 mm) rather than aggressive hand scraping with rotary deburring blades, which can gouge across the sealing land.
- Protect finished sealing faces with clean protective caps or individual poly sleeves during inter-operation handling and shipment to partner finishing shops.
