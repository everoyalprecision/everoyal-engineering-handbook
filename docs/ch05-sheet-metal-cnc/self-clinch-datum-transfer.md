# Self-Clinch Hardware and Datum Transfer on Robot Sheet-Metal Enclosures

Self-clinch fasteners — nuts, studs, standoffs, and locating pins pressed into sheet metal — let a thin formed panel carry threads and location for a machined frame, a board, or a second panel. They also change the part: the clinch displaces sheet material, can mark the opposite face, and can shift when it sits near a bend. When the hardware carries location, the datum scheme has to travel from the flat blank, where the holes are cut, to the formed part, and then into the assembly on the machined frame.

This document records those choices.

## 1. Hardware types and roles

| Hardware | Typical role in a robot enclosure | Interface note |
| --- | --- | --- |
| Clinch nut | Thread on a thin panel for a screw from the frame or cover side | Fixed or floating type; floating type gives alignment room |
| Clinch stud | Threaded pin on a panel for a nut from the other side | Stud length and squareness affect assembly |
| Clinch standoff | Spacer carrying a board, a second panel, or a sensor | Height and squareness after clinching and finishing |
| Clinch locating pin | Locates a panel on a machined frame or a board on a panel | Pin position depends on hole position in the flat blank and on forming |
| Flush fastener | Fastener that leaves the outer face flush | Cosmetic outer face; check the opposite-face mark |

## 2. Identify hardware on the drawing

- Name each hardware item by part number or equivalent, with material and finish.
- State the installation side, because the clinch head and the displaced material sit on one side.
- State whether the hardware is installed before or after forming, and before or after finish.
- Mark keep-outs for finish where threads must stay clean, per the finishing plan.
- List approved substitutes, or state that substitutes need buyer approval.

## 3. Installation side and sequence

| Sequence question | Why it matters |
| --- | --- |
| Hardware before or after forming | Hardware near a bend can distort during forming; forming first can limit tool access |
| Hardware before or after finish | Finish can fill threads; threads may need protection, or hardware may be installed after finish |
| Hardware before or after welding or joining | Heat and distortion can affect installed hardware |
| Access for the installation press | Closed boxes and deep returns can block the press tooling |

Record the chosen sequence on the process plan and keep it with the drawing revision.

## 4. Hardware near bends and edges

- Keep hardware holes away from bends and edges by the distance stated on the drawing and the hardware maker's guidance.
- A hole too close to a bend can move or distort when the bend is formed.
- A hole too close to an edge can bulge the edge when the hardware is clinched.
- Where hardware must sit near a bend, consider installing it after forming, and check tool access.

## 5. Installed-hardware checks

| Check | What to record |
| --- | --- |
| Hardware identity | Part number and lot, matched to the drawing |
| Installation side | Matches the drawing |
| Seating | Hardware sits fully seated, flush as intended |
| Thread condition | Thread accepts the mating fastener after finishing |
| Opposite-face mark | Acceptable on cosmetic faces, as the drawing states |
| Position | Hardware position relative to the locating datum |
| Squareness | Stud or standoff squareness where the assembly depends on it |

## 6. Datum transfer

Datum transfer is the written path that carries location from one state of the part to the next.

| Stage | Datum question | Record |
| --- | --- | --- |
| Flat blank | Which edges or holes locate the blank when hardware holes are cut or punched | Blank datum edges or holes |
| Hardware installation | Which blank datum locates the hardware holes | Hardware position relative to blank datum |
| Forming | Which features survive forming as locating features | Formed locating feature, such as a locating hole, pin, or tab |
| Formed part | Which formed features define the part datum scheme | Formed-part datums on the drawing |
| Assembly on machined frame | Which machined-frame datum the formed part locates to | Assembly datum and locating interface ID |
| Inspection | Which datum the inspection uses at each stage | Inspection datum per stage |

Rules:

- Prefer to locate hardware holes from the same blank datum that later relates to the formed locating feature.
- If the formed locating feature is a clinch pin, record that the pin position depends on the blank hole position and on forming.
- If the formed part locates on the machined frame, name the machined-frame datum in the assembly drawing.
- Keep inspection datums consistent across stages, or write the transfer when a datum changes.

## 7. Review checklist

- [ ] Every clinch fastener, standoff, and pin is identified by part number or equivalent.
- [ ] Installation side and sequence relative to forming and finishing are stated.
- [ ] Hardware near bends and edges respects the stated distance.
- [ ] Thread protection during finishing is planned where needed.
- [ ] Installed-hardware checks are listed for the first article.
- [ ] The datum path from flat blank to formed part to machined frame is written.
- [ ] Locating hardware is distinguished from floating hardware.
- [ ] All values are on the released drawings and subject to 2D drawing review.

## 8. Relation to the other documents

Interface ownership is in [SHEET_METAL_TO_CNC_FRAME_INTERFACE.md](sheet-metal-to-cnc-interface.md). Bend roles and springback clearance are in [BEND_SPRINGBACK_CLEARANCE.md](bend-springback-clearance.md).
