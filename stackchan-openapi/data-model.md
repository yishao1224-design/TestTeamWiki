---
type: Data Model
title: "Data model"
description: "The device state, media formats, face embedding, callback event and configuration entities the project passes around."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [data-model, firmware, host]
sources:
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: config-example
    title: "firmware/config.h.example"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/config.h.example"
  - id: find-face
    title: "host/find_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/find_face.py"
  - id: register-face
    title: "host/register_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/register_face.py"
  - id: face-tracker
    title: "host/face_tracker.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/face_tracker.py"
  - id: speak
    title: "host/speak.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/speak.py"
  - id: listen
    title: "host/listen.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/listen.py"
  - id: touch-listener
    title: "host/touch_listener.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/touch_listener.py"
  - id: mcp-server
    title: "mcp/stackchan_server.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/stackchan_server.py"
---

# There is no database

The project has no persistent store on the device and no shared schema between processes. State is either a C++ global in the sketch, a small file on the host, or a JSON/HTTP payload between them. The important entities below are the ones that cross a process or survive a reboot.[^firmware][^find-face]

# Device state

The sketch keeps these globals in RAM; all reset on reboot:[^firmware]

| Entity | Fields | Notes |
|---|---|---|
| Expression state | `currentExprName`, `baseExpr`, `g_customExpr`, `httpExprActive`/`httpExprTime`, `touchExprActive`/`touchExprTime` | HTTP expressions reset after 30 s, touch expressions after 3 s[^firmware] |
| Servo position | Integer `yaw` (−1280…1280) and `pitch` (0…900), plus speed (0…1000) per move | Read back through `/status`; home is a firmware-defined position[^firmware] |
| Camera state | `cameraReady`, `cameraError` | Camera is initialized once at boot; errors are reported in `/status`[^firmware] |
| Audio ownership | `micActive`, `speakerActive` | Mutually exclusive because the I2S bus is half-duplex[^firmware] |
| Lip-sync state | Active flag, pointer into the WAV data, sample count, sample rate, start time, last update | Consumed to set the avatar mouth ratio every 40 ms[^firmware] |
| Shake detection | Previous acceleration magnitude, counter, last check, last reaction | Cooldown 5 s, threshold 0.8, three increments to fire[^firmware] |

# Expressions

The eight expression names are `neutral`, `happy`, `sad`, `angry`, `sleepy`, `doubt`, `love` and `eyeroll`.[^firmware] Six map to the avatar library's native `Expression` values; `love` and `eyeroll` are rendered by the custom eye drawable and only while the avatar is `Neutral`, which is why the handler stores them separately in `g_customExpr`.[^firmware][^touch-listener]

# Camera frame

`/camera` returns a JPEG encoded from a 320×240 RGB565 frame at quality 80. The frame is captured as QVGA from the GC0308 and converted in software, so the wire format is a normal JPEG but the effective resolution is 0.3 MP.[^firmware] Consumers decode it with OpenCV and treat the frame center as the target point for centering and tracking.[^find-face][^face-tracker]

# Audio formats

| Format | Where | Parameters |
|---|---|---|
| Recorded WAV | `/record` response | 16 kHz, mono, 16-bit; at most 15 s; RIFF header written by the sketch[^firmware] |
| Streamed PCM | `/stream` payload | 16 kHz, mono, 16-bit little-endian, no header; 1600-sample chunks; up to 120 s[^firmware] |
| Playback WAV | `/play` input | Any WAV with a `data` chunk and 44…2,000,000 bytes; sample rate read from the header[^firmware] |
| TTS WAV | `host/audio/speak.wav` | Converted to 16 kHz mono 16-bit, scaled to 0.3 volume[^speak] |
| STT WAV | `host/audio/listen_last.wav` | 16 kHz mono 16-bit, gain 15 already applied[^listen] |

The player computes lip sync from the same 16-bit samples it plays: a window of `sampleRate / 50` samples around the elapsed position, RMS divided by 1800 and capped at 1.0.[^firmware]

# Subtitle buffer

Subtitles are not a list of strings sent over the wire; `/speech?text=…` is laid out on the device into a fixed buffer of 16 lines, 64 bytes per line, with a limit of 60 bytes and 292 pixels per line (8 px per ASCII byte, 16 px per multi-byte character). Longer text is truncated. Pages of two lines are shown, with paging timed by `dur` or by 250 ms per character.[^firmware]

# Face embedding

`host/register_face.py` pickles a single key, `embedding`, holding the re-normalized mean of the per-photo normalized InsightFace embeddings. `host/find_face.py` loads it, computes the dot product against the largest detected face's normalized embedding, and accepts a match at 0.5 or above.[^register-face][^find-face] The database is a local file whose path is passed with `--face-db`; there is no schema version, no identity name and no multiple-person structure.[^find-face]

# Callback event

The firmware's host notification is a single JSON object:[^firmware]

```json
{"event": "touch", "type": "tap"}
```

`type` is one of `tap`, `pet`, `pet_reverse`, `shake` or `screen_tap`.[^firmware][^touch-listener] The receiver treats `event` as informational and dispatches on `type`; unknown types are printed as `unknown touch: <type>`.[^touch-listener]

# Configuration

`firmware/config.h` supplies compile-time values: `WIFI_SSID`, `WIFI_PASSWORD`, `STATIC_IP`, `GATEWAY_IP`, `SUBNET_MASK`, `DNS_IP`, `CALLBACK_HOST` and `MDNS_NAME`.[^config-example] Host-side settings are environment variables instead: `STACKCHAN_HOST` for all CLIs, `HOST_IP` for the speech server address, `WHISPER_MODEL` and `EDGE_TTS_*` for the voice tools, and the MCP server's `STACKCHAN_PYTHON`, `STACKCHAN_FLIP_YAW`, `STACKCHAN_FLIP_PITCH` and `STACKCHAN_TMP`.[^speak][^listen][^mcp-server]

# MCP payloads

Tool results are MCP content arrays. Text tools return one `text` item with either a string or pretty-printed JSON; `stackchan_take_photo` returns a `text` item with the saved path, byte count and MIME type plus an `image` item containing base64 JPEG data. Errors set `isError: true` and a text message.[^mcp-server]

# Lifetimes

| Data | Lifetime |
|---|---|
| Device globals | Until reboot[^firmware] |
| Servo position | Physical until moved; read via `/status`[^firmware] |
| `host/audio/speak.*`, `listen_last.wav` | Until the next run overwrites them[^speak][^listen] |
| Face embedding `.pkl` | Until deleted or replaced by `register_face.py`[^register-face] |
| Detector model in `/tmp` | Until the OS clears `/tmp`[^find-face][^face-tracker] |
| MCP PID and log files under `STACKCHAN_TMP` | Until the tracker stops or temp is cleared[^mcp-server] |

The components that exchange these entities are described in [architecture](architecture.md); the endpoint contract is on the [HTTP API](http-api.md) page.

[^firmware]: firmware/firmware.ino at 5a19488
[^config-example]: firmware/config.h.example at 5a19488
[^find-face]: host/find_face.py at 5a19488
[^register-face]: host/register_face.py at 5a19488
[^face-tracker]: host/face_tracker.py at 5a19488
[^speak]: host/speak.py at 5a19488
[^listen]: host/listen.py at 5a19488
[^touch-listener]: host/touch_listener.py at 5a19488
[^mcp-server]: mcp/stackchan_server.py at 5a19488
