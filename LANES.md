# Lane coordination — openDAW fork

Admin conversation (reports land here): `e1db22aa33924b7693fda885f9502ed9`

Upstream: https://github.com/andremichelle/openDAW (read-only for us)
Fork: https://github.com/claudeone7492/openDAW
Mirror: https://gitlab.com/bossblingzs/opendaw

## Rules

1. One branch per lane. Never commit to `main`.
2. Only touch the files your brief names. If a fix needs a shared file another lane owns, stop and write it in your report instead of editing it.
3. Every change needs a test or a documented manual check. `npm run build` and the touched package's tests must pass.
4. No reformatting, no dependency bumps, no `package-lock.json` churn, no renames outside your scope.
5. Commit style: `laneN(<area>): <what> (#upstream-issue)`. One logical change per commit.
6. Open one PR per lane against `claudeone7492/openDAW:main`. Body must list every upstream issue with `Refs #NNN` (never `fixes` — upstream closes those, we do not).
7. Final report: `lanes/reports/lane-N.md` on your branch, plus the same text as a comment on your lane tracking issue.

## Branches

| Lane | Branch | Scope |
|---|---|---|
| 1 | `lane/1-audio-bugs` | Playback/export correctness, audio clip + stretch + synth envelopes |
| 2 | `lane/2-midi-input` | MIDI, input devices, hardware latency, modulation control |
| 3 | `lane/3-scripting-ux` | Scriptable devices, UX/platform, native/plugin, project management |

## Merge order

Lane 1 → Lane 2 → Lane 3. Lane 1 owns `packages/studio/core/src/**` DSP paths and lands first to keep the audio engine stable for the others.
