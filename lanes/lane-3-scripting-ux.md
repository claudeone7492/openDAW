# Lane 3 — Scriptable devices, UX, platform

Branch: `lane/3-scripting-ux`

## Assigned upstream issues

| # | Title | Type | Priority |
|---|---|---|---|
| 487 | Scriptable devices: local storage API (save/load patterns, waveforms) | feature | P1 |
| 489 | Scriptable modulator: script-driven mod source with custom views | feature | P2 |
| 388 | Shared source files linkable in the scripting editors | feature | P2 |
| 84 | Store project's editing progress in IndexedDB | feature | P1 |
| 92 | Light contrast theme support | feature | P2 |
| 185 | Clip view issues (clips draggable into shadowed space) | ux | P2 |
| 249 | File evaluation and choosing | ux | P2 |
| 513 | Keep frozen state of an audio-unit | feature | P2 |
| 408 | Composite drag UX | ux | P3 |
| 354 | Multiple projects | feature | P3 |
| 327 | "Deleted tracks" pan | feature | P3 |
| 532 | Autotune: choose a custom set of notes | feature | P3 |
| 322 | Ambisonic support | feature | P3 |
| 245 | Podcast recording | feature | P3 |
| 452 | Client-side audio-to-MIDI (MuScriptor ONNX/WebGPU) | feature | P3 |
| 485 | Vibe Plugin support | feature | P3 |
| 589 | Native desktop audio engine & VST3/AU | feature | P3 |
| 23 | Native version | feature | P3 |

## Order of work

1. #84 — IndexedDB backup of editing progress + restore prompt on reopen. Self-contained, no engine risk.
2. #185 — clip drag bounds: clamp to the visible clip area.
3. #92 — light theme: token-level change only, no per-component hardcoding.
4. #487 — storage API for scriptable devices (schema + versioning).
5. #513 — persist frozen state in the project.
6. Everything else is proposal-only: write a design note in `lanes/reports/lane-3.md`; do not implement native/VST3/ambisonic/podcast in this lane.

## Out of scope

Audio engine, export, MIDI input (lanes 1–2). No new npm dependencies without admin approval.
