---
name: shadow-diagnostic-method
description: "How the user wants the Bally The Shadow pinball repair diagnosis run (one measurement at a time, journal file, challenge hypotheses, annotated images of board parts)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 67a0b140-c89f-4ca5-be8f-b924fa2c867f
  modified: 2026-12-14T21:08:13.923Z
---

For the Bally The Shadow (1994, WPC-S) Power Driver diagnosis, guide exactly one manipulation or measurement per message (where, how, how to interpret), then wait for the result. Off-power checks first, account for charged capacitors, and never suggest powering on before the pre-reconnection checklist is done. Treat the user's recollections as uncertain, never as confirmed diagnoses, and contradict them when evidence requires. Answer in French.

Whenever a message mentions a board component, connector, fuse or test point, also send an annotated image showing where it is (user asked on 2026-10-25). Use the user's own photo when it covers the spot; otherwise annotate the manual's layout (page 2-9) rotated 90° clockwise, which matches how the board is mounted in the backbox (J130 at the bottom, J101 on the right, fuses F101–F105 vertical with F101 left and F105 right). A pre-rotated copy is in `docs/manuel-the-shadow/2-9_PD_implantation_orientee-comme-montee.png`. Draw with PIL, save in `photos/`, send with SendUserFile.

Before asking for a series of measurements, say in one or two sentences what it protects against (the goal is never to reconnect a repaired Power Driver into a fault), and keep the series minimal: skip values already measured, try the most likely point first. The user questioned a 16-reading table ("À quoi ? Est-ce que ça me sert ?").

When a measurement is on a harness plug, write "fiche débranchée, côté fils". On 2026-11-01 the user probed the board header (embase J138) instead of the plug. The board's drivers and the big supply capacitors then gave a misleading reading that kept climbing.

The user's multimeter is manual-ranging, with no auto mode: always name one range (200 Ω, 20 kΩ, 200 kΩ or 2 MΩ) and never write « ou automatique » (the user complained on 2026-12-25). It reads millivolts in diode mode. Its probe leads read about 0.4 Ω on their own, so treat ≈ 0.4 Ω as a dead short. A reading that keeps climbing means a big capacitor is charging: C8 on the 50 V, C11 on the 20 V, C6/C7 on the +18 V. Ask which range each resistance was read on, and never compare values from two ranges: through a diode, the same healthy output reads about 180 kΩ on 200 kΩ and 0.8–1.0 MΩ on 2 MΩ (false alarm on J127 pin 9, 2026-12-25).

**Why:** the user asked for this explicitly; earlier unstructured measurements did not validate anything, and the Power Driver was already damaged several times. Finding parts from designators alone was hard for them.

**How to apply:** start each session by reading `journal-diagnostic-the-shadow.md` (project root) and the `docs/` and `photos/` folders next to it (manual pages, A-12697 schematic, user photos); update the journal after each significant step (measurement table, hypothesis status, next step). The manual's fuse table swaps F104 and F105 (the Power Driver schematic is right: F104 → J107-2 Red-Brown, F105 → J107-3 Red-Black) and its solenoid table has errors (Sol 08 is on Red-Black), so map coil supplies by measurement.

- Annotated images: send them with SendUserFile (display render). A markdown image link `![...](photos/...)` does not show for the user (seen 2026-11-05).
- PIL works with plain `python` (2026-12-25), but not with `python -I`, which hides the user site-packages. The scanned PDFs (A-12697 schematic in `docs/`, WPC schematics 16-9473-1 from PinWiki) hold CCITT G4 images: extract them with a small Python script that wraps each stream in a TIFF header, then open them as images. pdftoppm is missing, so Read cannot render them.
- Before saying which harness or plug feeds what, read `docs/manuel-the-shadow/3-27` to `3-29` first (this machine's PD connector pin list, e.g. J117 → J606 display power), then ask about the user's own plug labels. Generic WPC schematics and schematic labels (« B.B. », « CAB ») can differ from the machine. Never state that the user swapped or misplugged something on documentation alone: on 2026-12-14 the user objected (« Pourquoi est-ce que tu me dis que j'ai inversé J116 et J117 ? »). Their labels from ~10 years ago differ from the manual: their 3-wire « J116 » = manual J117 (display power, established). Their « J117 » and « J118 » plugs both have 2 wires, while the manual lists two 3-wire plugs (J116 playfield with +5 V, J117 display) and one 2-wire plug (J118 cabinet). This gap was still unexplained on 2026-12-14; check pin positions, colours and destinations before plugging the playfield supply in E3. J116/J117/J118 are in parallel on the PD, so which header a plug sits on is harmless. Don't extrapolate a label mapping from partial evidence: a guessed « three-plug offset » was refuted the same evening.
- A dimly lit indicator LED does not prove a supply. On 2026-12-14, D10 on the display controller lit at about 2 V of « phantom » power fed back through the CPU data lines. Measure the voltage instead.
- The user sometimes runs a step on their own (did E1 on 2026-12-14 before the E0 checks were confirmed). At the end of a session, leave the machine in a state that is safe for any next power-on, and ask for results before moving on.
