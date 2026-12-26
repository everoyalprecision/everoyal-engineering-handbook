# Ballooned Drawing and Datum Verification Workflow

A ballooned drawing gives every reported characteristic a number, and the result rows in a first article pack use those numbers. If the balloons are incomplete, duplicated, or tied to the wrong datum scheme, the results cannot be compared with the drawing. This document describes a workflow for preparing the ballooned drawing, verifying the datum scheme, recording the inspection setup, and reconciling balloons with results. Requirements and acceptance limits stay on the drawing and are subject to 2D drawing review.

## 1. Inputs before ballooning starts

- [ ] The released drawing revision and, if released, the model revision.
- [ ] The general notes, title block, and any referenced specifications named on the drawing.
- [ ] The finish specification and mask notes, if the part is finished after machining.
- [ ] Any customer ballooning convention named on the order.
- [ ] The list of documents agreed for the first article pack.

If the drawing and the model disagree, ballooning waits until the design authority resolves the difference.

## 2. What gets a balloon

| Item on the drawing | Balloon? | Note |
| --- | --- | --- |
| Dimension with a requirement | Yes | One balloon per requirement |
| Geometric control | Yes | One balloon per control frame |
| Surface texture requirement | Yes | Name the parameter as specified |
| Thread callout | Yes | Includes the thread designation as written |
| Datum feature | Yes, as a datum reference | Marked so the datum letter is linked to its balloon |
| Material callout | Yes | Links to the material record |
| Finish callout | Yes | Links to the finish record |
| Note that states a requirement | Yes | Each requirement in a multi-part note gets its own balloon |
| Reference dimension | Only if the order asks for it | Mark as reference in the register |
| Basic dimension | With the control that uses it | Recorded with the geometric control, not as a separate result |

A requirement that appears on more than one sheet or view is ballooned once. The balloon register notes where it is shown.

## 3. Numbering rules

1. Start at the first sheet and move through the views in a consistent direction, for example from the top left.
2. Number continuously across sheets, so no number repeats in the pack.
3. Keep numbers stable across revisions where possible. When a characteristic is removed, retire its number rather than renumbering the rest.
4. When a revision adds a characteristic, give it the next unused number, or a sub-number if the customer convention requires the new balloon to sit beside a related one.
5. Place balloons so they do not cover dimensions, datum symbols, or notes.

## 4. Balloon register

The balloon register is a table that lists every balloon. It is the bridge between the drawing and the result rows.

| Register column | What to record |
| --- | --- |
| Balloon number | As placed on the drawing |
| Sheet and view | Where the characteristic is shown |
| Characteristic type | Size, geometric control, surface texture, thread, datum, material, finish, or note |
| Requirement as written | Copied from the drawing, including any modifiers |
| Datum reference frame | For geometric controls, the datums in the order shown |
| Condition | As-machined or after finish, if the drawing distinguishes them |
| Reporting method | The method agreed for reporting the result |
| Revision introduced | Drawing revision in which the balloon first appeared |
| Status | Active or retired |

## 5. Datum verification

Before results are recorded, verify that the datum scheme used for inspection is the one on the drawing.

| Check | Question |
| --- | --- |
| Datum letters | Are all datum letters on the drawing listed in the register? |
| Datum features | Is each datum letter linked to the feature it identifies? |
| Precedence | Do the geometric controls reference the datums in a consistent precedence, and is any difference on the drawing noted? |
| Datum targets | If datum targets are used, are their locations identified on the drawing? |
| Features of size | Where a datum is a feature of size, is the way it is established recorded? |
| Protected datums | If a datum face is masked or otherwise protected during finishing, is that noted? |
| Finish condition | Does the drawing state whether datum features are inspected before or after finishing? |

A datum scheme that is changed for convenience during inspection is a new inspection plan. Record it as a proposed change and have the design authority agree before results are reported against it.

## 6. Inspection setup record

The setup record describes how the part was located and supported for measurement.

- The datum features contacted, in the order they were established.
- The supports, fixtures, or clamps used, and confirmation that clamping did not distort thin walls.
- The orientation of the part during measurement.
- The condition of the part: as-machined or after finish.
- The type of equipment used for each group of characteristics, such as a coordinate-measuring machine, height gauge, bore gauge, pin gauge, thread gauge, or surface-texture instrument.

If two methods are used for one characteristic, the setup record names which one is the reporting method.

## 7. Reconciling balloons and results

1. Every active balloon has one result row, unless the register marks it as covered by another balloon.
2. Every result row refers to an active balloon.
3. Retired balloons have no new results.
4. A result outside the drawing requirement is flagged and linked to a deviation record. It is not corrected on the sheet without a record.
5. Material and finish balloons point to the matching records in the traceability section.

## 8. Workflow summary

| Step | Output | Owner role |
| --- | --- | --- |
| Collect inputs | Frozen revision set | Drawing owner and quality |
| Balloon the drawing | Ballooned drawing | Quality or inspection planning |
| Build the register | Balloon register | Quality or inspection planning |
| Verify datums | Datum verification record | Quality, reviewed by engineering |
| Record the setup | Setup record | Inspection |
| Enter results | Result rows | Inspection |
| Reconcile | Reconciliation note | Quality |
| Approve the ballooned drawing | Approval entry | Named approver on the order |

## 9. Workflow checklist

- [ ] Inputs are frozen to one drawing revision.
- [ ] Every requirement has a balloon, and repeated requirements are ballooned once.
- [ ] Numbers are continuous across sheets and retired numbers are not reused.
- [ ] The register lists every balloon with its requirement as written and its datum reference frame.
- [ ] Datum letters, features, precedence, and targets are verified against the drawing.
- [ ] The setup record names the datum features contacted and the equipment type used.
- [ ] The part condition, as-machined or after finish, is recorded.
- [ ] Balloons and result rows reconcile, and flagged results link to deviation records.

## 10. Relation to the other documents

The place of the ballooned drawing and the datum record inside the pack is described in [FAI_DELIVERY_PACK_STRUCTURE.md](fai-delivery-pack-structure.md). Material and finish balloons link to the records described in [MATERIAL_AND_FINISH_TRACEABILITY.md](material-finish-traceability.md).
