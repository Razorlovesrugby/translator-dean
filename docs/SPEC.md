# Live Japanese to English meeting translator: spec

Status: draft for review, 29 Dec 2026. Nothing is built yet.

## 1. Goal

Put an iPhone on the table in a Japanese-language meeting and read a continuous
English translation, with the Japanese transcript and speaker labels.
No hardware beyond the iPhone.

### Success criteria (measured in a real room)

| Measure | Target |
|---|---|
| Japanese text appears | under 1 s after speech |
| English is readable | under 3 s after the clause ends |
| Continuous session | 3 hours without losing transcript |
| Speaker labels | correct for most turns with 4 to 6 people near the phone |
| Running cost | under $1 per meeting |

These are targets, not vendor guarantees. Japanese puts the verb last, so any
accurate translation has to wait for much of the sentence. That lag is linguistic.

### Out of scope for v1

Spoken English output, translating the user's English into Japanese, capturing
Zoom/Teams audio on the same phone, multi-user accounts, App Store release.

## 2. Architecture

```
iPhone (web app on Home Screen)
  microphone -> 16 kHz mono PCM -> WebSocket ----> Soniox stt-rt-v6
  screen     <- Japanese + English + speaker  <---- (one stream)
  IndexedDB  <- transcript saved on the phone

Small server function
  checks passcode -> returns a short-lived Soniox key
```

Audio goes straight from phone to Soniox. The server function never sees audio or
text. The permanent API key stays on the server.

### Why Soniox

One stream returns transcript, translation and speaker labels, so there is no
second service in the live path to add delay and cost.

| Option | Live cost | Japanese + English + speakers in one stream | Verdict |
|---|---|---|---|
| Soniox `stt-rt-v6` | about $0.18/hour | Yes, per docs and SDK; confirm in phase 0 | Use |
| OpenAI `gpt-realtime-translate` | $0.034/min, $2.04/hour | No speaker labels found | About 11x the cost |
| Deepgram / ElevenLabs / Speechmatics + LLM | transcription from about $0.20/hour, plus LLM | Needs a second translation step; Japanese live diarization not confirmed | Fallback |
| WhisperLiveKit (open source, Apache-2.0) | no API fee, but needs a server, realistically with a GPU | Yes, but default diarization is capped at 4 speakers | Only if audio may not go to a vendor |
| Browser speech recognition | free | No translation or speaker labels | Reject |

No independent benchmark comparing these providers on Japanese was found. Soniox
publishes favourable Japanese figures, but its own pages disagree with each other.
Phase 0 exists to settle accuracy on real audio.

## 3. Live session configuration

```ts
{
  model: 'stt-rt-v6',
  audio_format: 'pcm_s16le', sample_rate: 16000, num_channels: 1,
  language_hints: ['ja', 'en'],
  enable_language_identification: true,
  enable_speaker_diarization: true,
  enable_reconnect: true,
  translation: { type: 'one_way', target_language: 'en' },
  context: {
    general: [{ key: 'domain', value: 'Japanese company board meeting' }],
    terms: [/* directors, products, subsidiaries */],
    translation_terms: [/* { source: '稟議', target: 'ringi approval' } */]
  }
}
```

- **Endpoint detection stays off initially.** Soniox says it reduces speaker
  accuracy. Compare on and off in phase 0, because it may shorten the lag.
- **Send raw PCM through an AudioWorklet**, not the SDK's default `MediaRecorder`
  source. This avoids depending on which container Safari produces.
- **Start with echo cancellation and noise suppression off.** They are tuned for
  one close voice and can suppress people across a table. Test auto gain both ways.
- **Provider limits:** 300 minutes per stream, 15 speakers per session.
  Temporary keys last at most 1 hour, but only need to be valid when connecting.

## 4. Screens

**Setup:** meeting name, glossary (saved between meetings), Start.

**Live (main screen):**
- Large English text, smaller Japanese beneath. Toggle Japanese off.
- Colour-coded speakers. Tap "Speaker 2" to rename to "Tanaka" throughout.
- Provisional text is grey, final text is solid.
- Auto-scroll, with a "Jump to live" button after scrolling back.
- Star a line to revisit. Pause. Text size.
- Always visible: microphone level, connection state, elapsed time. A silent
  failure during a meeting is the worst outcome.

