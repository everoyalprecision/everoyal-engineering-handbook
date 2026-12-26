# Checklist: Humanoid and Service Robot Enclosures, Joint Housings, and Frames

Use this list against a specific drawing package. If an item does not apply, mark it not applicable and say why. Do not silently skip datum control, finish masking, or closeout documents.

## 1. Inputs and authority

- [ ] A current 2D drawing is included, with revision, units, projection, and a general-tolerance note for non-functional dimensions only.
- [ ] A current STEP (or equivalent solid) matches the 2D drawing. If the solid and the print disagree, the conflict is resolved before manufacture.
- [ ] Material and temper, or resin grade, are named on the print. “Aluminum” or “plastic” alone is not enough.
- [ ] Finish callouts are named by process and by face: anodizing, powder coating, as-machined, as-cast, as-printed, or as-fabricated.
- [ ] The part function is clear: cosmetic cover, structural frame, joint housing, actuator mount, or a combination.
- [ ] The manufacturer is treated as a build-to-print contract shop. Design authority stays with the customer unless a drawing change is agreed in writing.

## 2. Datum scheme

- [ ] Functional datums are taken from the features that actually locate the part in the assembly, not from a convenient raw face.
- [ ] Datum precedence is written on the print (A, then B, then C, or the equivalent).
- [ ] For a joint housing, the bearing bore and the flange face are the first datum candidates when they locate the joint.
- [ ] For a cover that seals, the gasket land is a datum candidate, not the outer styling surface.
- [ ] Mating parts that share an interface use complementary datum language.
- [ ] Clearance-hole patterns used only for fastening are not promoted to datums.
- [ ] Thin or curved skins use datum targets on locally stiff regions or designed pads when the complete face cannot rest stably.
- [ ] If the part is finish-machined from a near-net condition, the print shows both the process datums used to machine it and the functional datums used to inspect it.
- [ ] Manufacturing setups and inspection alignments use the same scheme, or any permitted transfer is written down.

## 3. Thin-wall shells and covers

- [ ] The nominal wall is as uniform as the design allows. Abrupt thickness changes are blended.
- [ ] Stiffness comes from ribs, local pads, and bosses rather than from thickening the entire skin.
- [ ] Rib roots and inside corners have a radius that a cutter, a mold, or a casting process can actually produce. A sharp CAD corner is not a plan.
- [ ] Long, thin floors have a workholding plan. Clamping on a weak wall is called out as a risk, not left to the machinist to discover.
- [ ] Cosmetic show faces are identified. Sink, tool witness, and rack marks are planned or accepted in writing.
- [ ] Edge distance around fasteners is reviewed where a thin flange could break out or visually deform.
- [ ] If the same geometry may later move from CNC to vacuum casting, rapid tooling, or another near-net process, draft and parting intent are considered now rather than after the prototype is frozen.

Starting wall values are not given here as shop defaults. Confirm wall, rib, and draft figures with the process and the material data for the actual part. Write accepted values on the print.

## 4. Joint housings, actuator mounts, and frames

- [ ] Load path is visible: which faces carry bolt preload, which faces carry bearing or reducer loads, and which faces are only covers.
- [ ] Actuator mounts have a flat, stiff land. The print states which faces are finished and which may remain as-fabricated or as-cast.
- [ ] Frame joints have a clear interface: dowels or designed locators for position, fasteners for clamp. Fasteners are not asked to locate and clamp at the same time unless the print says so.
- [ ] Cable, connector, and service cutouts are shown with keep-out and edge distance. Do not leave these as “to be decided in the model” after the housing is already machined.
- [ ] Weight-reduction pockets do not undercut a bearing wall, a mount pad, or a datum face.
- [ ] Assembly order is possible: fasteners, inserts, and connectors can be reached after the shell is closed, or the print shows a planned open-build sequence.

## 5. Bearing bores

