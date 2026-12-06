# Controller configurations and alternatives

## Present reference exercised in FC02

| Input | Context and meaning |
|---|---|
| Left/right sticks | Movement and camera aim respectively. Neutral steer, camera-only and sustained hold are distinct requests. |
| RB/LB | Rise/descent in world flight. |
| D-pad Left | Near/Far world framing. Framing can change while the same effect is eligible. |
| X | Pulse; hold for charge when eligible. |
| RT | Absorb/pull where context owns it. In the enabled CoreFlow profile an eligible press may request analog Shelf Flow. Preserve per-press arbitration and the effect’s own acceptance. |
| LT | Stabilize and eligible aim/grip context. |
| A | Interact/commit. LT+A grips or deliberately releases in eligible material context. |
| Held X + A with LT | Existing authorized directed grain release, using ready/charge and grip intent from the route. Release X afterward. Result motion and impact are independently adjudicated. |
| B | Cancel in supported contexts. |
| Y | Core Inspection. Core Work entered by D-pad Down from inspection; it maintains separate contextual controls. |
| Shift+M / Shift+T | Mark and export engineering evidence; separate from ordinary physical input. |

These are confirmed against the named candidate sources and run sheets. Room-specific joystick deadzones and full historical keyboard/gamepad configurations cannot be recovered exhaustively from the scroll. [PLAYTEST.md](https://github.com/vrocchino45-eng/BLOB-HOST-CORE/blob/83daf977d77f8496f9c6078eca5fb9941988d855/docs/planning/fc02/PLAYTEST.md) · [ControlMap.js](https://github.com/vrocchino45-eng/BLOB-HOST-CORE/blob/e39dd39e38656528c0f40d1ff16fa4e0db2080e8/src/input/ControlMap.js) · [DIRECTOR-REPORT.md](https://github.com/vrocchino45-eng/BLOB-HOST-CORE/blob/860a967996bd0c43ef45d37d0fc7bd70c4e89574/docs/planning/fc03-c/DIRECTOR-REPORT.md)

## Recovered historical alternatives

- Visual evidence for CX-A–J lists neutral, RT held/release, camera-only, against/with/across current, release steering and separate experimental persistent lock and drag toggle. Held RT with neutral steering did not hold physical orientation. [V01-W05](../01-Original-Transcripts/V01-VERIFIED-WITNESSES.md#v01-w05) · [V02-W02](../01-Original-Transcripts/V02-VERIFIED-WITNESSES.md#v02-w02) · [V03-W01](../01-Original-Transcripts/V03-VERIFIED-WITNESSES.md#v03-w01)
- The CX02 opt-in intent lock changes demand suppression and accepted-current exposure while retaining the positions in the studied replay. It carries no mapped, released production binding here. Footage does not establish human comfort or direct driver input loss. [V03-W01](../01-Original-Transcripts/V03-VERIFIED-WITNESSES.md#v03-w01)
- RA-A04 defines immediate, hold, combined, context, work, camera and release as distinct user intentions and leaves existing assignments in place pending native and human evidence. Work versus World and range versus perspective have different meanings. [V04-W02](../01-Original-Transcripts/V04-VERIFIED-WITNESSES.md#v04-w02)
- Historical V001-style mockup shows X/RT/LT and A Interact. Earlier HC003I and HC004QC names in the FC03-C lineage include historical A Absorb / trigger vertical travel and X rising edge / contextual A Pulse listen alias, respectively. A schematic and an old checkpoint are weak authorities for present assignments. [V05-W05](../01-Original-Transcripts/V05-VERIFIED-WITNESSES.md#v05-w05) · [DIRECTOR-REPORT.md](https://github.com/vrocchino45-eng/BLOB-HOST-CORE/blob/860a967996bd0c43ef45d37d0fc7bd70c4e89574/docs/planning/fc03-c/DIRECTOR-REPORT.md)
- User preference witnessed in the footage includes distinguishing interaction intent in motion and camera from alignment/conduction, as discussed by the assistant and supported by the later FC02 design. Explicit user rejection of a specific button remap was not readable in the verified passages. No hypothetical controller layout is registered as approved.


## Additional baseline mapping details

The named source accepts N for Near/Far in World plus D-pad Left. D-pad Up/Down can perform vertical travel in world context, D-pad handles status navigation, and L3 is boost. View/Select and Menu/Start are Status Page offers. Core Work uses Left/Right for selecting a piece, LT inward, RT outward, A grab/place and left stick for held-piece movement. Keyboard compatibility uses WASD/arrows, C/Z or Page Up/Down, mouse/IJKL look, E interact, Left Mouse/X/Space Pulse, Right Mouse Absorb, Q Stabilize, F/V inspection or authored focus, G from inspection for Core Work, Escape Cancel and Tab Status Page. These are reference-candidate bindings with contextual receivers. [Control map](https://github.com/vrocchino45-eng/BLOB-HOST-CORE/blob/e39dd39e38656528c0f40d1ff16fa4e0db2080e8/src/input/ControlMap.js)

The visual Combined expression table describes functional relationships. It does not assign new chords to them. [Combined effects](../01-Original-Transcripts/V02-VERIFIED-WITNESSES.md#v02-w04)
