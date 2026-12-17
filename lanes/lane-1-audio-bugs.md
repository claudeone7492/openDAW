# Lane 1 — Audio correctness, clips, stretch, synth envelopes

Branch: `lane/1-audio-bugs`

## Assigned upstream issues

| # | Title | Type | Priority |
|---|---|---|---|
| 627 | Latency adds up really bad in iOS Browsers | bug | P0 |
| 606 | Neural Amp exports run 30 s past the song end (constant output offset above silence threshold) | bug | P0 |
| 516 | Safari: input peak meter reacts about 500 ms late | bug | P1 |
| 404 | openDAW sometimes hangs while loading a project | bug | P1 |
| 603 | Disable keytracking on the sampler | feature | P2 |
| 413 | Audio clip utilities | feature | P2 |
| 201 | Classic time stretch | feature | P2 |
| 209 | Paulstretch effect | feature | P3 |
| 149 | Separate envelopes for volume and filter in Vaporisatur | feature | P3 |
| 102 | Volume Envelope Device | feature | P3 |

## Order of work

1. #606 — export tail. Root cause is the silence threshold vs a constant DC/output offset from the Neural Amp device. Find where export decides "audio has faded", make the check offset-aware (mean removal or DC estimate), cap the 30 s extension.
2. #516 — Safari meter lag. Likely `requestAnimationFrame`/`analyser` timing under Safari's audio worklet scheduling; check the peak-meter path for a buffered read.
3. #627 — iOS latency accumulation. Suspect per-playback `AudioContext`/`baseLatency` accounting that keeps growing. Fix accumulation, not the first value.
4. #404 — project load hang. Look for a promise that never settles (IndexedDB read, sample fetch, worklet boot) and add a timeout + recoverable error.
5. #603 — sampler keytrack toggle: parameter + UI switch + engine respect.
6. Remaining features only if 1–5 are done and green.

## Out of scope

Anything MIDI/input-device (lane 2), scripting/UI/platform (lane 3), `package-lock.json`.
