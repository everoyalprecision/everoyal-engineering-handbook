# Bearing-Bore Datum Annotation for Robot Joint Housings

This document describes how to choose and annotate datums for the bearing bores of a robot joint housing, and how to reference geometric controls to those datums. It is a method, not a tolerance table. Every tolerance value, fit, and surface-texture requirement comes from the released drawing and from the bearing or reducer manufacturer's interface data for the specific joint.

## 1. Start from how the housing is located in the joint

A datum scheme describes how the part is constrained, in an order that mirrors assembly. Before assigning letters, write down which features of the housing actually locate it against the mating link, the reducer, or the bearing:

- The face on which the housing seats against the mating part. This face often sets the orientation of the joint axis.
- The pilot or register diameter that centers the housing on the mating part, if one exists.
- The bearing bores themselves, which locate the bearing outer rings and therefore the axis of rotation.
- A clocking feature, such as a dowel hole or a locating slot, that fixes rotation about the joint axis.

Features that only fasten, such as clearance holes for screws, do not locate the housing and should not be promoted to datums. A bolt pattern can serve as a datum only when the design uses it to locate, and the drawing should then say so.

## 2. Datum precedence

Write the precedence on the print in the order the part is constrained. Two common arrangements for a joint housing are below. Neither is a default; the assembly decides.

| Arrangement | Typical primary datum | Typical secondary datum | Typical tertiary datum | When it fits |
| --- | --- | --- | --- | --- |
| Face-first | The seating face of the housing against the mating link or reducer | The pilot or register diameter, or a bearing bore if there is no pilot | A clocking hole or slot | The joint axis is set by the face contact, and the housing is centered by a pilot |
| Bore-first | The axis of the main bearing bore | The face square to that bore, or a shoulder that locates the bearing axially | A clocking feature | The bearing bore is the feature that defines the axis of rotation in the assembly |

If the same housing has bores on two sides, or bores for two bearings on one axis, the drawing should state which bore establishes the axis and how the other bore relates to it. Leaving that relationship to a general note leaves the shop and the inspector to guess.

## 3. Selecting datum features

- Choose a datum feature that can be contacted repeatably. A face broken by pockets, slots, or a seal groove may not seat stably; datum targets on defined pads can be used instead, and their locations should be dimensioned.
- A bearing bore used as a datum is a datum feature of size. The drawing should state the material boundary condition that applies, using the symbols of the standard named in the drawing title block.
- If the housing is rough-machined, treated, and then finish-machined, the process may use temporary datums. Record those process datums on the process plan or the stock record (see [FINISH_STOCK_ALLOWANCE.md](finish-stock-allowance.md)), and keep the inspection datums the ones shown on the drawing.
- The housing and the link or reducer that mate with it should use complementary datum language, so that a position tolerance on the housing and on the link refer to the same physical contact.

## 4. Geometric controls referenced to the datums

Each bearing bore normally needs more than a diameter. The table lists the controls that commonly appear on joint housings and the question each one answers. Whether a control is needed, and its value, is a drawing decision.

| Control | Question it answers for a bearing bore |
| --- | --- |
| Size tolerance or fit designation | How large the bore is, and how the outer ring sits in it |
| Cylindricity or circularity | Whether the bore is round and straight enough along its length for the ring to seat evenly |
| Perpendicularity of the bore axis to a datum face | Whether the joint axis is square to the seating face |
| Position of the bore relative to the datum reference frame | Where the bore axis lies relative to the locating features |
| Coaxiality or runout between two bores on one axis, or between a bore and a pilot | Whether two features that share an axis actually share it |
| Parallelism or perpendicularity of a bearing shoulder to a datum | Whether the ring is pushed against a square stop |
| Surface texture on the bore and shoulder | The surface condition the bearing manufacturer or the design requires for the seat |

General tolerance notes apply to dimensions that carry no individual tolerance. They are not a substitute for the relationships in this table when those relationships affect the joint.

## 5. Drawing checks before release

- [ ] Every bearing bore shows its nominal diameter together with a size tolerance or a fit designation.
- [ ] Datum letters are assigned, and the datum reference frame is shown in the feature control frames that need it, in precedence order.
- [ ] The bore that establishes the joint axis is identifiable from the drawing.
- [ ] Relationships between bores on the same axis, and between a bore and its pilot, are controlled explicitly.
- [ ] Bearing shoulders and axial locating faces are toleranced relative to a datum.
- [ ] Surface texture is stated on the bore and on the shoulders where the design requires it.
- [ ] Threads, dowel holes, and seal grooves that relate to the bore are positioned from the same datum scheme.
- [ ] The drawing names the dimensioning and tolerancing standard that applies, so that symbols and modifiers are read under one set of rules.
- [ ] If a surface treatment is specified, the drawing states the condition in which the bore is to meet its requirement: as machined, masked during treatment, or finish-machined after treatment.
- [ ] The inspection alignment implied by the datum scheme is feasible, and the datum features can be reached and contacted.

## 6. Frequent annotation errors

- **Datum letters without precedence.** A, B, and C are listed, but the order in the feature control frames changes from one bore to the next without a design reason.
- **Bore controlled only by size.** The diameter has a tolerance, but nothing controls the squareness of the axis to the seating face or its position relative to the pilot.
- **Two coaxial bores with no stated relationship.** Each bore is toleranced on its own, and the coaxial relationship that the bearings depend on is missing.
- **Clocking left to clearance holes.** The angular position of features around the joint axis is referenced to a bolt pattern that does not locate.
- **Finish condition not stated.** The bore is dimensioned, but the drawing does not say whether the dimension applies before or after surface treatment.
- **Process datums shown as inspection datums.** Temporary features used to hold the part between stages appear on the released drawing as if they were functional datums.

## 7. Relation to the other documents

The datum scheme chosen here is the reference for the stock record in [FINISH_STOCK_ALLOWANCE.md](finish-stock-allowance.md) and for the alignment plan and dimensional report in [INSPECTION_DOCUMENTS.md](inspection-documents.md). If the datum scheme changes in a later revision, review both of those documents against the new revision.
