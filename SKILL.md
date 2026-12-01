---
name: note-mentor
description: Sing or speak a line and get note-accurate feedback — pitch detected locally, coaching from Pollinations. Use when the user wants singing practice, speech coaching, pitch feedback, or "did I sing that in tune?".
---

# Note Mentor

Frontend-only vocal coach: pitch detection runs **100% locally** (autocorrelation
on WebAudio), Pollinations turns the numbers into a warm, actionable coaching
report. Users pay from their own balance via `<polli-connect>`.

## What it measures (locally, no audio leaves the device)

- **Volume** — RMS level while singing
- **Pitch** — autocorrelation f0 → nearest note (C0…B8), drawn live
- **Steadiness** — % of frames with a stable detected note
- **Drifts** — count of >12% pitch jumps between adjacent frames

## Workflow (agents)

### 1. Collect stats (browser-side, no API)

Record ~5 s, feed frames to autocorrelation, build:
`{steadiness %, note names hit, drift count, avg RMS}`.

### 2. Generate coaching

```
POST https://gen.pollinations.ai/v1/chat/completions
{"model":"openai/gpt-5.4-nano","messages":[
 {"role":"system","content":"You are a warm vocal coach. Given stats, give: 1) one strength 2) one specific fix 3) a 10-min drill. Max 70 words."},
 {"role":"user","content":"Steadiness 72%. Notes: A3, C#4, E4. Drifts: 9. RMS: 0.045."}],"max_tokens":160}
```

Fallback: same request to `text.pollinations.ai/openai?referrer=note-mentor`
with `model=openai-fast`.

### 3. Show the coach card

Plain-text feedback: strength → fix → drill. Never executed, always escaped.

## Why this design

- **Privacy first:** microphone audio never leaves the device; only aggregate
  numbers (a few integers) go to the LLM. Good default for a singing app.
- **Cost:** ~0.003 Pollen per coaching report (text model only) — no audio API needed.
- Keyless fallback lets a first-time visitor try once before signing in.

## Error handling

- 402 → budget exhausted; 429 → retry once after 10 s.
- Silence / no pitch detected → coach gets steadiness 0% and answers accordingly.

## Example

User sings a shaky scale → steadiness 58%, drifts 14 → coach: "strong low register;
support the top notes with breath — try the 10-min siren drill on 'ng'."
