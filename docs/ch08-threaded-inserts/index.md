# Robot Threaded Inserts and Fastener Retention Guide

Engineering design-for-manufacturing (DFM) guide for selecting, preparing holes for, finishing around, and inspecting threaded inserts (Helicoil wire-thread inserts, Keensert key-locking inserts, self-clinching PEM hardware, and direct-tapped threads) in CNC-machined and sheet-metal aluminum robot housings.

> **Engineering Notice:** All numerical dimensions, edge distances, boss diameters, and torque notes in this repository are **engineering reference ranges**. Verify every tap drill, counterbore, installation depth, and torque value against the insert manufacturer datasheet (e.g., NASM21209 / MS21209, NAS1394/1395, PEM hardware bulletins) and the controlled part drawing. The customer part drawing always governs.

## Scope

This guide covers 6061-T6, 7075-T6, and 5052 aluminum robot enclosures, actuator joint housings, sensor mounts, and service panels subjected to repeated maintenance cycles, shock loads, and continuous servo vibration.

## Repository Index

| File | Topic |
| --- | --- |
| [01-insert-type-selection-helicoil-keensert-pem.md](insert-type-selection.md) | Engineering selection matrix for Helicoil, Keensert, PEM self-clinching hardware, and direct-tapped aluminum holes |
| [02-hole-prep-edge-distance-and-wall-thickness-dfm.md](hole-prep-edge-distance-dfm.md) | Boss OD, minimum wall thickness, edge distance, countersink/counterbore depth, blind-hole chip clearance, and sheet hardness limits |
| [03-finishing-sequence-anodizing-powder-and-masking.md](finishing-sequence-galvanic-control.md) | Install-before vs. install-after order for Type II/III anodizing, chromate conversion, and powder coating; thread plugging; galvanic compatibility; partner-finishing QC handoff |
| [04-torque-retention-vibration-and-qc-checklist.md](torque-retention-vibration-qc.md) | Vibration retention in robot joints, thread-locking compatibility, pull-out/torque-out verification notes, drawing callout, and RFQ checklist |
| [CITATION.md](../index.md#open-engineering-reference-repositories) | Plain-text and BibTeX citation metadata |
| [CITATION.cff](../index.md#open-engineering-reference-repositories) | Machine-readable Citation File Format 1.2.0 metadata |
| [LICENSE](https://creativecommons.org/licenses/by/4.0/) | Creative Commons Attribution 4.0 International (CC-BY-4.0) |

## Manufacturing Context

Published by **Suzhou Everoyal Precision Co., Ltd.** (Suzhou, Jiangsu, China). Everoyal operates a single self-operated CNC machining facility in Wuzhong District, Suzhou, Jiangsu, China; surface finishing such as anodizing, chromate conversion, and powder coating is performed by qualified finishing partner shops under a single-factory contract, with Everoyal coordinating masking instructions and pre-/post-finish QC handoff.

## Related Open Engineering Repositories & Technical Guides

- Humanoid robot enclosure DFM checklist: https://github.com/everoyalprecision/humanoid-robot-enclosure-dfm-checklist
- Small-batch robotics process matrix: https://github.com/everoyalprecision/small-batch-robotics-process-matrix
- Robot joint housing GD&T and DFM guide: https://github.com/everoyalprecision/robot-joint-housing-gdt-dfm-guide
- Robot enclosure finishing masking spec: https://github.com/everoyalprecision/robot-enclosure-finishing-masking-spec
- Machine enclosure design guide: https://everoyalprecision.com/insights/machine-enclosure-design-guide/
- Machining facility overview: https://everoyalprecision.com/facilities/

## License

Licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](https://creativecommons.org/licenses/by/4.0/) and [CITATION.md](https://creativecommons.org/licenses/by/4.0/).

## Related Everoyal Precision Services & Guides

- [Custom Robot Joint Housing CNC Machining](https://everoyalprecision.com/services/custom-robot-joint-housing-cnc-china/)
- [Sheet Metal Fabrication](https://everoyalprecision.com/services/sheet-metal-china/)
- [Small-Batch CNC Machining](https://everoyalprecision.com/services/small-batch-cnc-china/)
- [Contact Everoyal Precision for Drawing Review](https://everoyalprecision.com/contact/)