**History:** past meetings stored on the phone, export as text, delete.

## 5. iPhone constraints

| Constraint | Handling |
|---|---|
| Web apps cannot be relied on to record when locked or in the background | Keep app open; hold a screen wake lock (Home Screen apps need iOS 18.4+) |
| A phone call or Siri can take the microphone | Detect mute/ended events, show a loud alert, offer one-tap resume |
| Network drops | SDK reconnect (up to 20 s); after that start a new stream and mark the gap |
| Speaker numbers reset on a new stream | Mark the break and let the user relabel |
| Battery, with screen on for hours | Dark theme; bring a charger |
| Distant or overlapping speech | Phone central, on a soft surface, away from laptops and projectors |

Distance is the biggest threat to accuracy. If phase 0 shows that far speakers fail,
an external USB-C or Lightning conference microphone is the one hardware purchase
worth considering. Do not buy it before testing.

If background recording proves essential, the same design can be wrapped as a native
iOS app later.

## 6. Confidentiality

Board discussion may include unpublished financial or deal information.

- Obtain the chair's or company secretary's approval before using this in a meeting.
  Research indicates participant recording is generally lawful in Japan, but company
  policy, director duties and APPI rules on overseas transfer are separate. Ask counsel.
- Soniox states that real-time requests are not stored and are not used for training.
- Soniox documents a Japan region (`api.jp.soniox.com`), which needs a project and key
  created for that region. Use it. Account and billing metadata may still leave Japan.
- Do not save audio. Save transcripts only on the phone, with an option to save nothing.
- Protect the key function with a strong passcode and rate limit, and set a monthly
  spending cap in Soniox.

## 7. Cost

| Item | Estimate |
|---|---|
| Live transcript + translation | $0.18/hour, so $0.36 for a 2-hour meeting |
| 10 hours a month | about $1.80 |
| Hosting | expected to fit a free tier |
| Optional AI summary per 2-hour meeting | about $0.01 (Claude Haiku 5.5) to $0.25 (Claude Opus 5.6) |

Summary costs assume about 40,000 input and 3,000 output tokens.

## 8. Stack

TypeScript, React, Vite, `@soniox/client` (MIT) in the browser, `@soniox/node` in one
serverless function, IndexedDB for storage. No database and no user accounts.
Host on Vercel or Cloudflare.

## 9. Build plan

**Phase 0: prove it in the room.** Try the ready-made Soniox iPhone app, plus a bare
test page showing raw output from the configuration above. Use 15 minutes of
non-confidential Japanese with 3 or more speakers at a real table.
*Gate: can you follow the conversation? If the ready-made app is good enough, stop.*

**Phase 1: usable MVP.** Live screen, speakers, wake lock, reconnect, key function,
passcode, local autosave.
*Gate: a 3-hour soak test on the iPhone, including a network drop and an incoming call.*

**Phase 2: meeting quality.** Glossary, speaker renaming, stars, history, export.

**Phase 3: only if needed.** AI summary and action items; an LLM pass that rewrites
finished English lines using meeting context; "what did they just decide?" button.
These send text to a second vendor, so they need the same approval as section 6.

## 10. Open questions

1. How many people, and how large is the room?
2. In person only, or hybrid with remote speakers on a room loudspeaker?
3. Is a third-party cloud service permitted by the company?
4. Which iPhone model and iOS version?

## 11. Evidence

Read directly: `@soniox/client` 2.7.2 and `@soniox/node` type definitions
(configuration, key limits, reconnect) and the WhisperLiveKit README.
Vendor pages were read through search summaries, not opened directly. Recheck prices,
retention and the Japan region before purchase.

- https://soniox.com/docs/stt/concepts/speaker-diarization
- https://soniox.com/docs/translation/stt-translation/rt-translation
- https://soniox.com/docs/api-reference/stt/websocket-api
- https://soniox.com/docs/data-residency
- https://soniox.com/policies/privacy-policy
- https://soniox.com/speech-translation
- https://developers.openai.com/api/docs/pricing
- https://github.com/QuentinFuxa/WhisperLiveKit
- https://developer.apple.com/documentation/safari-release-notes/safari-18_4-release-notes
- https://www.recordinglaw.com/world-laws/world-recording-laws/japan-recording-laws/
