---
type: API
title: "HTTP API"
description: "The device endpoints exposed by the firmware: parameters, ranges, response bodies and failure codes."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [http-api, firmware]
sources:
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
---

# Shape of the API

Every endpoint is registered on the device's `WebServer` at port 80 and is documented as `GET`; parameters are query-string arguments and most responses are JSON, with `/camera` returning JPEG and `/record` returning WAV.[^firmware][^readme-en] There is no authentication, no versioning and no CORS handling; the same endpoints are used by the host scripts and by the MCP server.[^firmware]

The table summarizes the contract; the rest of the page records the limits and failure behavior the handlers actually implement.[^firmware]

| Endpoint | Arguments | Response | Notes |
|---|---|---|---|
| `/` | — | HTML control panel | Links to the main GET endpoints[^firmware] |
| `/face` | `expr` | `{"ok":true,"expr":"…"}` | One of `neutral`, `happy`, `sad`, `angry`, `sleepy`, `doubt`, `love`, `eyeroll`; anything else is 400[^firmware] |
| `/servo` | `yaw`, `pitch`, `speed` | `{"ok":true,"yaw":…,"pitch":…,"speed":…}` | Defaults 0 / 450 / 500; clamped to yaw −1280…1280, pitch 0…900, speed 0…1000[^firmware] |
| `/camera` | — | JPEG 320×240 | 503 when the camera did not initialize; 500 on capture or JPEG-conversion failure[^firmware] |
| `/status` | — | Device JSON | Battery voltage/current, servo angles, camera readiness and error, current expression, uptime, IP, RSSI[^firmware] |
| `/home` | — | `{"ok":true}` | Moves both servos to the home position[^firmware] |
| `/touch` | — | `{"front":…,"middle":…,"back":…,"pressed":…}` | Raw intensities from the three capacitive zones plus the pressed flag[^firmware] |
| `/record` | `seconds`, `vad`, `led` | WAV (`audio/wav`) | `seconds` defaults 3 and is clamped to 1…15; `vad=1` enables early stop; `led=0` hides the RGB status[^firmware] |
| `/stream` | `port`, `led` | `{"ok":true,"bytes":…,"secs":…}` | Opens a TCP connection to `CALLBACK_HOST:port` (default 7073) and pushes raw PCM for at most 120 s[^firmware] |
| `/play` | `url` | `{"ok":true,"buffered":true,"bytes":…,"rate":…}` | Fetches a WAV of 44…2,000,000 bytes, then plays it and lip-syncs[^firmware] |
| `/speech` | `text`, `dur` | `{"ok":true,"text":"…"}` | Draws subtitle text; `dur` is the expected speech duration in ms for paging[^firmware] |
| `/volume` | — | `{"rms":…,"peak":…,"threshold_suggestion":…}` | Records 1600 samples and reports level[^firmware] |

# Parameters in detail

**Expressions.** `love` and `eyeroll` are not native avatar expressions: the handler sets the avatar to `Neutral` and stores the name so the custom eyes render it.[^firmware] Any expression other than `neutral` starts a 30-second HTTP-expression timer; `neutral` clears it.[^firmware]

**Servo coordinates.** Yaw and pitch are integer servo units, not degrees; the README describes the mechanical range as ±128° horizontal and 0–90° vertical, while the API range is −1280…1280 and 0…900.[^readme-en][^firmware] Out-of-range values are silently clamped before the move and the clamped values are echoed back.[^firmware]

**Recording.** `/record` returns 429 while a 500 ms cooldown since the previous recording is still active, and 500 if the PSRAM buffers were not allocated.[^firmware] With `vad=1`, recording stops after 30 consecutive 1600-sample chunks below RMS 150, but only after speech has first exceeded RMS 200; otherwise it records the requested duration.[^firmware] The response is a complete RIFF/WAVE file built in PSRAM, 16 kHz mono 16-bit.[^firmware]

**Streaming.** `/stream` connects to the callback host, disables Nagle, records 1600-sample chunks and writes them without any header, so the receiver must know the format (16 kHz mono int16).[^firmware] The loop ends when the client disconnects, when a write returns zero, or after 120 seconds.[^firmware]

**Playback.** `/play` rejects a missing `url` with 400, a non-200 fetch with 502, a size below 44 bytes or above 2 MB with 400, a failed download or missing `RIFF` magic with 400, and a WAV without a `data` chunk with 400.[^firmware] The playback sample rate is read from offset 24 of the WAV header rather than assumed to be 16 kHz.[^firmware] Audio duration is therefore bounded by the 2 MB limit, which the README estimates at about 62 seconds at the expected format.[^readme-en]

**Subtitles.** `/speech` does not validate `text`; it lays the string out into the fixed subtitle buffer and responds with the same string. Paging duration comes from `dur` or falls back to 250 ms per character.[^firmware]

# Failure codes

| Code | When |
|---|---|
| 400 | Unknown expression; missing `url`; bad WAV size or format; no `data` chunk[^firmware] |
| 429 | `/record` called within 500 ms of the previous recording[^firmware] |
| 500 | Camera capture or JPEG conversion failed; audio buffers missing; playback buffer allocation failed; volume buffer allocation failed[^firmware] |
| 502 | `/play` could not fetch the URL, or `/stream` could not connect to the host[^firmware] |
| 503 | `/camera` while the camera is not ready[^firmware] |

# Operational notes

The handlers run on the same loop as the avatar and touch processing, so a long `/record`, `/stream` or `/play` request blocks other requests and animations until it returns.[^firmware] The API keeps only in-memory device state (servo position, expression, camera readiness, audio ownership), so a reboot loses the current expression and any pending subtitle.[^firmware]

The [firmware](firmware.md) page describes the implementation behind these handlers, and [architecture](architecture.md) shows how the host tools use them.

[^firmware]: firmware/firmware.ino at 5a19488
[^readme-en]: README_EN.md at 5a19488
