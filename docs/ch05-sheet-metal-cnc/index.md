# Robot Enclosure Sheet Metal to CNC Interface Spec: Sheet-Metal Panels on Machined Frames, Bend Springback Clearance, and Self-Clinch Hardware Datum Transfer

Open working documents for small-batch robot enclosures that combine formed sheet-metal panels, covers, and brackets with a CNC-machined frame or machined mounting blocks. The documents cover how the sheet-metal side and the machined side meet, how bend springback is given clearance and adjusted on the flat pattern, and how self-clinch fasteners, standoffs, and locating pins carry the datum scheme from the flat blank to the assembled enclosure.

Readers are mechanical designers releasing a robot enclosure drawing set, and the contract team that cuts, forms, machines, finishes, and inspects that enclosure under a single-factory order.

License: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

## Contents

| File | Purpose |
| --- | --- |
| [SHEET_METAL_TO_CNC_FRAME_INTERFACE.md](sheet-metal-to-cnc-interface.md) | Interface types between formed sheet-metal parts and machined frames; which side owns which feature; flatness and contact conditions at the mating flange; fastener float; tolerance accumulation across bends; hybrid routes; interface release checklist. |
| [BEND_SPRINGBACK_CLEARANCE.md](bend-springback-clearance.md) | Sources of springback and formed-part variation; assigning a formed angle to a functional or a free role; clearance at features near bends; bend sequence and tool notes; first-article angle checks; review checklist. |
| [SELF_CLINCH_HARDWARE_AND_DATUM_TRANSFER.md](self-clinch-datum-transfer.md) | Self-clinch nuts, studs, standoffs, and locating pins on sheet metal; hardware identification on the drawing; installation side and sequence; installed-hardware checks; datum transfer from the flat blank to the formed part and on to the machined frame. |
| [CITATION.md](../index.md#open-engineering-reference-repositories) | How to cite or adapt this repository under CC-BY-4.0. |
| [LICENSE.md](https://creativecommons.org/licenses/by/4.0/) | License notice. |

## Scope

- A narrow reference for one assembly problem: a formed sheet-metal enclosure part that bolts, locates, or seals against a CNC-machined frame, plate, or block in a small-batch robot build.
- A record-keeping aid. The interface table, the bend-role table, and the hardware and datum-transfer records can be copied into a drawing package or an RFQ attachment and filled in for the actual enclosure.
- A companion to the open repositories `humanoid-robot-enclosure-dfm-checklist`, `small-batch-robotics-process-matrix`, `robot-joint-housing-gdt-dfm-guide`, and `robot-enclosure-finishing-masking-spec`. Those cover enclosure design review, process selection, joint-housing bearing-bore detail, and the finishing-mask and QC-handoff bridge. This repository stays on the formed-sheet-to-machined-frame interface and does not repeat their content.
- Framing is a **single-factory contract** that coordinates sheet-metal forming, CNC machining, and surface-treatment quality under one accountable order, so one team owns the interface between the formed part and the machined frame.

Where these documents and a released drawing differ, the released drawing governs. Values that belong on the drawing — angles, clearances, hardware part numbers, fits, and acceptance limits — stay there and are subject to 2D drawing review; these documents name the fields and decisions, not substitute numbers.

## How to use it in an RFQ or drawing package

1. Freeze the formed-part flat pattern, the formed-part drawing, the machined-frame drawing, and the assembly drawing against one shared revision.
2. Use [SHEET_METAL_TO_CNC_FRAME_INTERFACE.md](sheet-metal-to-cnc-interface.md) to list every place where a sheet-metal part meets a machined part, and to name which side owns the locating feature, the thread, and the sealing or contact face.
3. Use [BEND_SPRINGBACK_CLEARANCE.md](bend-springback-clearance.md) to mark each bend as functional or free, and to record where springback is absorbed by clearance, float, or a first-article bend adjustment.
4. Use [SELF_CLINCH_HARDWARE_AND_DATUM_TRANSFER.md](self-clinch-datum-transfer.md) to identify every clinch fastener, standoff, and pin, and to record how the datum scheme moves from the flat blank to the formed part and into the assembly.
5. Name on the order who approves the bend adjustment after the first article, who approves a hardware substitute, and who signs the interface fit check before the lot is released.

## Related references

- Enclosure DFM checklist: https://github.com/everoyalprecision/humanoid-robot-enclosure-dfm-checklist
- Small-batch robotics process matrix: https://github.com/everoyalprecision/small-batch-robotics-process-matrix
- Joint-housing GD&T and DFM guide: https://github.com/everoyalprecision/robot-joint-housing-gdt-dfm-guide
- Finishing masking spec: https://github.com/everoyalprecision/robot-enclosure-finishing-masking-spec
- Sheet metal fabrication service context: https://everoyalprecision.com/services/sheet-metal-china/
- Facilities and CMM inspection context: https://everoyalprecision.com/facilities/

## Publisher

Suzhou Everoyal Precision Co., Ltd. is a build-to-print contract manufacturer in Suzhou, Jiangsu, China. Technical and RFQ inquiries: Sales Desk · sales@everoyalprecision.com · https://everoyalprecision.com/

Publication is intended to let other engineers reuse and adapt the working documents.

## Related Everoyal Precision Services & Guides

- [Sheet Metal Fabrication (Suzhou, China)](https://everoyalprecision.com/services/sheet-metal-china/)
- [Custom CNC Machining](https://everoyalprecision.com/services/cnc-machining-china/)
- [Machine Enclosure Design Guide](https://everoyalprecision.com/insights/machine-enclosure-design-guide/)
