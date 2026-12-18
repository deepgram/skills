# Deepgram Speak API

Text-to-speech synthesis — convert text into natural-sounding audio.

## Documentation

- [Text-to-Speech Docs](https://developers.deepgram.com/docs/tts-rest)
- [API Reference](https://developers.deepgram.com/reference/deepgram-api-overview)

## Authentication

All API requests require authentication. Two methods are supported:

### ApiKeyAuth

Use `Authorization: Token <API_KEY>`
Example: `Authorization: Token 12345abcdef`


### JwtAuth

Use `Authorization: Bearer <JWT>`
Example: `Authorization: Bearer eyJhbGciOiJ...`



## REST API

### POST `/v1/speak`

Text to Speech transformation

Convert text into natural-sounding speech using Deepgram's TTS REST API

#### Query Parameters

- `callback` string — URL to which we'll make the callback request
- `callback_method` `POST` | `PUT` (default: `POST`) — HTTP method by which the callback request will be made
- `mip_opt_out` boolean (default: `false`) — Opts out requests from the Deepgram Model Improvement Program. Refer to our Docs for pricing impacts before setting this to true. https://dpgr.am/deepgram-mip
- `tag` string | string[] — Label your requests for the purpose of identification during usage reporting
- `bit_rate` `32000` | `48000` | number | number (default: `48000`) — The bitrate of the audio in bits per second. Choose from predefined ranges or specific values based on the encoding type.
- `container` `none` | `wav` | `wav` | `wav` | `ogg` (default: `wav`) — Container specifies the file format wrapper for the output audio. The available options depend on the encoding type.
- `encoding` `linear16` | `flac` | `mulaw` | `alaw` | `mp3` | `opus` | `aac` (default: `mp3`) — Encoding allows you to specify the expected encoding of your audio output
- `model` `aura-angus-en` | `aura-arcas-en` | `aura-asteria-en` | `aura-athena-en` | `aura-helios-en` | `aura-hera-en` | `aura-luna-en` | `aura-orion-en` | `aura-orpheus-en` | `aura-perseus-en` | `aura-stella-en` | `aura-zeus-en` | `aura-2-amalthea-en` | `aura-2-andromeda-en` | `aura-2-apollo-en` | `aura-2-arcas-en` | `aura-2-aries-en` | `aura-2-asteria-en` | `aura-2-athena-en` | `aura-2-atlas-en` | `aura-2-aurora-en` | `aura-2-callista-en` | `aura-2-cora-en` | `aura-2-cordelia-en` | `aura-2-delia-en` | `aura-2-draco-en` | `aura-2-electra-en` | `aura-2-harmonia-en` | `aura-2-helena-en` | `aura-2-hera-en` | `aura-2-hermes-en` | `aura-2-hyperion-en` | `aura-2-iris-en` | `aura-2-janus-en` | `aura-2-juno-en` | `aura-2-jupiter-en` | `aura-2-luna-en` | `aura-2-mars-en` | `aura-2-minerva-en` | `aura-2-neptune-en` | `aura-2-odysseus-en` | `aura-2-ophelia-en` | `aura-2-orion-en` | `aura-2-orpheus-en` | `aura-2-pandora-en` | `aura-2-phoebe-en` | `aura-2-pluto-en` | `aura-2-saturn-en` | `aura-2-selene-en` | `aura-2-thalia-en` | `aura-2-theia-en` | `aura-2-vesta-en` | `aura-2-zeus-en` | `aura-2-agustina-es` | `aura-2-alvaro-es` | `aura-2-antonia-es` | `aura-2-aquila-es` | `aura-2-carina-es` | `aura-2-celeste-es` | `aura-2-diana-es` | `aura-2-estrella-es` | `aura-2-gloria-es` | `aura-2-javier-es` | `aura-2-luciano-es` | `aura-2-nestor-es` | `aura-2-olivia-es` | `aura-2-selena-es` | `aura-2-silvia-es` | `aura-2-sirio-es` | `aura-2-valerio-es` | `aura-2-aurelia-de` | `aura-2-elara-de` | `aura-2-fabian-de` | `aura-2-julius-de` | `aura-2-kara-de` | `aura-2-lara-de` | `aura-2-viktoria-de` | `aura-2-beatrix-nl` | `aura-2-cornelia-nl` | `aura-2-daphne-nl` | `aura-2-hestia-nl` | `aura-2-lars-nl` | `aura-2-leda-nl` | `aura-2-rhea-nl` | `aura-2-roman-nl` | `aura-2-sander-nl` | `aura-2-agathe-fr` | `aura-2-hector-fr` | `aura-2-cesare-it` | `aura-2-cinzia-it` | `aura-2-demetra-it` | `aura-2-dionisio-it` | `aura-2-elio-it` | `aura-2-flavio-it` | `aura-2-livia-it` | `aura-2-maia-it` | `aura-2-melia-it` | `aura-2-ama-ja` | `aura-2-ebisu-ja` | `aura-2-fujin-ja` | `aura-2-izanami-ja` | `aura-2-uzume-ja` (default: `aura-asteria-en`) — AI model used to process submitted text
- `sample_rate` `8000` | `16000` | `24000` | `32000` | `48000` | `8000` | `16000` | `8000` | `16000` | `22050` | `48000` (default: `24000`) — Sample Rate specifies the sample rate for the output audio. Based on the encoding, different sample rates are supported. For some encodings, the sample rate is not configurable
- `speed` number (default: `1`, range: `0.7` to `1.5`) — Speaking rate multiplier that adjusts the pace of generated speech while preserving natural prosody and voice quality. Not yet supported in all languages.

#### Request Body

**application/json**

- `text` string **(required)** — Text to convert to speech. The limit is 2,000 characters per REST request. Requests that exceed the limit return HTTP `413`. Split longer inputs at sentence boundaries into chunks of 2,000 characters or fewer and send each chunk in a separate request.

#### Responses

**200**: Successful text-to-speech transformation
**400**: Invalid Request

### POST `/v2/speak`

Flux Text to Speech (batch)

Synthesize a complete block of text into a single audio response using Deepgram's Flux TTS batch (REST) API. Use this for pre-rendering fixed audio (IVR prompts, notifications, narration) where the whole text is known up front and you don't need incremental playback or interruption.

#### Query Parameters

- `callback` string — URL to which we'll make the callback request
- `callback_method` `POST` | `PUT` (default: `POST`) — HTTP method by which the callback request will be made
- `mip_opt_out` boolean (default: `false`) — Opts out requests from the Deepgram Model Improvement Program. Refer to our Docs for pricing impacts before setting this to true. https://dpgr.am/deepgram-mip
- `tag` string | string[] — Label your requests for the purpose of identification during usage reporting
- `bit_rate` `8000` | `16000` | `24000` | `32000` | `40000` | `48000` | integer | integer (default: `48000`) — The bitrate of the audio in bits per second. Choose from predefined ranges or specific values based on the encoding type.
- `container` `none` | `wav` | `wav` | `wav` | `ogg` (default: `wav`) — Container specifies the file format wrapper for the output audio. The available options depend on the encoding type.
- `encoding` `linear16` | `flac` | `mulaw` | `alaw` | `mp3` | `opus` | `aac` (default: `mp3`) — Encoding allows you to specify the expected encoding of your audio output
- `expressivity` `-2` | `-1` | `0` | `1` | `2` (default: `0`) — Expressive range of the generated speech, on a calm-to-animated axis. Accepted values: `-2`, `-1`, `0`, `1`, `2`. `0` (the default) is the voice's tuned delivery and the production-validated setting, with `-2` the calm end of the range and `2` the animated end. Supported on all Flux voices; applies to the whole request. Beta: behavior may change in future model versions, and non-default values increase the risk of hallucinations and pronunciation errors; audition before shipping. An invalid value is rejected with a `400` — `EXPRESSIVITY_OUT_OF_RANGE` for a value outside the range, `EXPRESSIVITY_INCREMENT_INVALID` for a fractional value. See [Expressivity](/docs/tts-expressivity).
- `model` string **(required)** — Flux TTS model used to synthesize the submitted text, in the form `flux-{voice}-{language}` (for example, `flux-alexis-en`). Required; unlike the v1 (Aura) endpoint there is no default and only flux models are accepted.
- `normalize_volume` boolean (default: `true`) — Normalizes the loudness of the generated speech to a consistent level across voices and requests. On by default; set to `false` to opt out. Peak limiting is applied either way.
- `sample_rate` `8000` | `16000` | `24000` | `32000` | `44100` | `48000` | `8000` | `16000` | `8000` | `16000` | `8000` | `16000` | `22050` | `32000` | `48000` (default: `24000`) — Sample Rate specifies the sample rate for the output audio. Based on the encoding, different sample rates are supported. For some encodings, the sample rate is not configurable
- `speed` number (default: `1`) — Speaking rate multiplier that adjusts the pace of generated speech while preserving natural prosody and voice quality. Accepted values run `0.5` to `1.5` in `0.05` increments. Not yet supported in all languages. When the text contains an inline pause marker, speed is capped at `1.15` (`PAUSE_SPEED_CAP_EXCEEDED` above that). A value other than `1.0` cannot be combined with inline pronunciation controls (`CONTROL_COMBINATION_INVALID`).
- `priority` `low` — Processing priority for asynchronous (callback) requests. The only supported value is low.

#### Request Body

**application/json**

- `text` string **(required)** — Text to convert to speech. The limit is 2,000 characters per REST request. Requests that exceed the limit return HTTP `413`. Split longer inputs at sentence boundaries into chunks of 2,000 characters or fewer and send each chunk in a separate request. For English, German, Dutch, French, Hindi, Italian, Japanese, Portuguese, Russian and Spanish, the server normalizes the text (numbers, dates, abbreviations) before synthesis; the other languages are in Early Access without text normalization, so write numbers and dates out in words. May contain inline pause controls (`\{pause:500ms\}`, 500-3000 ms in 100 ms steps, at most 8 per request) and inline pronunciation controls (`\{"word": "...", "pronounce": "<IPA>"\}`, Early Access). Pronunciation cannot be combined with pause or with a `speed` other than `1.0`, and `speed` is capped at `1.15` when a pause is present. See [Speed, Pause, Pronunciation](/docs/tts-voice-controls).

#### Responses

**200**: Returns the synthesized audio in the requested encoding as a binary stream. When a `callback` URL is supplied, the request is processed asynchronously and the response body is instead a JSON acknowledgement (Content-Type `application/json`) of the form {"request_id": "..."}, with the audio delivered to the callback URL. Because this endpoint is typed as a binary audio stream, SDK callers that set `callback` receive this JSON acknowledgement through the audio byte iterator as raw bytes and must join the chunks and parse `request_id` themselves.
**400**: Invalid Request. Inline control violations return a structured error whose `err_code` names the rule: `CONTROL_COMBINATION_INVALID` (pronunciation combined with speed or pause, or all three together), `PAUSE_SPEED_CAP_EXCEEDED` (a pause marker with `speed` above `1.15`), `BREAK_OUT_OF_RANGE` (a pause outside 500-3000 ms), `BREAK_INCREMENT_INVALID` (a pause off the 100 ms grid), `BREAKS_LIMIT_EXCEEDED` (more than 8 pause markers, or two pauses with no text between them), `BREAK_SYNTAX_INVALID` (a malformed pause marker, such as a simple marker without backslashes or an escaped structured marker), plus the existing pronunciation and speed codes. A `speed` of `1.0` does not count as a speed control for the combination rules. See [Speed, Pause, Pronunciation](/docs/tts-voice-controls).

## WebSocket API

### WebSocket `/v1/speak`
> Server: `wss://api.deepgram.com`

Convert text into natural-sounding speech using Deepgram's TTS WebSocket

#### Connection Parameters

- `encoding` `linear16` | `mulaw` | `alaw` (default: `linear16`) — Encoding allows you to specify the expected encoding of your audio output for streaming TTS. Only streaming-compatible encodings are supported.
- `mip_opt_out` boolean (default: `false`) — Opts out requests from the Deepgram Model Improvement Program. Refer to our Docs for pricing impacts before setting this to true. https://dpgr.am/deepgram-mip
- `model` `aura-angus-en` | `aura-arcas-en` | `aura-asteria-en` | `aura-athena-en` | `aura-helios-en` | `aura-hera-en` | `aura-luna-en` | `aura-orion-en` | `aura-orpheus-en` | `aura-perseus-en` | `aura-stella-en` | `aura-zeus-en` | `aura-2-amalthea-en` | `aura-2-andromeda-en` | `aura-2-apollo-en` | `aura-2-arcas-en` | `aura-2-aries-en` | `aura-2-asteria-en` | `aura-2-athena-en` | `aura-2-atlas-en` | `aura-2-aurora-en` | `aura-2-callista-en` | `aura-2-cora-en` | `aura-2-cordelia-en` | `aura-2-delia-en` | `aura-2-draco-en` | `aura-2-electra-en` | `aura-2-harmonia-en` | `aura-2-helena-en` | `aura-2-hera-en` | `aura-2-hermes-en` | `aura-2-hyperion-en` | `aura-2-iris-en` | `aura-2-janus-en` | `aura-2-juno-en` | `aura-2-jupiter-en` | `aura-2-luna-en` | `aura-2-mars-en` | `aura-2-minerva-en` | `aura-2-neptune-en` | `aura-2-odysseus-en` | `aura-2-ophelia-en` | `aura-2-orion-en` | `aura-2-orpheus-en` | `aura-2-pandora-en` | `aura-2-phoebe-en` | `aura-2-pluto-en` | `aura-2-saturn-en` | `aura-2-selene-en` | `aura-2-thalia-en` | `aura-2-theia-en` | `aura-2-vesta-en` | `aura-2-zeus-en` | `aura-2-agustina-es` | `aura-2-alvaro-es` | `aura-2-antonia-es` | `aura-2-aquila-es` | `aura-2-carina-es` | `aura-2-celeste-es` | `aura-2-diana-es` | `aura-2-estrella-es` | `aura-2-gloria-es` | `aura-2-javier-es` | `aura-2-luciano-es` | `aura-2-nestor-es` | `aura-2-olivia-es` | `aura-2-selena-es` | `aura-2-silvia-es` | `aura-2-sirio-es` | `aura-2-valerio-es` | `aura-2-aurelia-de` | `aura-2-elara-de` | `aura-2-fabian-de` | `aura-2-julius-de` | `aura-2-kara-de` | `aura-2-lara-de` | `aura-2-viktoria-de` | `aura-2-beatrix-nl` | `aura-2-cornelia-nl` | `aura-2-daphne-nl` | `aura-2-hestia-nl` | `aura-2-lars-nl` | `aura-2-leda-nl` | `aura-2-rhea-nl` | `aura-2-roman-nl` | `aura-2-sander-nl` | `aura-2-agathe-fr` | `aura-2-hector-fr` | `aura-2-cesare-it` | `aura-2-cinzia-it` | `aura-2-demetra-it` | `aura-2-dionisio-it` | `aura-2-elio-it` | `aura-2-flavio-it` | `aura-2-livia-it` | `aura-2-maia-it` | `aura-2-melia-it` | `aura-2-ama-ja` | `aura-2-ebisu-ja` | `aura-2-fujin-ja` | `aura-2-izanami-ja` | `aura-2-uzume-ja` (default: `aura-asteria-en`) — AI model used to process submitted text
- `sample_rate` `8000` | `16000` | `24000` | `32000` | `48000` (default: `24000`) — Sample Rate specifies the sample rate for the output audio. Based on encoding 8000 or 24000 are possible defaults. For some encodings sample rate is not configurable.
- `speed` number (default: `1`, range: `0.7` to `1.5`) — Speaking rate multiplier that adjusts the pace of generated speech while preserving natural prosody and voice quality. Not yet supported in all languages.

#### Client → Server Messages

**SpeakV1Text** — Request to convert text to speech

  - `type` `Speak` **(required)** — Message type identifier
  - `text` string **(required)** — The input text to be converted to speech

**SpeakV1Flush** — Control messages for managing the Text to Speech WebSocket connection

  - `type` `Flush` | `Clear` | `Close` **(required)** — Message type identifier

**SpeakV1Clear** — Control messages for managing the Text to Speech WebSocket connection

  - `type` `Flush` | `Clear` | `Close` **(required)** — Message type identifier

**SpeakV1Close** — Control messages for managing the Text to Speech WebSocket connection

  - `type` `Flush` | `Clear` | `Close` **(required)** — Message type identifier

#### Server → Client Messages

**SpeakV1Audio** — Audio data in the format specified by the request parameters

**SpeakV1Metadata** — Metadata sent after the WebSocket handshake

  - `type` `Metadata` **(required)** — Message type identifier
  - `request_id` string **(required)** — Unique identifier for the request
  - `model_name` string **(required)** — Name of the model being used
  - `model_version` string **(required)** — Version of the primary model being used
  - `model_uuid` string **(required)** — Unique identifier for the primary model used
  - `additional_model_uuids` string[] — List of unique identifiers for any additional models used to serve the request

**SpeakV1Flushed** — Receive metadata about the audio generation

  - `type` `Flushed` | `Cleared` **(required)** — Message type identifier
  - `sequence_id` integer **(required)** — The sequence ID of the response

**SpeakV1Cleared** — Receive metadata about the audio generation

  - `type` `Flushed` | `Cleared` **(required)** — Message type identifier
  - `sequence_id` integer **(required)** — The sequence ID of the response

**SpeakV1Warning** — Receive a warning about the audio generation

  - `type` `Warning` **(required)** — Message type identifier
  - `description` string **(required)** — A description of what went wrong
  - `code` string **(required)** — Error code identifying the type of error

### WebSocket `/v2/speak`
> Server: `wss://api.deepgram.com`

Streaming, turn-based text-to-speech (Flux TTS) built for voice-agent
pipelines. Stream LLM tokens in, speak them to the user, and report
per-turn billing and timing.


#### Connection Parameters

- `model` string — The Flux TTS model used to synthesize speech. Required on every connection. Model strings follow the format `flux-{voice}-{language}` (e.g. `flux-alexis-en`). An Aura model string is rejected on `/v2/speak`; use `/v1/speak` for Aura voices.
- `encoding` `linear16` | `mulaw` | `alaw` (default: `linear16`) — Encoding of the raw output audio. The streaming WebSocket emits raw (non-containerized) audio, so only streaming-compatible encodings are supported. Compressed and containerized encodings (`mp3`, `opus`, `flac`, `aac`) are available on the batch REST transport only.
- `sample_rate` `8000` | `16000` | `24000` | `32000` | `44100` | `48000` — Output sample rate in Hz. With `linear16`, valid values are `8000`, `16000`, `24000`, `32000`, `44100`, and `48000`. With `mulaw` or `alaw`, valid values are `8000` and `16000`. Defaults to the model's native sample rate.
- `speed` number (default: `1`) — Speech-rate multiplier. `1.0` is the model's nominal rate; lower is slower. Accepted values run `0.5` to `1.5` in `0.05` increments. A value outside that range is rejected with `SPEED_OUT_OF_RANGE`; a value inside it but off the `0.05` increment with `SPEED_INCREMENT_INVALID`. Models and languages without runtime speed control reject any value with `SPEED_NOT_SUPPORTED`. A speed other than `1.0` cannot be combined with inline pronunciation controls; see [Speed, Pause, Pronunciation](/docs/tts-voice-controls).
- `expressivity` `-2` | `-1` | `0` | `1` | `2` (default: `0`) — Expressive range of the generated speech, on a calm-to-animated axis. Accepted values: `-2`, `-1`, `0`, `1`, `2`. `0` (the default) is the voice's tuned delivery and the production-validated setting, with `-2` the calm end of the range and `2` the animated end. Supported on all Flux voices. Fixed for the connection — not settable via `Configure`. Beta: behavior may change in future model versions, and non-default values increase the risk of hallucinations and pronunciation errors; audition before shipping. An invalid value fails the connection with a `400` — `EXPRESSIVITY_OUT_OF_RANGE` for a value outside the range, `EXPRESSIVITY_INCREMENT_INVALID` for a fractional value. See [Expressivity](/docs/tts-expressivity).
- `normalize_volume` `true` | `false` (default: `true`) — Normalizes the loudness of the generated speech to a consistent level across voices and turns. On by default; set to `false` to opt out. Peak  limiting is applied either way.
- `mip_opt_out` boolean (default: `false`) — Opts out requests from the Deepgram Model Improvement Program. Refer to our Docs for pricing impacts before setting this to true. https://dpgr.am/deepgram-mip
- `tag` string | string[] — Label your requests for the purpose of identification during usage reporting

#### Client → Server Messages

**SpeakV2Speak** — Send text to be synthesized into the active turn. For English, German, Dutch, French, Hindi, Italian, Japanese, Portuguese, Russian and Spanish, the server applies text normalization (numbers, dates, abbreviations) before synthesis; the other languages are in Early Access without it, so write numbers and dates out in words. It tracks the active turn internally and assigns a `speech_id`; clients do not specify one.

  - `type` `Speak` **(required)** — Message type identifier
  - `text` string **(required)** — The input text to synthesize. May contain inline pronunciation controls (`\{"word": "...", "pronounce": "<IPA>"\}`), which are in Early Access. Inline pause controls are supported on the batch (REST) transport only; a pause marker sent over the WebSocket fails the connection with `DATA-0002`. Pronunciation cannot be combined with a `speed` other than `1.0`: text carrying a pronunciation control on a session opened with `speed`, or after a `Configure` that set it, also fails the connection with `DATA-0002`. See [Speed, Pause, Pronunciation](/docs/tts-voice-controls).

**SpeakV2Flush** — End the active turn. The server drains the buffer, generates the remaining audio, and reports the turn with a `SpeechMetadata` event.

  - `type` `Flush` **(required)** — Message type identifier

**SpeakV2Interrupt** — Report that the user barged in. The server stops active audio generation, discards any buffered text pending generation, and replies with `SpeechInterrupted` once the model confirms the cancelled turn has drained.

  - `type` `Interrupt` **(required)** — Message type identifier
  - `playback_offset` { type: `time_ms`, value: integer } — How much audio the client had played when the user barged in. Optional: without it the server cannot split the turn's text, so `SpeechInterrupted` omits `text_spoken` and `text_remaining`.

    The offset is cumulative from the start of the *session*, not from the start of the current turn. Each `Interrupt` must advance past the position the previous one established.

**SpeakV2Configure** — Update synthesis configuration mid-session without reconnecting. Omitted fields keep their current value, and a `Configure` naming no field at all is accepted as a no-op. An accepted change takes effect at the next segment boundary, not mid-segment, so audio already generated is unaffected. Answered by exactly one of `ConfigureSuccess` or `ConfigureFailure`. A rejected `Configure` leaves the previous configuration in force.

  - `type` `Configure` **(required)** — Message type identifier
  - `speed` number (default: `1`) — Speech-rate multiplier. `1.0` is the model's nominal rate; lower is slower. Accepted values run `0.5` to `1.5` in `0.05` increments. A value outside that range is rejected with `SPEED_OUT_OF_RANGE`; a value inside it but off the `0.05` increment with `SPEED_INCREMENT_INVALID`. Models and languages without runtime speed control reject any value with `SPEED_NOT_SUPPORTED`. A speed other than `1.0` cannot be combined with inline pronunciation controls; see [Speed, Pause, Pronunciation](/docs/tts-voice-controls).

**SpeakV2Close** — Gracefully close the connection. The server drains all remaining audio (the active turn plus any turns still queued behind it), emits a final `SessionMetadata`, then closes the socket.

  - `type` `Close` **(required)** — Message type identifier

#### Server → Client Messages

**SpeakV2Audio** — Audio data in the format specified by the connection parameters

**SpeakV2Connected** — Sent immediately on a successful connection. Successor to the `/v1/speak` `Metadata` message.

  - `type` `Connected` **(required)** — Message type identifier
  - `request_id` string **(required)** — The unique identifier of the `/v2/speak` request
  - `model_name` string **(required)** — Resolved model name
  - `model_version` string **(required)** — Resolved model version
  - `model_uuids` string[] **(required)** — Resolved model UUIDs. A list, because a resolved model may be backed by more than one underlying model.

**SpeakV2SpeechStarted** — Emitted at the start of each new turn, before audio streaming begins. Carries the server-assigned `speech_id` that identifies the turn. Fires once per turn, not on internal auto-flush boundaries.

  - `type` `SpeechStarted` **(required)** — Message type identifier
  - `speech_id` string **(required)** — Server-minted identifier for this turn, of the form `dg_sp_<12 hex digits>`. Informational.

**SpeakV2SpeechMetadata** — Emitted at turn boundaries (manual `Flush`), after all audio for the turn has been sent. Reports billing and timing for the completed turn.

  - `type` `SpeechMetadata` **(required)** — Message type identifier
  - `speech_id` string **(required)** — Server-assigned turn identifier
  - `audio_duration_ms` integer **(required)** — Total audio duration produced for this turn, in milliseconds
  - `input_character_count` integer **(required)** — Raw input character count for this turn, before text normalization
  - `billable_character_count` integer **(required)** — Billable character count for this turn — the input character count with stripped control characters removed. Always less than or equal to `input_character_count`.
  - `controls_applied` { pronunciations_applied: integer, breaks_applied: integer, pronunciation_warnings: integer } **(required)** — Counts of the inline controls the server acted on during the turn. A pronunciation override that triggers an IPA warning is still applied best-effort and counted in `pronunciations_applied`; the warning is reported separately through a `Warning` and `pronunciation_warnings`.

**SpeakV2SpeechInterrupted** — Sent in reply to an `Interrupt`, once synthesis has concluded and audio generation has stopped. Reports what the user heard, what they did not, and the billing and timing of the turn the interrupt landed in.

  - `type` `SpeechInterrupted` **(required)** — Message type identifier
  - `audio_played_ms` integer **(required)** — How much audio the client had played when the interrupt landed, in milliseconds from the start of the session. Echoes the `Interrupt`'s `playback_offset` when one was supplied. Otherwise it is the server's own total, representing the audio that has been generated so far. A client that sends its first `Interrupt` without an offset can use this value as the baseline the next one must advance past.
  - `text_spoken` string — The portion of the turn's text the user heard. Omitted when the `Interrupt` carried no `playback_offset`.
  - `text_remaining` string — The portion of the turn's text the user did not hear. Omitted when the `Interrupt` carried no `playback_offset`.
  - `metadata` { speech_id: string, audio_duration_ms: integer, input_character_count: integer, billable_character_count: integer, controls_applied: { pronunciations_applied: integer, breaks_applied: integer, pronunciation_warnings: integer } } **(required)** — Billing and timing for a single turn.

**SpeakV2Flushed** — Immediate echo on receipt of a manual `Flush`, confirming the server received it before synthesis completes. Not emitted for internal auto-flush boundaries.

  - `type` `Flushed` **(required)** — Message type identifier
  - `speech_id` string **(required)** — Server-assigned turn identifier

**SpeakV2SessionMetadata** — Final server message before the WebSocket closes. Reports cumulative session totals across all turns.

  - `type` `SessionMetadata` **(required)** — Message type identifier
  - `total_audio_duration_ms` integer **(required)** — Cumulative audio duration produced across the session, in milliseconds. An `Interrupt` rebases this onto the audio the client actually played.
  - `total_input_character_count` integer **(required)** — Cumulative raw input character count across the session
  - `total_billable_character_count` integer **(required)** — Cumulative billable character count across the session

**SpeakV2ConfigureSuccess** — Sent when a `Configure` was accepted and applied. Echoes the configuration now in effect. A `Configure` that named no field is answered with an empty `applied` object.

  - `type` `ConfigureSuccess` **(required)** — Message type identifier
  - `applied` { speed: number } **(required)** — Synthesis configuration. A field is present only when it has been set on this session.

**SpeakV2ConfigureFailure** — Sent when a `Configure` was rejected. The stream is unaffected and the previous configuration stays in force. When the failure is tied to a specific field, `field` names it and `value` echoes the value that was rejected.

  - `type` `ConfigureFailure` **(required)** — Message type identifier
  - `code` `SPEED_OUT_OF_RANGE` | `SPEED_INCREMENT_INVALID` | `SPEED_NOT_SUPPORTED` | `CONTROL_COMBINATION_INVALID` | `INTERNAL_ERROR` **(required)** — Failure code, in `SCREAMING_SNAKE_CASE`. `SPEED_OUT_OF_RANGE`: outside the range the model publishes. `SPEED_INCREMENT_INVALID`: inside the published range but off the `0.05` increment. `SPEED_NOT_SUPPORTED`: this model or language has no runtime speed control at all. `CONTROL_COMBINATION_INVALID`: `speed` was set while a turn buffered behind the active one still carries a pronunciation control; pronunciation and speed cannot be combined, so flush that turn before setting speed (pronunciations in the active turn do not block the change). `INTERNAL_ERROR`: the configuration was acceptable but the server could not apply it — unlike the others, a server-side failure rather than a statement about the request.
  - `field` `speed` — The configuration field the failure is about. Absent when the failure is not tied to one field.
  - `value` number — The rejected value for `field`. Absent when there is no offending value to echo — `SPEED_NOT_SUPPORTED` names the field but carries no value, because the rejection is a property of the model.
  - `description` string **(required)** — A human-readable description of the failure

**SpeakV2Warning** — Informational message; synthesis continues and the connection is unaffected. Every warning carries a `code` and a human-readable `description`.

  - `type` `Warning` **(required)** — Message type identifier
  - `code` string **(required)** — Warning code identifying the condition, in `SCREAMING_SNAKE_CASE`.

    Turn-scoped codes: `NO_ACTIVE_SPEECH` (a speech-scoped message arrived with no active turn), `NO_SYNTHESIZABLE_TEXT` (the turn's text was entirely whitespace or punctuation, so it produced no audio and is completed with a zero-duration `SpeechMetadata`), and `SYNTHESIS_RETRYING` (a synthesis request failed and is being retried).

    Pronunciation codes: `PRONUNCIATION_WARNINGS` (a pronunciation override contained invalid IPA; it is still applied best-effort and counted in `pronunciations_applied`), `PRONUNCIATION_TOO_LONG` (an IPA string exceeded the length limit), `PRONUNCIATIONS_LIMIT_EXCEEDED` (too many pronunciation controls in one turn).

    Pause codes (`BREAKS_LIMIT_EXCEEDED`, `BREAK_TOKENS_OUT_OF_RANGE`, `BREAK_TOKENS_WITH_INVALID_INCREMENTS`) are reserved and not emitted: inline pause controls are batch-only, and a pause marker on the WebSocket fails the connection instead.

    Interrupt-scoped codes, each meaning the `Interrupt` was ignored: `NO_AUDIO_GENERATED` (the session has produced no audio yet, so there is nothing to interrupt), `INTERRUPT_IN_PROGRESS` (an earlier `Interrupt` is still being processed — at most one is handled at a time), `INVALID_INTERRUPT_OFFSET` (the `playback_offset` did not advance past the position a prior interrupt established).
  - `description` string **(required)** — A human-readable description of the warning

**SpeakV2Error** — A fatal, server-originated error. Always followed by a WebSocket close. Codes use Deepgram's `DOMAIN-NNNN` convention.

  - `type` `Error` **(required)** — Message type identifier
  - `code` `MESSAGE-0000` | `DATA-0000` | `DATA-0002` | `BIG-0000` | `NET-0000` | `NET-0001` | `NET-0002` | `NET-0003` | `NET-0004` **(required)** — A code identifying the error, e.g. `MESSAGE-0000` or `NET-0000`. `DATA-0002` covers invalid inline controls and speed, including an inline pause marker (pause is batch-only) and a pronunciation control combined with a `speed` other than `1.0`; `description` names the specific rule.
  - `description` string **(required)** — Prose description of the error
