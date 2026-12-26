# FAI Delivery Pack Structure for Small-Batch CNC Parts

A first article inspection (FAI) delivery pack is the set of records that lets a buyer confirm that the first part of a small-batch CNC order matches the released drawing, and that the records themselves can be traced to that drawing revision. This document describes the structure of such a pack: which sections it holds, how they are indexed, which identity fields every sheet repeats, and in which order the pack is reviewed. It does not set acceptance values. Those stay on the drawing and are subject to 2D drawing review.

An FAI report, a material test report (MTR), and a certificate of conformity (CoC) can be provided where agreed on the order. The structure below shows where each agreed record sits inside the pack.

## 1. Sections of the pack

A small-batch CNC pack is easier to review when every pack for a program uses the same section order. The table lists the sections and the question each one answers.

| Section | Question it answers | Typical contents |
| --- | --- | --- |
| A. Pack index | What is in this pack, and against which revision? | Section list, file names, revision of each file, page or sheet count |
| B. Order and part identity | Which part, order, and revision does the pack cover? | Part number, part name, drawing revision, model revision, order reference, quantity represented by the first article |
| C. Ballooned drawing | Which characteristics were reported, and how are they numbered? | Drawing sheets with balloon numbers, balloon register |
| D. Datum and setup record | How was the part located for measurement? | Datum features used, their precedence, setup description |
| E. Characteristic results | What was measured for each balloon? | One row per balloon: requirement reference, result, method, status |
| F. Material records | Which material and lot were used? | Material as named on the drawing, lot identity, supplier certificate |
| G. Finish records | Which surface treatment was applied, and to which batch? | Finish as specified, batch identity, protected features |
| H. Deviations and concessions | Was anything agreed to differ from the drawing? | Deviation reference, characteristic, written agreement |
| I. Conformity statement | What does the supplier declare for this order? | CoC, when agreed on the order, listing the attached records |
| J. Approval and release | Who accepted the first article, and what is released next? | Reviewer names or roles, decision, date, conditions for the batch |

Sections not required by the order are listed in the index and marked not applicable. Leaving a section out of the index makes it unclear whether it was omitted on purpose.

## 2. Pack index

The pack index is the first page a reviewer opens. It should let the reviewer find any record without opening every file.

| Index field | What to record |
| --- | --- |
| Pack ID | Unique identifier for this pack |
| Part number and name | As shown on the drawing title block |
| Drawing revision | Released revision the pack reports against |
| Model revision | Revision of the 3D model, if the model is a released document |
| Pack revision | Revision of the pack itself, raised when any record in it is replaced |
| Section list | Sections A to J, each marked included or not applicable |
| File names | One file name per record, following the naming rule in section 3 |
| Customer form reference | Any customer form required for the results, if one was named on the order |

A pack revision is separate from the drawing revision. When a record is corrected without a drawing change, the pack revision changes and the index records why.

## 3. File naming

File names should sort in section order and show the revision they belong to. A simple pattern works across programs:

`<part number>_<drawing revision>_<section letter>_<record name>_<pack revision>`

Use the same separators everywhere. Avoid names that depend on a person's initials or on the date the file was saved, because neither helps a reviewer match the file to the index.

## 4. Identity fields shared by every sheet

Every record in the pack repeats a short identity block. A sheet without it cannot be matched to the pack if it is printed or separated.

| Field | Rule |
| --- | --- |
| Pack ID | Same value on every sheet |
| Part number | As on the drawing |
| Drawing revision | Same revision across all sheets of one pack |
| Record name and section letter | Matches the index |
| Sheet number | Sheet of total, when a record spans several sheets |
| Record revision | Revision of that record |

If any sheet carries a different drawing revision, the pack is held until the difference is explained in the index.

## 5. Order of review

Reviewing in a fixed order catches identity and balloon errors before time is spent on individual results.

1. **Index and identity.** Confirm that the index lists every section and that every sheet carries the same part number and drawing revision.
2. **Ballooned drawing.** Confirm that the ballooned drawing is the released revision and that the balloon register matches it. See [BALLOONED_DRAWING_AND_DATUM_VERIFICATION.md](ballooned-drawing-datum-verification.md).
3. **Datum and setup record.** Confirm that the setup follows the datum scheme on the drawing.
4. **Results.** Read each result row against its balloon, and check that flagged results link to a deviation record.
5. **Material and finish records.** Confirm that material and finish records trace to the parts covered by the pack. See [MATERIAL_AND_FINISH_TRACEABILITY.md](material-finish-traceability.md).
6. **Deviations.** Confirm that every open deviation has a written agreement from the design authority.
7. **Conformity statement and approval.** Confirm that the conformity statement, if agreed, lists the attached records, and record the decision.

## 6. Partial and repeated first articles

Small-batch programs often change after the first article. Record which kind of first article the pack covers.

| Situation | How the pack records it |
| --- | --- |
| Full first article | The pack covers every characteristic on the released drawing |
| Partial first article after a revision | The index names the changed characteristics and the balloons repeated; unchanged balloons may refer to the earlier approved pack |
| First article by a different route | The identity block states the route used, for example a different blank form or a different setup |
| Repeat after a process change | The index states the process change and the scope agreed for the repeat |

A partial pack should point to the earlier pack by pack ID and revision, so the reviewer can find the results that were not repeated.

## 7. Link between the first article and the batch

In small-batch CNC work, the rest of the batch is often machined soon after the first article. The pack records the release condition:

- Whether the batch was held until the first article was accepted.
- Whether the batch continued under a written agreement while review was open.
- Which characteristics are checked on the batch, if the order sets a scope different from the first article.

## 8. Pack acceptance checklist

- [ ] The index lists sections A to J, each marked included or not applicable.
- [ ] Every sheet carries the pack ID, part number, and the same drawing revision.
- [ ] The ballooned drawing is the released revision, and the balloon register matches it.
- [ ] The datum and setup record follows the datum scheme on the drawing.
- [ ] Each result row refers to one balloon, and flagged rows link to a deviation record.
- [ ] Material and finish records trace to the parts covered by the pack.
- [ ] Open deviations carry written agreement from the design authority.
- [ ] The conformity statement, where agreed, lists the attached records.
- [ ] The kind of first article (full, partial, different route, or repeat) is stated.
- [ ] The release condition for the batch is recorded.
- [ ] The approval decision names the reviewer role and the date.

## 9. Relation to the other documents

Balloon numbering, the balloon register, and datum verification are described in [BALLOONED_DRAWING_AND_DATUM_VERIFICATION.md](ballooned-drawing-datum-verification.md). Material and finish traceability is described in [MATERIAL_AND_FINISH_TRACEABILITY.md](material-finish-traceability.md).
