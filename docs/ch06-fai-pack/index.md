# Small-Batch CNC First Article Inspection Pack: FAI Delivery Pack Structure, Ballooned Drawing and Datum Verification, and Material and Finish Traceability Records

Open working documents for the documentation side of a small-batch CNC order for robot housings, covers, brackets, and structural parts. The documents describe how a first article inspection (FAI) delivery pack is assembled and indexed, how a ballooned drawing is prepared and how the datum scheme on it is verified before any result is recorded, and how material and surface-treatment records are tied back to the parts they cover.

Readers are mechanical and quality engineers who release a drawing set and later receive a first-article pack, and the contract team that machines, finishes, and inspects those parts under a single-factory order.

License: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

## Contents

| File | Purpose |
| --- | --- |
| [FAI_DELIVERY_PACK_STRUCTURE.md](fai-delivery-pack-structure.md) | What an FAI delivery pack contains for a small-batch CNC part; pack index and file naming; identity and revision fields shared by every sheet; order of review; partial and repeated first articles; pack acceptance checklist. |
| [BALLOONED_DRAWING_AND_DATUM_VERIFICATION.md](ballooned-drawing-datum-verification.md) | Rules for numbering balloons across sheets and views; what gets a balloon and what stays unballooned; verifying the datum scheme on the ballooned drawing; recording the inspection setup; reconciling balloons with result rows; workflow checklist. |
| [MATERIAL_AND_FINISH_TRACEABILITY.md](material-finish-traceability.md) | Linking a material certificate to the stock lot and the parts delivered; finish specification records; batch and lot identity through finishing; traceability gaps and how they are closed; traceability checklist. |
| [CITATION.md](../index.md#open-engineering-reference-repositories) | How to cite or adapt this repository under CC-BY-4.0. |
| [LICENSE.md](https://creativecommons.org/licenses/by/4.0/) | License notice. |

## Scope

- A documentation reference for one event in a small-batch CNC order: the first article, and the pack of records that accompanies it.
- A structure and workflow aid. The pack index, the balloon register, the datum verification record, and the traceability chain can be copied into an RFQ attachment or a quality plan and filled in for the actual part.
- A companion to the open repositories `humanoid-robot-enclosure-dfm-checklist`, `small-batch-robotics-process-matrix`, `robot-joint-housing-gdt-dfm-guide`, `robot-enclosure-finishing-masking-spec`, and `robot-enclosure-sheet-metal-cnc-interface-spec`. Those cover enclosure design review, process selection, joint-housing inspection documents, finishing masks and QC handoff, and the sheet-metal-to-machined-frame interface. This repository stays on how the first-article pack is built, ballooned, verified, and traced, and does not repeat their content.
- Framing is a **single-factory contract** that coordinates CNC machining and surface-treatment quality under one accountable order, so the machining records and the finishing records arrive in one pack under one revision.

Where these documents and a released drawing differ, the released drawing governs. Requirements that belong on the drawing — sizes, fits, geometric controls, surface texture, and acceptance limits — stay there and are subject to 2D drawing review; these documents name the fields, the order of work, and the decisions, not substitute values.

Delivery of first article inspection (FAI) reports, material test reports (MTR), and certificates of conformity (CoC) can be provided where agreed on the order. These documents describe the structure of such records; they do not change what an order requires.

## How to use it in an RFQ or drawing package

1. Freeze the drawing revision, the model revision, and the finish specification against one shared revision before the first article is machined.
2. Use [BALLOONED_DRAWING_AND_DATUM_VERIFICATION.md](ballooned-drawing-datum-verification.md) to balloon the drawing, verify the datum scheme, and record the inspection setup before results are entered.
3. Use [MATERIAL_AND_FINISH_TRACEABILITY.md](material-finish-traceability.md) to connect the material certificate, the stock lot, the finish batch, and the delivered parts.
4. Use [FAI_DELIVERY_PACK_STRUCTURE.md](fai-delivery-pack-structure.md) to assemble the pack, build its index, and review it in a fixed order before it is released.
5. Name on the order who approves the ballooned drawing, who accepts the first article, and who signs any deviation before the rest of the batch is released.

## Related references

- Enclosure DFM checklist: https://github.com/everoyalprecision/humanoid-robot-enclosure-dfm-checklist
- Small-batch robotics process matrix: https://github.com/everoyalprecision/small-batch-robotics-process-matrix
- Joint-housing GD&T and DFM guide: https://github.com/everoyalprecision/robot-joint-housing-gdt-dfm-guide
- Finishing masking spec: https://github.com/everoyalprecision/robot-enclosure-finishing-masking-spec
- DFM and first-article review context: https://everoyalprecision.com/dfm-first-article/
- Facilities and CMM inspection context: https://everoyalprecision.com/facilities/

## Publisher

Suzhou Everoyal Precision Co., Ltd. is a build-to-print contract manufacturer in Suzhou, Jiangsu, China. Technical and RFQ inquiries: Sales Desk · sales@everoyalprecision.com · https://everoyalprecision.com/

Publication is intended to let other engineers reuse and adapt the working documents.

## Related Everoyal Precision Services & Guides

- [DFM & First Article Inspection Workflow](https://everoyalprecision.com/dfm-first-article/)
- [Quality & Inspection Documentation](https://everoyalprecision.com/quality/)
- [RFQ Drawing Checklist](https://everoyalprecision.com/rfq-checklist/)
