# 01 — Insert Type Selection: Helicoil, Keensert, PEM, and Direct-Tapped Holes

> **Engineering reference ranges:** Confirm insert series, thread class, and load capacity against the insert manufacturer catalog and the controlled part drawing.

## 1. Selection Matrix for Aluminum Robot Housings

| Fastener Interface | Typical Substrate | Relative Pull-Out & Wear Resistance | Min. Boss / Wall Footprint | Typical Robotics Use Case | Key DFM Watch-Out |
| --- | --- | --- | --- | --- | --- |
| **Direct-tapped hole** (cut or form tap) | 6061-T6, 7075-T6 (thick wall >= 2.0D) | Low-to-moderate; wears out under repeated service cycles | Smallest | Non-structural PCB standoffs, rarely removed sensor brackets, light covers | High galling risk with stainless screws; requires >= 1.5D–2.0D engagement in 6061-T6 |
| **Helicoil** (free-running or screw-lock wire-thread insert, 304 SS) | 6061-T6, 7075-T6, cast aluminum | High wear resistance; distributes load evenly across flank threads | Compact (approx. 1.8D–2.2D boss OD) | Access panels, actuator covers, battery trays, repeated field-service covers | Requires dedicated STI tap; tang break-off and removal verification in blind holes (or specify tangless inserts) |
| **Keensert** (solid key-locking insert, 303 SS or alloy steel) | 6061-T6, 7075-T6 (structural bosses) | Very high pull-out and torque-out resistance; mechanically locked against rotation | Largest (approx. 2.5D–3.0D boss OD) | High-torque robot arm joints, reducer mounting rings, payload interfaces, field-repairable structural mounts | Larger parent tap drill requires generous edge distance and wall thickness; never drive keys into thin walls |
| **PEM self-clinching nuts / studs / standoffs** | 5052-H32, 6061-T4 (soft sheet/plate, typically <= HRB 70–80 depending on series) | High push-out/torque-out in thin sheet | Thin sheet (approx. 0.8–3.2 mm reference) | Sheet-metal electronics trays, internal brackets, thin aluminum covers | **Do not clinch standard steel/SS PEM nuts into 7075-T6 or hard-anodized 6061-T6**—substrate must be softer than hardware to cold-flow into undercut |

## 2. Quick Decision Rules

1. **Repeated assembly/disassembly (> 5–10 service cycles in aluminum):** Specify **Helicoil** (or tangless wire-thread insert) rather than direct-tapped aluminum threads.
2. **High-load structural joints or safety-critical payload mounts:** Specify **Keensert** (heavy-duty or thin-wall series matched to boss OD) when positive mechanical anti-rotation keys are needed.
3. **Thin sheet-metal panels (< 3.0 mm):** Use **PEM self-clinching** hardware in 5052-H32 (or annealed/T4 temper), or switch to machined bosses if the part is CNC-milled from 6061-T6 / 7075-T6 plate.
4. **Tangless wire-thread inserts in blind electronics cavities:** Strongly recommended whenever a loose broken-off tang could short-circuit nearby motor drives, encoders, or battery cells.
