---
name: user-soldering-experience
description: The pinball owner is not very experienced with soldering and fears lifting traces or pads on the Power Driver board
metadata:
  node_type: memory
  type: user
  originSessionId: 67a0b140-c89f-4ca5-be8f-b924fa2c867f
  modified: 2026-12-08T07:00:00.000Z
---

The user (owner of the Bally The Shadow) says they are not very experienced and fear overheating a trace or lifting pads when repairing the Power Driver board (stated 2026-10-25).

When the bench repair comes, give conservative, step-by-step soldering guidance: cut the old transistor legs close to the body and remove each leg separately, add flux and fresh solder before desoldering, keep heat short (3–5 s per pad), use a temperature-controlled iron with a large enough tip, practise on scrap boards first. Mention that a lifted pad is repairable and that the board work can be delegated to a repairer, since the machine-side checks need no soldering. See [[shadow-diagnostic-method]].

Equipment (stated 2026-12-07): the user has a temperature-controlled soldering iron, a Stannol X32-10i no-clean flux pen, leaded solder (Sn60Pb39Cu1), desoldering braid and a pump; no isopropyl alcohol yet (to buy before soldering). Iron settings advised on 2026-12-08, when the user asked whether to keep it at max: 330 °C for normal joints, 350–370 °C for desoldering and heavy pins, never above ≈ 380 °C. Their station has no °C scale (a knob over a yellow–orange–red arc, photo 2026-12-08), so give settings as a solder-melt test (start at mid-arc, solder must melt instantly and stay shiny; flux crackling and dull solder = too hot), not as °C values alone. The user first postponed soldering to a later session (no isopropyl alcohol), then did a first job anyway the same evening.

First solder job (2026-12-07, result received 2026-12-08): a wire jumper J125-9 ↔ J126-8 on the solder side, redone once with another wire; electrically good (three tests passed). Observed tendencies: too much solder on one joint (ball shape hiding the pin), flux charred by long heating on the other, and reworking or redoing joints for looks. How to apply: before each soldering step, remind them to stop feeding solder once the pad is covered and to keep heat short; advise against cosmetic rework of a joint that passes its tests (each reheat stresses the pad); before cutting a part, have them confirm its identity with a measurement (for R153: the only 0.22 Ω row resistor reading OL).
