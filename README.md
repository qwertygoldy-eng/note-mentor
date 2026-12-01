# Note Mentor

Sing or speak → get **note-accurate feedback**: which notes you hit, where you
drifted, and a coach's drill to fix it. Frontend-only, built for
[Pollinations quest #20022](https://github.com/pollinations/pollinations/issues/20022)
("practise speaking or singing and get feedback on what they said or sang").

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## What it does

1. **Pitch detection runs 100% locally** — autocorrelation f0 on WebAudio, no
   audio ever leaves the device. Live volume meter, pitch canvas (A0–C8), steadiness %.
2. **Pollinations turns numbers into coaching** — only aggregate integers go to
   the text model (steadiness, note names hit, drift count, RMS). The model
   answers: one strength, one specific fix, one 10-minute drill.
3. **Users pay from their own balance** — `<polli-connect>` sign-in
   (Pollinations Pay); a keyless fallback covers the first free try.

## Why reviewers should care

- **Privacy-first architecture**: microphone audio is never uploaded. Only a
  few integers are sent for coaching. Rare among "sing and get feedback" apps.
- **~0.003 Pollen per report** — text-model only, no audio transcription needed.
- Works on any device with a mic; no server, no build step, single HTML file.
- Agent skill included (Agent Skills format) for coding agents to embed
  vocal-coaching stats→advice flows in their own apps.

## Files

| Path | What it is |
|---|---|
| `note.html` | The whole app: WebAudio pitch detection + coach call + UI. |
| `SKILL.md` | Agent skill describing the stats→coach pipeline. |

## Billing

| Call | Cost |
|---|---|
| Coaching report (text model) | ~0.003 Pollen |
| Typical session (5 reports) | ~0.015 Pollen |

## License

MIT.
