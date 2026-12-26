# 03 — Finishing Sequence: Anodizing, Powder Coating, Masking, and Galvanic Control

> **Engineering reference ranges:** The sequence of insert installation relative to anodizing, conversion coating, and powder coating must be stated explicitly in the drawing notes. Installing stainless steel inserts before acid anodizing can ruin an entire batch of housings.

## 1. Mandatory Installation Order by Surface Finish

| Surface Finish | Install Helicoil / Keensert | Install Stainless PEM Hardware | Engineering Reason |
| --- | --- | --- | --- |
| **Type II or Type III Anodizing** (sulfuric acid bath) | **AFTER anodizing** | **AFTER anodizing** (or mask/avoid; clinching after anodize can crack brittle anodic film) | Stainless steel in an aluminum anodizing bath causes severe galvanic attack, burns the aluminum around the hole, and contaminates the acid bath |
| **Chromate / TCP Conversion Coating** (MIL-DTL-5541) | **AFTER conversion coating** (preferred) | **AFTER conversion coating** (preferred; verify conductivity need) | Prevents trapped conversion chemicals inside blind threads and avoids dissimilar-metal staining |
| **Powder Coating** (with bare or chromated aluminum) | **AFTER powder coating** (plug tapped holes before coating) | **BEFORE powder coating** (with thread masking plugs) OR after if clinched into masked bare zone | High-temp silicone plugs protect STI threads during powder cure; installing Helicoil/Keensert after powder prevents powder buildup inside insert threads |

## 2. Thread Masking & Pre-Finish Fit Allowance

1. **Anodizing buildup in STI tapped holes:**
   - Type II anodizing (approx. 5–25 um) generally allows standard STI threads to accept inserts after anodizing if pitch diameter is machined toward the high side of tolerance, **or** if holes are plugged with silicone plugs prior to anodizing.
   - **Type III hardcoat anodizing (approx. 25–60 um)** reduces internal pitch diameter by approx. **2.0x total film thickness** (approx. 50–120 um reduction on pitch diameter). **Always mask STI tapped holes and Keensert parent threads with tight-fitting silicone plugs before Type III hardcoat**, or re-chasing will chip the hardcoat and break taps.
2. **Powder-coating thread plugs:**
   - Plug every threaded hole and counterbore with high-temperature silicone tapered plugs before powder spraying and oven curing.
   - Never rely on post-cure thread re-tapping for STI holes unless explicitly approved—chipped powder flakes inside blind holes contaminate robot actuators and optical assemblies.

## 3. Galvanic Compatibility Between Stainless Inserts and Aluminum

- **304 / 303 stainless steel inserts** in **6061-T6 / 7075-T6 aluminum** are standard in indoor dry robotics with low corrosion risk.
- For **outdoor, washdown, or coastal/marine IP65–IP67 robots**, dissimilar-metal contact between stainless steel and bare aluminum accelerates localized pitting around the boss when moisture enters the thread:
  - Apply **Type II anodizing or chromate conversion** to the parent aluminum threads before insert installation.
  - Specify **cadmium-free barrier coatings**, dry-film lubricant, or an approved **wet-install corrosion-inhibiting sealant/threadlocker** on the insert or mating screw per customer environmental spec.

## 4. Single-Factory Contract & Partner-Finishing QC Handoff

Suzhou Everoyal Precision Co., Ltd. machines parent holes and installs threaded hardware at its sole self-operated CNC facility in Wuzhong District, Suzhou, Jiangsu, China, while anodizing, chromate conversion, and powder coating are performed by qualified finishing partner shops under a single-factory contract. Standard workflow for insert-bearing housings:
1. **Machining & Pre-Finish QC (at machining facility):** Machine housing, tap STI/parent threads, gauge parent threads with STI GO/NO-GO gauges, and log critical hole locations.
2. **Partner Finishing (under Everoyal masking traveler):** Mask specified STI/Keensert holes (mandatory for Type III hardcoat and powder coating) and sealing faces; execute finish.
3. **Post-Finish QC & Hardware Installation (back at machining facility):** Verify finish integrity, clean out any masking residue, verify parent thread gauge fit, install Helicoil/Keensert hardware to specified recess depth, break and count tangs (for tanged inserts), and run final functional GO/NO-GO thread gauging before packing.
