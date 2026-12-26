# Secondary CNC Finish-Machining Stock Allowance for Joint-Housing Bearing Bores

Secondary finish machining is the stage in which a bearing bore, a locating face, or a shoulder is brought to its drawing requirement after an earlier stage has left material on it. This document describes when that second stage is used, how to record the stock left for it, and how to write stock notes on a print or a process plan. It does not set stock values. The allowance for each feature is decided for the part, the material, and the process route, and is recorded in the agreed process plan.

## 1. When a second machining stage is used

A joint housing may be finish-machined in one setup, but a second stage is often planned when one of the following applies:

- The blank is a casting, forging, or other near-net form, and the functional faces must be cut from the near-net surface.
- Roughing removes enough material that the part moves as internal stress is released, and the functional faces are finished after the part has been allowed to settle or after a stress-relief step specified for the material.
- A heat treatment is specified between roughing and finishing.
- A surface treatment is specified, and the drawing requires the bore to be finished after treatment, or the treatment is applied after the bore has been finished and the bore must then be protected.
- The two sides of the housing cannot be reached from one holding, and the second side is finished from datums established on the first side.
- The bearing seat is a thin wall, and the clamping used for roughing would distort it; finishing is done with lighter clamping after the bulk of the material has been removed.

Each of these reasons changes which features carry stock and how much. Record the reason on the stock record, because it explains why the allowance was chosen.

## 2. Stock on bores and on faces

- **Bore stock** is the material left on the bore wall after the earlier stage. State whether the recorded value is on the diameter or on the radius, and use the same convention in every row of the record.
- **Face stock** is the material left on a face, measured normal to that face. For a shoulder, record which side of the shoulder carries the stock.
- **Pilot and register stock** is recorded like bore stock if the pilot is external, and like face stock for the face that locates it.
- Stock must be enough to clean up the surface after the earlier stage, including any distortion, scale, or treatment effect that the route introduces, and small enough that the finishing cut is stable. Both limits depend on the part and the route; the process plan states the chosen allowance.

## 3. Datums between stages

The datums used to leave stock and the datums used to remove it are not always the drawing datums. Record them separately:

- **Stock-setting datums:** the features used to hold and locate the part while the earlier stage leaves stock.
- **Finish datums:** the features used to hold and locate the part for the finishing cut. Where possible, these are the drawing datums, or features that have a known relationship to them.
- **Inspection datums:** the datums on the released drawing.

If the finish datums differ from the inspection datums, the process plan should state the transfer and how it is checked. A stock record that does not name its datums cannot be used to explain a later out-of-tolerance bore.

## 4. Stock record

One row per feature that carries stock. Blank fields are filled in for the actual part; this template contains no default values.

| Field | What to record |
| --- | --- |
| Record ID and revision | Identifier of the stock record and its revision |
| Part number and drawing revision | The housing and the released drawing revision it refers to |
| Feature ID | Balloon or feature name on the drawing, for example a bore, shoulder, seating face, or pilot |
| Feature type | Bore, external pilot, face, shoulder, seal groove, or other |
| Drawing requirement reference | The drawing note, dimension, or feature control frame that the finished feature must meet (reference only; do not restate a different value) |
| Condition required by drawing | As machined, masked during treatment, or finished after treatment, as the drawing states |
| Earlier stage | The operation that leaves the stock, for example near-net forming, roughing, or semi-finishing |
| Later stage | The finishing operation that removes the stock |
| Reason for the second stage | From section 1, or another reason stated for the part |
| Stock amount | The allowance chosen in the process plan |
| Stock convention | On diameter or on radius for bores and pilots; normal to the face for faces and shoulders |
| Stock-setting datums | Features used to locate the part when the stock is left |
| Finish datums | Features used to locate the part for the finishing cut |
| Inspection datums | Drawing datums, copied from the drawing |
| Intermediate check | What is measured after the earlier stage, and how, to confirm that stock remains |
| Measured stock before finishing | The actual stock found before the finishing cut, recorded with its convention |
| Surface treatment between stages | Whether a treatment is applied between the stages, and whether the feature is protected |
| Finish condition after the later stage | Surface texture or other condition required on the finished feature |
| Owner and date | Who recorded the row and when |

## 5. Writing stock notes

Stock notes belong on the process plan, on an intermediate-stage drawing, or in a controlled note agreed with the design authority. They should not be added to the released drawing unless the design authority issues them there.

A usable stock note states:

1. The feature, by its drawing identifier.
2. The stage after which the stock is left and the stage that removes it.
3. The allowance and its convention.
4. The datums used for each stage.
5. The condition of the feature when its drawing requirement applies, if a treatment is involved.

Example of the note structure, with the values left for the process plan:

> Bore B1: leave stock after roughing; finish after stress relief. Allowance on diameter: as stated in process plan. Stock-setting datums: as stated in process plan. Finish datums: drawing datums A and B. Final requirement: drawing revision as released.

## 6. Checks before finishing

- [ ] The stock record refers to the current drawing revision.
- [ ] Every feature that will be finish-machined has a row, including shoulders and pilots.
- [ ] The stock convention is the same throughout the record.
- [ ] Intermediate checks confirm that stock remains on each feature before the finishing cut.
- [ ] The finish datums are the drawing datums, or the transfer to them is written down.
- [ ] Features that must be protected during a treatment between stages are identified, and the protection is recorded.
- [ ] Features that the drawing allows to remain as left by the earlier stage are marked as such, so that they are not finished by mistake.

## 7. Relation to the other documents

The datum letters used in the stock record come from the scheme described in [BEARING_BORE_DATUMS.md](bearing-bore-datums.md). The intermediate checks and the finishing records are listed with the other documents in [INSPECTION_DOCUMENTS.md](inspection-documents.md).
