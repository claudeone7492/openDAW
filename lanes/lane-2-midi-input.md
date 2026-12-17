# Lane 2 — MIDI, input devices, hardware latency, modulation

Branch: `lane/2-midi-input`

## Assigned upstream issues

| # | Title | Type | Priority |
|---|---|---|---|
| 493 | MIDI note played during count-in is dropped or snapped to the downbeat | question/bug | P0 |
| 355 | Hardware latency compensation | feature | P1 |
| 498 | MIDI sustain support | feature | P1 |
| 597 | MPE (MIDI Polyphonic Expression) | feature | P1 |
| 512 | MIDI output should record audio from hardware | feature | P2 |
| 277 | Werkstatt MIDI input | feature | P2 |
| 560 | Track input devices and armed tracks per user (live rooms) | feature | P2 |
| 270 | Automating enable/disable of effects is not possible | feature | P2 |
| 139 | Parameter modulation controllers (envelope follower etc.) | feature | P3 |
| 604 | Modulator rework (per-track/per-effect instead of global page) | feature | P3 |

## Order of work

1. #493 — reproduce with SDK 0.0.176: note inside count-in is dropped or snapped. Fix the count-in → transport boundary so note-on lands at its real time; make the audio recorder use the same pickup.
2. #355 — hardware latency compensation: a per-device offset applied to recorded input and to MIDI output.
3. #498 — sustain: pedal CC64 into a parameter that holds note-off.
4. #597 — MPE: per-note channel/pitch/pressure/CC74 routing. Land as an opt-in input mode.
5. #560 — move input device + arm state out of the shared capture box into per-user state.
6. Remaining items only if 1–5 are done and green.

## Out of scope

DSP/export fixes (lane 1), scripting/UI (lane 3). Do not refactor the modulator UI — #604 is a design change; propose it, do not land it.
