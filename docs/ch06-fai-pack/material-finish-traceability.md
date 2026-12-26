# Material and Surface-Treatment Traceability Document Specification

Traceability records show that the material in the delivered parts is the material named on the drawing, and that the surface treatment applied is the treatment specified. In small-batch CNC work, stock is often shared between parts, and finishing is often done in batches that mix several part numbers. This document specifies the records that keep the chain from the material certificate to the finished, delivered part readable. Material grades, finish specifications, and acceptance limits stay on the drawing and are subject to 2D drawing review.

Material test reports (MTR) and certificates of conformity (CoC) can be provided where agreed on the order. The records below show how those documents connect to the parts they cover.

## 1. The traceability chain

| Link | From | To | Record that carries the link |
| --- | --- | --- | --- |
| One | Material certificate | Stock lot received | Receiving record with certificate reference |
| Two | Stock lot | Blanks cut for the order | Cutting or blank record with lot identity |
| Three | Blanks | Machined parts | Manufacturing lot record |
| Four | Machined parts | Finish batch | Handoff record to finishing |
| Five | Finish batch | Finished parts returned | Return record from finishing |
| Six | Finished parts | Delivered parts and pack | Pack index and conformity statement |

Each link needs one shared identifier on both sides. If a link relies only on memory or on the order of paperwork, the chain is weak at that point.

## 2. Material certificate record

| Field | What to record |
| --- | --- |
| Certificate reference | Supplier certificate number or identifier |
| Material as named on the drawing | Grade, temper, or condition as written on the drawing |
| Material as stated on the certificate | Copied from the certificate, so any difference is visible |
| Stock form | Plate, bar, tube, or other form as received |
| Lot or heat identity | Identifier on the certificate and on the stock marking |
| Receiving record reference | Internal record of receipt |
| Drawing revision | Revision that names the material |

If the certificate states a material that differs from the drawing, the difference is recorded and referred to the design authority. It is not resolved by relabelling the stock.

## 3. Stock and blank records

- Record the lot identity on the stock before it is cut, and carry it to any offcut that may be used later.
- Record which blanks were cut from which lot, including blanks for similar parts in the same program.
- If a part is made from more than one stock lot, record each lot and the parts it covers.
- If substitute stock is proposed, record the proposal, the written agreement, and the revision that allows it.

## 4. Manufacturing lot record

| Field | What to record |
| --- | --- |
| Manufacturing lot ID | Identifier for the group of parts machined together |
| Part number and drawing revision | As released |
| Stock lot or lots | From the blank record |
| Quantity in the lot | As recorded at machining |
| First-article part identity | Which piece was used as the first article, if pieces are identified |
| Process route notes | Any route difference from later batches, such as a different blank form |

## 5. Finish specification record

| Field | What to record |
| --- | --- |
| Finish as specified | Finish type, colour, or texture as written on the drawing |
| Finish specification reference | Any standard or specification named on the drawing |
| Mask notes | Features to be protected, as shown on the mask notes |
| Finish batch ID | Identifier of the finishing batch |
| Parts in the batch | Part numbers and manufacturing lots included |
| Finish record from the finishing step | Record returned with the finished parts |

Surface treatment under a single-factory contract is coordinated with machining and inspected on return, so the handoff record and the return record belong to the same order and the same revision.

## 6. Handoff and return records

The handoff record lists what left machining for finishing: part numbers, manufacturing lots, quantities, finish specified, and mask notes. The return record lists what came back: finish batch ID, quantities, any parts held, and the finish record. Comparing the two records shows whether any part was lost, mixed, or held during finishing.

## 7. Traceability gaps and how they are closed

| Gap | Sign in the records | How to close it |
| --- | --- | --- |
| Certificate without lot identity | Certificate cannot be matched to stock | Ask the supplier for a certificate that names the lot, or record the link from stock marking |
| Lot marking lost after cutting | Blanks cannot be traced to a lot | Hold the blanks until the lot is established from cutting records |
| Mixed finish batch without a list | Finish batch cannot be matched to parts | Reconstruct from handoff and return records, and record the reconstruction |
| Material change after the first article | Later batch uses a different lot or grade | Record the change and agree whether a repeated first article is needed |
| Finish change after the first article | Later batch uses a different finish or colour | Record the change and the agreed scope of any repeat |
| Certificate for a different revision | Certificate refers to an earlier material callout | Check the drawing revision history and record the result |

## 8. Linking traceability records to balloons

Material and finish callouts receive balloons on the ballooned drawing. The result row for a material balloon refers to the material certificate record. The result row for a finish balloon refers to the finish specification record and the finish batch ID. This keeps the traceability chain visible from the drawing.

## 9. Traceability checklist

- [ ] The material certificate names the material on the drawing, or any difference is referred to the design authority.
- [ ] The certificate carries a lot identity that can be traced to the stock.
- [ ] Stock and blank records carry the lot identity to the manufacturing lot.
- [ ] The manufacturing lot record names the stock lot or lots and the first-article piece if identified.
- [ ] The finish specification record names the finish as specified and the finish batch ID.
- [ ] Handoff and return records reconcile quantities.
- [ ] Any material or finish change after the first article is recorded with the agreed repeat scope.
- [ ] Material and finish balloons point to the matching records.
- [ ] All traceability records carry the same drawing revision as the pack.

## 10. Relation to the other documents

The place of material and finish records inside the pack is described in [FAI_DELIVERY_PACK_STRUCTURE.md](fai-delivery-pack-structure.md). Ballooning of material and finish callouts is described in [BALLOONED_DRAWING_AND_DATUM_VERIFICATION.md](ballooned-drawing-datum-verification.md).
