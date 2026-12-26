# Sheet-Metal Enclosure Parts on CNC-Machined Frames: Interface Definition

A small-batch robot enclosure often splits into two kinds of part. Formed sheet metal gives large panels, covers, and brackets at low mass and low tooling cost. CNC-machined frames, plates, and blocks carry the stiff mounting pads, bearing seats, connector faces, and sealing lands. The assembly works when the drawing set says, at every place the two meet, which side locates, which side holds the thread, and which side sets the contact or sealing condition.

This document is a working list for that interface.

## 1. Name each interface

List every place where a formed sheet-metal part touches, bolts to, locates on, or seals against a machined part. Give each interface an ID that both drawings and the assembly drawing can cite.

| Interface field | What to record |
| --- | --- |
| Interface ID | A short label used on the formed-part drawing, the machined-part drawing, and the assembly drawing |
| Sheet-metal part | Part number, material and temper, thickness as a commercial stock size |
| Machined part | Part number, material, and the machined feature the sheet-metal part meets |
| Interface type | See section 2 |
| Locating owner | Which side carries the locating hole, pin, tab, or edge |
| Thread owner | Which side carries the tapped hole, clinch nut, stud, or loose nut |
| Contact or sealing role | Whether the joint only clamps, or also seals, grounds, or carries a sensor window |
| Finish state at assembly | Bare, coated, or masked on each side, per the finishing plan |

## 2. Interface types

| Type | Typical use in a robot enclosure | Main risk if undefined |
| --- | --- | --- |
| Flange on machined pad | A bent flange of a cover sits on a machined frame rail | Flange not flat or not at the intended angle, so the cover rocks or gaps |
| Panel on machined plate | A flat sheet panel screws to a machined base plate | Panel bows when screws pull it onto a plate it does not match |
| Bracket between sheet and frame | A formed bracket carries a sensor, fan, or board between a panel and the frame | Bracket angle drift moves the mounted component |
| Tab and slot location | A formed tab or a slot in the sheet locates the panel on the frame before screws go in | Tab position drifts with bend variation |
| Standoff stack | Clinch standoffs on a panel carry a board or a second panel | Standoff height and squareness vary after clinching and finishing |
| Sealed lid on machined groove | A sheet lid closes a machined housing with a gasket | Lid flatness and screw pattern distort the gasket compression |

## 3. Which side owns which feature

A good rule for small batches is that the machined side owns the features that set alignment, and the sheet-metal side is given the float to reach them.

- **Locating.** Put the datum scheme and the precision locating features on the machined frame. The formed part locates to the frame through clearance holes, slots, or formed tabs that are checked against the frame.
- **Threads.** Prefer the thread in the machined part, or a clinch nut or stud on the sheet-metal side, rather than a tapped hole in thin sheet. Record the choice on both drawings.
- **Contact faces.** If the joint seals or grounds, name the face that must stay flat and bare or coated as planned. If the joint only clamps, say so.
- **Cosmetic faces.** A cosmetic sheet face should not be the face that is forced flat by clamp load. If it is, record that the assembled state governs.

## 4. Flatness and contact at the mating flange

Formed flanges are rarely as flat as machined pads. Before release, check:

- [ ] The flange length and width are large enough to carry the screw pattern without local curling at the corners.
- [ ] Corner reliefs at the ends of the flange are shown, so the flange does not lift where two bends meet.
- [ ] The drawing states whether the flange is checked free-state or clamped to the frame.
- [ ] The screw spacing and sequence are stated when the assembled state governs flatness or sealing.
- [ ] Any straightening or flattening step after forming is named on the process plan.

## 5. Fastener float

Float lets a formed part find the machined frame without forcing the sheet.

| Float method | Use | Note |
| --- | --- | --- |
| Clearance hole larger than the screw | General panel fixing | Clearance is set on the drawing and subject to 2D drawing review |
| Slot in one direction | Panel that must locate in one axis and float in the other | Slot direction follows the bend direction that drifts most |
| Oversize hole with washer | Larger panels and covers | Washer must cover the hole in the worst position |
| Floating clinch nut | Nut that must align with a screw from the frame side | See the hardware document |
| Locating pin plus clearance holes | Panel that must repeat its position | Pin hole locates; the other holes float |

Mark the locating hole or pin on the formed-part drawing, and mark the floating holes as floating. A drawing that gives every hole the same clearance leaves the shop to guess which hole locates.

## 6. Tolerance accumulation across bends

Every bend adds variation to the position of features beyond it. Features on the same flat face relate to each other through cutting or punching. Features on different faces relate through one or more bends, and the bend angle, the inside radius, and the flat-pattern allowance all contribute.

- Dimension features that must relate closely on the same face, from the same datum.
- Where a feature beyond a bend must relate to a machined frame feature, give it float, or move the locating function to the machined side.
- Count the bends between the locating feature on the sheet and the feature that must meet the frame, and record that count in the interface table.
- Keep the locating feature and the mating feature as close in the bend chain as the design allows.

## 7. Hybrid routes

Some interfaces are better moved than tightened:

- A formed bracket that carries a sensor can be replaced by a small machined block mounted on the formed panel through clinch standoffs.
- A sealing face on a sheet lid can be replaced by a machined ring or frame that carries the gasket groove, with the sheet lid clamping onto it.
- A sheet panel that must carry a bearing or a drive can take a machined insert rather than a formed feature.

Record the hybrid choice in the interface table so the formed-part and machined-part drawings stay consistent.

## 8. Interface release checklist

- [ ] Every sheet-to-machined interface has an ID used on all related drawings.
- [ ] Locating owner and thread owner are named for each interface.
- [ ] The locating hole or pin is marked, and floating holes are marked as floating.
- [ ] Flange corner reliefs, flatness check state, and screw sequence are addressed.
- [ ] The bend count between the sheet locating feature and the frame mating feature is recorded.
- [ ] Finish state on each side at assembly is stated.
- [ ] Hybrid routes, if used, are shown on both part drawings.
- [ ] All values are on the released drawings and subject to 2D drawing review.

## 9. Relation to the other documents

Bend angle roles and springback clearance are in [BEND_SPRINGBACK_CLEARANCE.md](bend-springback-clearance.md). Clinch hardware and datum transfer are in [SELF_CLINCH_HARDWARE_AND_DATUM_TRANSFER.md](self-clinch-datum-transfer.md).