- [ ] Each bearing bore has a nominal size, a tolerance or fit class, a datum relationship, and a surface-texture requirement on the print.
- [ ] A tight 0.01 mm-per-side bearing-bore requirement is applied only where the drawing specifies it. It is not extended to every hole, pocket, or cosmetic face.
- [ ] Fit intent is stated (for example, a housing fit versus a clearance for a carrier). Do not leave “press” or “close” as an email comment.
- [ ] Bore-to-flange and bore-to-bore relationships that affect the joint stack are toleranced, not left to a general note.
- [ ] If the part will be anodized or coated, the print says whether the bore is masked, sized after finish, or recut after finish.
- [ ] Inspection method for the bore is compatible with the datum scheme (how the part is held when the bore is measured).

## 6. Fasteners, inserts, and threads

- [ ] Thread type, size, depth, and relief are on the print. Blind holes have a usable thread depth and a drill-point allowance.
- [ ] Helical inserts or press inserts, if used, have a housing hole, a depth, and an installation note.
- [ ] Bosses are tied to a wall or a rib and have a flat land, counterbore, or spot-face.
- [ ] Through-holes near a show face have a plan for breakout, countersink, or plugging if appearance matters.
- [ ] Threads and close-clearance holes that must stay to print after finishing are on the mask or recut list.

## 7. Near-net processes (vacuum casting, rapid tooling, additive)

- [ ] Parting line and pull direction are shown, or a written assumption is agreed.
- [ ] Undercuts are named as side actions, loose pieces, or post-machined features. They are not hidden in the solid.
- [ ] Draft is present where the chosen process needs it, or zero-draft faces are explicitly designated for machining.
- [ ] Stock allowance is dimensioned on faces that will be recut to become datums, seal lands, or bearing bores.
- [ ] Vacuum-cast resins are accepted only for the duty on the print. A cosmetic cover and a structural housing are not treated as the same material problem.
- [ ] Additive parts have a build orientation note when orientation affects a datum, a seal, or a cosmetic face. Stock is left on faces that must be finished.

## 8. Sheet metal parts

- [ ] Material and thickness are a commercial stock size, not an arbitrary mid-gauge value.
- [ ] Bend radius, bend sequence if it matters, and hole-to-bend distance are stated.
- [ ] A flat pattern can be unfolded without tearing a feature that the print still shows as intact.
- [ ] Hardware (pem-style fasteners, standoffs, weld nuts) is specified by part or equivalent, with keep-out.
- [ ] Cosmetic faces, grain direction if it matters, and finish after forming are named.

## 9. Finishes: anodizing and powder coating

- [ ] The finish is named by type and by face, not only by a color word in an email.
- [ ] Alloy and temper are compatible with the intended shade and with any later color-match requirement.
- [ ] A physical standard is agreed when color matters.
- [ ] Rack points are acceptable, or a racking plan is written so that marks do not land on a show face.
- [ ] Mask list includes bearing bores, ground pads, threads, and any sealing land that must stay free of film.
- [ ] Dimensional effect of the film is considered on close features. Size after finish is either tolerated, masked, or recut.
- [ ] Powder coating has a film-thickness intent, an edge-coverage note where it matters, and a mask list for mounting faces.

## 10. Inspection and closeout documents

- [ ] FAI, if required, is ballooned against the drawing. Actuals are reported to the datum scheme on the print.
- [ ] MTR, if required, traces the issued material lot to the certificate for that alloy or resin.
- [ ] CoC, if required, refers to the agreed requirements for that order. It is not used as a silent substitute for FAI.
- [ ] Additional inspection is listed per order: extra samples, section cuts, or tighter reporting on named features.
- [ ] The document set is named on the purchase order or the acknowledged quote, so closeout is not improvised at packing.

## 11. RFQ package closeout

- [ ] STEP file, 2D drawing, finish notes, and the required document set are together.
- [ ] Open checklist items have an owner and a planned drawing change or a written waiver.
- [ ] No lead time, machine capacity, or registration claim has been added to this checklist or to the RFQ notes as a substitute for the print.

If a later section of a program changes the process (for example, a CNC cover moves to vacuum casting or to rapid tooling), re-run sections 3, 7, 9, and 10. Do not assume the first-article notes still apply.
