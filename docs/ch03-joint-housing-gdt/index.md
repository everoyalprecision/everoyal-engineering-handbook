# Robot Joint Housing GD&T and DFM Guide: Bearing-Bore Datums, Finish Stock, and Inspection Documents

A set of open working documents for robot joint housings: how to annotate the datum scheme for bearing bores, how to record the stock left for secondary CNC finish machining, and which inspection documents to agree before an order is placed. Readers are mechanical designers releasing a housing drawing and the contract shops that machine, finish, and inspect that housing.

License: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

## Contents

| File | Purpose |
| --- | --- |
| [BEARING_BORE_DATUMS.md](bearing-bore-datums.md) | Choosing and annotating datums for bearing bores: precedence, datum feature selection, geometric controls referenced to those datums, drawing checks before release, and frequent annotation errors. |
| [FINISH_STOCK_ALLOWANCE.md](finish-stock-allowance.md) | Stock allowance for secondary CNC finish machining of bores and locating faces: when a second stage is needed, the fields of a stock record, and stock notes for prints and process plans. |
| [INSPECTION_DOCUMENTS.md](inspection-documents.md) | The inspection-document set for a joint housing: alignment plan, dimensional report, first article report, material certificate, certificate of conformity, finishing records, and revision traceability. |
| [CITATION.md](../index.md#open-engineering-reference-repositories) | How to cite or adapt this repository under CC-BY-4.0, and a list of public standards commonly used for this topic. |
| [LICENSE.md](https://creativecommons.org/licenses/by/4.0/) | License notice. |

## What this is

- A narrow reference for one part family: housings that carry bearings in a robot joint, including housings for reducers and output bearings.
- A record-keeping aid. The stock record and the document list can be copied into a drawing package or an RFQ attachment and filled in for the actual part.
- A companion to the broader open repositories `humanoid-robot-enclosure-dfm-checklist` and `small-batch-robotics-process-matrix`. Those cover enclosure design review and process selection across part families. This repository does not repeat them; it goes into the bearing-bore detail of the joint housing.

## What this is not

- It does not replace the drawing. Where this guide and a released drawing differ, the released drawing governs.
- It does not set tolerances, fits, stock values, or acceptance limits. Where a value is needed, the text says that the drawing or the agreed process plan must state it.
- It makes no statement about the quality-system registration of any manufacturer.
- It does not describe shop equipment, capacity, commercial terms, or delivery schedules.

## How to use it

1. Compare the released drawing with the solid model. Settle any disagreement before annotation or process planning continues.
2. Use [BEARING_BORE_DATUMS.md](bearing-bore-datums.md) to check that every bearing bore has a datum scheme, a size requirement, and the geometric controls the joint needs.
3. If the housing is finished in more than one machining stage, or finished after a heat or surface treatment, fill in the stock record in [FINISH_STOCK_ALLOWANCE.md](finish-stock-allowance.md).
4. Agree the document set in [INSPECTION_DOCUMENTS.md](inspection-documents.md) on the order, so that reporting is not decided at packing.

## Publisher

Suzhou Everoyal Precision Co., Ltd. is a build-to-print contract manufacturer in Suzhou, China. Technical and RFQ inquiries: Sales Desk · sales@everoyalprecision.com · https://everoyalprecision.com/

Publication is intended to let other engineers reuse and adapt the working documents. Nothing here is a catalog or a commitment on tolerances or delivery.

## Related Everoyal Precision Services & Guides

- [Custom Robot Joint Housing CNC Machining](https://everoyalprecision.com/services/custom-robot-joint-housing-cnc-china/)
- [ISO 2768 Tolerance & Cost Reference](https://everoyalprecision.com/insights/iso-2768-tolerance-cost/)
- [Quality & Inspection Documentation](https://everoyalprecision.com/quality/)
