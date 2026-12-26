# Bend Springback Clearance for Robot Sheet-Metal Enclosures on Machined Frames

When a press brake releases a bend, the sheet opens slightly from the angle it held under load. The amount depends on material and temper, thickness, inside radius, grain direction, tooling, and the bend method. In small batches the material lot and the setup can change between orders, so a formed angle that fitted the first prototype can drift on the next lot. Where the formed part meets a machined frame, that drift shows up as a gap, a rock, a forced fit, or a hole that no longer lines up.

This document records how to give springback a place to go, and how to check and adjust it on the first article.

## 1. Sources of formed-part variation

| Source | Effect on the formed part |
| --- | --- |
| Material and temper | Different alloys and tempers spring back differently for the same bend |
| Thickness variation within stock | Changes the bend behaviour and the flat-pattern allowance |
| Inside radius and tooling | A larger radius relative to thickness tends to spring back more |
| Grain direction | Bending with or across the grain changes springback and cracking risk |
| Bend method | Air bending, bottoming, and coining behave differently |
| Multiple bends on one part | Variation adds along the bend chain |
| Forming after or before hardware | Clinched hardware near a bend can change local forming |

The drawing does not need to predict the amount. It needs to say which angles matter and where the variation may be absorbed.

## 2. Assign each bend a role

| Bend role | Meaning | Drawing action |
| --- | --- | --- |
| Functional angle | The angle sets how the formed part meets the machined frame, a seal, or a mounted component | Mark the bend as functional; state the check method and whether the assembled state governs |
| Locating angle | The angle positions a formed tab, flange, or bracket that locates the part | Mark as locating; name the locating feature |
| Free angle | The angle forms a wall or return that does not set a fit | Mark as free, or leave it in the default bend note |
| Cosmetic angle | The angle affects appearance only | Mark as cosmetic; keep clamp loads off it |

A part with every bend treated as functional is hard to make repeatably. A part with no bend marked leaves the shop to decide which angles matter.

## 3. Give springback clearance

Clearance is the designed room that lets a formed part meet the machined frame even when the formed angle drifts within the accepted range.

| Clearance method | Where it helps | Note |
| --- | --- | --- |
| Clearance holes and slots at the joint | Flanges and panels screwed to a frame | Direction of the slot follows the drift direction |
| Gap between a free flange and the frame | Returns and lips that only shield | State the gap on the drawing |
| Floating fastener or floating clinch nut | Joints that must clamp without pulling the sheet | See the hardware document |
| Formed tab that locates, with the rest floating | Panels that must repeat position | Keep the tab on a face near the locating datum |
| Relief at corners | Flanges that lift at corners | Show corner reliefs |
| Machined pad that accepts the flange | Interfaces where the frame can be shaped to the formed part | Record which side is adjusted after the first article |

## 4. Flat pattern and bend allowance

The flat pattern sets where holes and cutouts land after forming. For small batches:

- Send the formed model and the drawing, and agree whether the shop develops the flat pattern from its own tooling and bend allowance, or whether a buyer-supplied flat pattern governs.
- If a buyer-supplied flat pattern governs, state it on the drawing, so the shop does not re-develop it.
- Keep holes, slots, and cutouts away from bend zones by the distance stated on the drawing; features too close to a bend distort during forming.
- Record grain direction when it matters for cosmetics or for cracking on tight bends.

## 5. Bend sequence and tool notes

- State a bend sequence only when the sequence changes the result, such as when a later bend would collide with tooling or when a return flange closes access.
- Name tool limits when a flange is short or a return is deep, and let the shop propose a substitute tool or radius for approval.
- Any substitute radius or tool needs buyer approval written on the drawing revision.

## 6. First-article angle checks

| Check | Method to record |
| --- | --- |
| Functional angle | Measured free-state or clamped, as the drawing states |
| Flange position relative to the locating feature | Checked against the machined frame or a fixture that represents it |
| Hole alignment at the interface | Trial fit to the machined frame, with the fastener float recorded |
| Flange flatness at the contact face | Checked free-state or clamped, as the drawing states |
| Bend adjustment | Any adjustment to the bend program after the first article is recorded with the revision |

Inspection of functional angles and interface fit can be recorded with CMM inspection where the geometry suits it; see https://everoyalprecision.com/facilities/ for inspection context.

## 7. Review checklist

- [ ] Each bend has a role: functional, locating, free, or cosmetic.
- [ ] Functional and locating bends name the check state: free-state or clamped.
- [ ] Clearance or float is provided where springback can move a feature that meets the frame.
- [ ] Flat-pattern authority is stated: shop-developed or buyer-supplied.
- [ ] Holes and cutouts near bends respect the distance on the drawing.
- [ ] Bend sequence is stated where it matters.
- [ ] Substitute radii or tools need written buyer approval.
- [ ] First-article bend adjustments are recorded with the drawing revision.
- [ ] All values are on the released drawings and subject to 2D drawing review.

## 8. Relation to the other documents

Interface ownership and fastener float are in [SHEET_METAL_TO_CNC_FRAME_INTERFACE.md](sheet-metal-to-cnc-interface.md). Hardware and datum transfer are in [SELF_CLINCH_HARDWARE_AND_DATUM_TRANSFER.md](self-clinch-datum-transfer.md).
