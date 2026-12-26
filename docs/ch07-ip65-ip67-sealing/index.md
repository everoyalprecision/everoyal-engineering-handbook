# Robot Housing IP65/IP67 Sealing and Gasket DFM Specification

Engineering design-for-manufacturing (DFM) reference for static O-ring grooves, formed-in-place or die-cut gasket lands, CNC toolpath lay control, anodizing/powder-coating masking keep-outs, and incoming inspection packages on machined aluminum robot housings targeting IEC 60529 IP65 or IP67 ingress protection.

> **Engineering Notice:** All numerical values in this repository are **engineering reference ranges**. Verify every groove dimension, squeeze ratio, surface roughness target, and masking boundary on the controlled part drawing and against the selected elastomer or seal supplier datasheet. The customer part drawing always governs.

## Scope

This specification addresses machined aluminum (6061-T6, 7075-T6, 5052) and stainless-steel mating housings used in mobile robots, cobot joints, LiDAR/camera sensor pods, battery boxes, and outdoor/washdown actuators where static face seals or radial seals are required.

## Repository Index

| File | Topic |
| --- | --- |
| [01-o-ring-and-gasket-groove-geometry.md](o-ring-gasket-groove-geometry.md) | Static axial/radial O-ring and flat gasket groove geometry, squeeze, gland fill, corner radii, and fastener pitch |
| [02-surface-finish-toolpath-and-machining-dfm.md](surface-finish-toolpath-dfm.md) | Sealing-land Ra targets, toolpath lay direction, step-over cusp control, deburring, and split-flange flatness |
| [03-anodizing-powder-masking-on-sealing-faces.md](anodizing-powder-masking-sealing.md) | Masking vs. anodizing on sealing grooves, Type II/III buildup effects, powder-coating keep-outs, and partner-finishing QC handoff |
| [04-incoming-inspection-and-rfq-drawing-checklist.md](sealing-inspection-rfq-checklist.md) | Drawing callouts, CMM / roughness / flatness / leak-test readiness, and RFQ data package checklist |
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

Licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](https://creativecommons.org/licenses/by/4.0/) and [CITATION.md](../index.md#open-engineering-reference-repositories).

## Related Everoyal Precision Services & Guides

- [Humanoid Robot Enclosures](https://everoyalprecision.com/services/humanoid-robot-enclosure-china/)
- [Custom CNC Machining](https://everoyalprecision.com/services/cnc-machining-china/)
- [Anodizing Coordination](https://everoyalprecision.com/services/anodizing-china/)
- [Powder Coating Coordination](https://everoyalprecision.com/services/powder-coating-china/)
