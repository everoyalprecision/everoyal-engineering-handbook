# 04 — Torque Retention, Vibration Control, and QC Checklist

> **Engineering reference ranges:** Final fastener preload, threadlocker selection, and pull-out/torque-out acceptance thresholds must be validated by the customer engineering team for the specific robot load spectrum and documented on the controlled assembly drawing.

## 1. Vibration Retention in Robot Joints & Mobile Platforms

Continuous servo torque reversals, harmonic-drive vibration, and wheel/foot impacts cause standard fasteners to back out unless retention is engineered into the joint:

| Retention Method | Compatibility with Inserts | Practical Engineering Note |
| --- | --- | --- |
| **Screw-lock (prevailing-torque) Helicoil** | Built-in deformed grip coil | Eliminates liquid threadlocker curing steps; verify mating screw class and apply anti-seize/dry-film lube to prevent stainless-on-stainless galling |
| **Anaerobic liquid threadlocker** (e.g., medium-strength blue removable / high-strength red permanent) | Compatible with free-running Helicoil, Keensert, and PEM | Note that stainless steel is a **passive metal**; specify primer/activator or primerless formulation and allow full cure time before dynamic testing |
| **Mechanical locking hardware** (Nord-Lock wedge washers, patch-coated screws) | Compatible with all insert types | Useful on field-serviceable battery/sensor covers where liquid chemical mess is undesirable |
| **Keensert key-locking retention** | Locks insert to parent aluminum; pair with screw retention | Prevents the insert itself from backing out during service; still pair with appropriate screw retention under cyclic vibration |

## 2. Preventing Stainless-on-Stainless Galling

When driving a 304/316 stainless steel socket-head cap screw into a 304 stainless Helicoil or 303 stainless Keensert:
- Avoid high-speed power drivers during final rundown.
- Specify dry-film lubricant (MoS2 / PTFE) on screw-lock inserts or approved assembly lubricant/threadlocker on mating screws (and adjust assembly torque for lubricated friction factor per engineering calculation).

## 3. Incoming QC & Hardware Verification Checklist

- [ ] **Parent thread verification (pre-install):** Check STI or Keensert parent threads with calibrated GO/NO-GO thread plug gauges before finish and after finish (prior to insert installation).
- [ ] **Insert recess depth:** Verify every installed insert sits below the mating face (0.75–1.5 pitches for Helicoil; flush to 0.25–0.50 mm below for Keensert) with zero proud coils or raised burrs.
- [ ] **Tang removal & accountability (tanged Helicoils):** Confirm every tang is cleanly snapped off and accounted for, especially in blind holes near electronics or optical cavities.
- [ ] **Post-install thread gauging:** Verify final internal thread with standard metric/imperial GO/NO-GO plug gauges (for free-running inserts) or controlled mating gage screw (for screw-lock inserts).
- [ ] **Keensert key check:** Visually verify all locking keys are driven cleanly flush without cracking the surrounding aluminum boss or distorting nearby sealing grooves.
- [ ] **PEM flushness & flatness check:** Verify self-clinching nuts sit flush on the installation face with no sheet bowing around narrow edges; if destructive push-out/torque-out verification is required, specify a dedicated witness coupon in the RFQ.

## 4. Drawing Callout & RFQ Checklist

Before releasing a drawing with threaded inserts for RFQ, confirm the drawing explicitly states:
1. **Exact insert part number or standard callout** (e.g., M4x0.7 x 1.5D tangless 304 SS wire-thread insert, or specific Keensert / PEM part number), plus whether equivalents are permitted.
2. **Free-running vs. screw-lock** requirement.
3. **Install-before vs. install-after finish** sequence (mandatory when anodizing or powder coating is called out).
4. **Masking requirement** for Type III hardcoat or powder-coated holes.
5. **Hardware supply responsibility** (supplier-sourced commercial equivalent vs. customer-consigned brand hardware).
