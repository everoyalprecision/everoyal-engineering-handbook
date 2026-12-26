# Inspection-Document Checklist for Robot Joint Housings

This checklist lists the documents that support inspection of a joint housing, what each one should contain, and what to agree before the order is placed. It covers the bearing bores, the locating faces, and the records from any secondary finish machining. The drawing decides what is inspected and to what requirement; the order decides which documents are delivered.

## 1. Agree the document set on the order

- [ ] The order documents agreed between customer and shop list which inspection documents are delivered.
- [ ] Each listed document names the drawing revision it reports against.
- [ ] The sampling or reporting scope for production parts, if different from the first article, is stated on the order.
- [ ] Any customer form or format required for a report is supplied or named.
- [ ] The language and units of the reports are stated.

## 2. Document list

| Document | Purpose | Contents specific to a joint housing |
| --- | --- | --- |
| Ballooned drawing | Links each reported characteristic to the drawing | Balloons on each bearing bore, shoulder, seating face, pilot, dowel hole, and related thread; datum letters visible |
| Inspection alignment plan | Records how the part is located for measurement | The datum features contacted, the order in which they are established, any datum targets used, and the clamping used during measurement |
| Dimensional report | Reports measured results against the drawing | Size of each bore, with the method used; geometric results referenced to the datum reference frame shown on the drawing; surface texture where specified |
| First article inspection (FAI) report | Reports the first article against all drawing characteristics | Ballooned results for the housing, including the bore relationships, material and finish records, and any deviations agreed in writing |
| Material certificate or material test report (MTR) | Traces the material to its lot | Material and temper or grade as named on the drawing, lot identification, and the supplier certificate for that lot |
| Certificate of conformity (CoC) | Declares conformity to the agreed order requirements | Part number, drawing revision, order reference, quantity covered, and the documents attached |
| Stock record | Records stock left for secondary finish machining | The rows described in [FINISH_STOCK_ALLOWANCE.md](finish-stock-allowance.md), if a second machining stage is used |
| Intermediate-stage check record | Shows that stock remained before finishing | Measured stock before the finishing cut, with its convention, and the datums used |
| Surface treatment record | Records treatment and protection of functional features | Treatment as specified, features masked or otherwise protected, and whether any bore was finished after treatment |
| Deviation or concession record | Records any agreed departure from the drawing | The characteristic, the drawing requirement, the actual result, and the written agreement of the design authority |
| Revision traceability record | Shows which revision each document refers to | Drawing revision, model revision, stock record revision, and report revision |

Not every order needs every document. Mark the ones not required as not applicable on the order, rather than leaving the list open.

## 3. Inspection alignment plan

The alignment plan is the document most often missing for joint housings, and it is the one that makes bore results comparable between the shop and the customer.

- [ ] The plan names the datum features in the precedence shown on the drawing.
- [ ] It states how a datum bore is established, for example from which sections of the bore, when the datum is a feature of size.
- [ ] It states how the part is supported and clamped during measurement, so that clamping does not distort a thin wall around a bearing seat.
- [ ] It states the measurement method for each bore characteristic: size, form, orientation, position, and relationship to another bore.
- [ ] It states whether results are reported before or after surface treatment, matching the condition stated on the drawing.
- [ ] If the finishing stage used process datums different from the drawing datums, the plan states how the inspection alignment relates to them.

Measurement equipment is described by type, such as a bore gauge, a plug gauge, a surface-texture instrument, or a coordinate-measuring machine. If two methods are used for the same characteristic, the plan states which one is the reporting method.

## 4. Dimensional report for bearing bores

- [ ] Each bore result is identified by its balloon number.
- [ ] Size results state where along the bore and in which direction they were taken, if the drawing or the alignment plan requires it.
- [ ] Geometric results name the datum reference frame used, in the order shown on the drawing.
- [ ] Relationships between two bores on one axis are reported as the drawing controls them.
- [ ] Surface texture results name the parameter specified on the drawing.
- [ ] Results are reported in the units of the drawing.
- [ ] Any result outside the drawing requirement is flagged and linked to a deviation record, not corrected silently.

## 5. First article and production reporting

- [ ] The FAI report covers the characteristics of the released drawing revision.
- [ ] If the first article is made by a route that differs from later production, for example a different blank form, the report states the route used.
- [ ] If a later revision changes a bore, a datum, or a finish requirement, the scope of any repeated first article is agreed and recorded.
- [ ] Production reporting follows the scope agreed on the order.

## 6. Material and finish records

- [ ] The material certificate matches the material named on the drawing.
- [ ] Lot identification on the certificate can be traced to the parts delivered.
- [ ] The surface treatment record, if treatment is specified, identifies the features that were protected and the features finished after treatment.
- [ ] Finish records refer to the drawing revision.

## 7. Closeout

- [ ] Every document listed on the order is present and refers to the same drawing revision.
- [ ] Open deviations have a written agreement from the design authority.
- [ ] The stock record and intermediate checks, if used, are retained with the inspection records for the order.
- [ ] The document package is filed under the part number and revision so that a later order can refer to it.

## 8. Relation to the other documents

The datum scheme reported in the alignment plan and the dimensional report is the one described in [BEARING_BORE_DATUMS.md](bearing-bore-datums.md). The stock record and intermediate-stage checks are described in [FINISH_STOCK_ALLOWANCE.md](finish-stock-allowance.md).
