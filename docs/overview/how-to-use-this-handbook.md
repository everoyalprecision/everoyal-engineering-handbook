# How to Use This Handbook

This handbook is organized around the exact decisions mechanical engineers and hardware sourcing teams face when moving a robot assembly from CAD to quoted, inspected small-batch hardware.

## Recommended Workflow Before Releasing an RFQ

1. **Choose the right process mix first**: Start with [Chapter 2 — Small-Batch Robotics Process Matrix](../ch02-process-matrix/index.md) to decide which parts belong in CNC machining, sheet metal, vacuum casting, 3D printing, or rapid tooling.
2. **Audit enclosure & shell DFM**: Run through [Chapter 1 — Humanoid Robot Enclosure DFM](../ch01-enclosure-dfm/enclosure-dfm-checklist.md) before freezing shell splits, wall thicknesses, and datum schemes.
3. **Lock down high-precision interfaces**:
   - For actuator and joint housings, apply [Chapter 3 — Bearing-Bore Datums](../ch03-joint-housing-gdt/bearing-bore-datums.md) and [Secondary Finish Stock](../ch03-joint-housing-gdt/finish-stock-allowance.md).
   - For sheet-metal panels bolted onto machined frames, check [Chapter 5 — Sheet-Metal to CNC Interfaces](../ch05-sheet-metal-cnc/sheet-metal-to-cnc-interface.md).
   - For outdoor or washdown housings, review [Chapter 7 — IP65/IP67 Sealing & Gasket DFM](../ch07-ip65-ip67-sealing/o-ring-gasket-groove-geometry.md).
   - For aluminum threads and structural fasteners, review [Chapter 8 — Threaded Inserts & Fastener Retention](../ch08-threaded-inserts/insert-type-selection.md).
4. **Define finishing keep-outs before quoting**: Use [Chapter 4 — Masking Legend & Keep-Outs](../ch04-finishing-masking/masking-legend-and-keepouts.md) so datum faces, bearing bores, and sealing grooves are explicitly protected before anodizing or powder coating.
5. **Agree the FAI package on the purchase order**: Use [Chapter 6 — FAI Delivery Pack Structure](../ch06-fai-pack/fai-delivery-pack-structure.md) to align ballooned drawings, inspection setup, and material/finish traceability before cutting metal.

## Document Authority

- Every numerical guideline in this handbook is a starting point for engineering review, not a substitute for a released 2D drawing.
- Where a customer drawing, tolerance block, or purchase-order note differs from this handbook, the customer drawing governs.

## Related Everoyal Precision Resources

- [RFQ Drawing Checklist](https://everoyalprecision.com/rfq-checklist/)
- [DFM & First Article Inspection](https://everoyalprecision.com/dfm-first-article/)
- [ISO 2768 Tolerance & Cost Guide](https://everoyalprecision.com/insights/iso-2768-tolerance-cost/)
- [Contact Everoyal Precision for Drawing Review](https://everoyalprecision.com/contact/)
