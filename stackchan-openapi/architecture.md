---
type: Architecture
title: "Architecture"
description: "The firmware, host tools and MCP server, the channels between them, and where each kind of data lives."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [firmware, host, http-api, data-model]
sources:
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: config-example
    title: "firmware/config.h.example"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/config.h.example"
  - id: find-face
    title: "host/find_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/find_face.py"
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

# Two tiers

The system is split into a device tier and a host tier. The device runs one Arduino sketch that owns the hardware and answers HTTP requests; the host runs independent Python commands that turn camera frames into servo commands, text into audio, or audio into text.[^readme-en] The optional MCP server is a third, host-side adapter: it does not talk to the device directly except through the same HTTP API and the same host scripts.[^mcp-server]

# Components

| Component | Where | Job | Entry point |
|---|---|---|---|
| Device firmware | ESP32-S3 | Serve the HTTP API, drive camera/servos/audio/avatar, detect touch and shake and notify the host | `firmware/firmware.ino`[^firmware] |
| Face finder | Host | One-shot scan, optional identity check, center a face | `host/find_face.py`[^find-face] |
| Face tracker | Host | Continuous follow with lazy or active pacing | `host/face_tracker.py`[^face-tracker] |
| Speech output | Host | TTS, WAV conversion, local file server, device playback | `host/speak.py`[^speak] |
| Speech input | Host | PCM stream receiver, VAD, Whisper transcription | `host/listen.py`[^listen] |
| Touch listener | Host | Receive the firmware's touch/shake POSTs | `host/touch_listener.py`[^touch-listener] |
| MCP server | Host | Stdio JSON-RPC tools wrapping the API and host scripts | `mcp/stackchan_server.py`[^mcp-server] |

`host/register_face.py` is a preparation step rather than a runtime service: it turns photos into the embedding file that `find_face.py` consumes.[^find-face]

# How they talk

- **Host → device: HTTP on port 80.** The firmware registers one `WebServer` on port 80 and routes every endpoint without a method restriction; the README documents them as `GET`. There is no authentication or TLS.[^firmware]
- **Device → host: TCP callbacks on fixed ports.** Touch, pet and shake events are POSTed to `CALLBACK_HOST:7070`; screen taps go to `CALLBACK_HOST:7072`. The callback host comes from `config.h`.[^firmware][^config-example]
- **Device → host: raw PCM stream.** `/stream?port=N` makes the device open a TCP connection to the host and write 16 kHz mono int16 chunks until the host disconnects or two minutes pass.[^firmware][^listen]
- **Host → device: audio fetch.** `speak.py` starts a local `http.server` on port 7071 bound to the host's LAN IP and passes `http://<host-ip>:7071/speak.wav` to the device's `/play`, which downloads and plays it.[^speak]
- **Host → host: subprocesses.** The MCP server launches `host/face_tracker.py` for tracking and `host/speak.py` for speech, and reads their logs or exit codes.[^mcp-server]

Ports 7070 and 7072 are hard-coded in the firmware, port 7071 is hard-coded in `speak.py`, and only the stream port is a request parameter, defaulting to 7073.[^firmware][^speak]

# Where data lives

**On the device** there is no database or filesystem use in the sketch: expression state, camera readiness, microphone/speaker ownership, lip-sync pointers and shake counters are globals in RAM, and all are lost on reboot.[^firmware] Audio buffers are allocated in PSRAM at startup, sized for 15 seconds of 16 kHz mono audio plus a WAV header.[^firmware]

**On the host** the durable artifacts are small and mostly user-managed:

| Artifact | Produced by | Used by |
|---|---|---|
| Face embedding `.pkl` (normalized average vector) | `host/register_face.py` | `host/find_face.py` via `--face-db`[^find-face] |
| `host/audio/speak.mp3`, `host/audio/speak.wav` | `host/speak.py` | Served to the device's `/play`[^speak] |
| `host/audio/listen_last.wav` | `host/listen.py` | Whisper transcription[^listen] |
| MediaPipe detector model in `/tmp/blaze_face_short_range.tflite` | Downloaded on first use by face tools | Detection[^find-face][^face-tracker] |
| MCP temp files and tracker PID/logs under `C:\tmp` by default | `mcp/stackchan_server.py` | Tracking control and debugging[^mcp-server] |

The trackers keep no state between runs: each loop reads the current servo angles from `/status` and writes new ones through `/servo`.[^face-tracker]

# Runtime lifecycle

At boot the sketch starts serial and the `M5StackChan` board, configures a static IP and connects to WiFi with sleep disabled, starts mDNS, allocates audio buffers, initializes the camera, checks the IMU, registers the HTTP routes, installs a custom avatar face, and sends the servos home.[^firmware] The main loop calls `M5StackChan.update()` and `server.handleClient()`, reconnects WiFi every 30 seconds if needed, and otherwise handles shake, touch, screen-touch, lip-sync and expression timeouts.[^firmware]

Because the web server is handled synchronously in that loop, a handler that records, streams or plays audio can hold the loop for its whole duration; the sketch is not a real-time system and the HTTP API serializes requests.[^firmware]

# See also

The [HTTP API](http-api.md) page is the endpoint-level contract; [firmware](firmware.md) covers the device internals, and the [data model](data-model.md) page lists the entities and formats in one place.

[^readme-en]: README_EN.md at 5a19488
[^firmware]: firmware/firmware.ino at 5a19488
[^config-example]: firmware/config.h.example at 5a19488
[^find-face]: host/find_face.py at 5a19488
[^face-tracker]: host/face_tracker.py at 5a19488
[^speak]: host/speak.py at 5a19488
[^listen]: host/listen.py at 5a19488
[^touch-listener]: host/touch_listener.py at 5a19488
[^mcp-server]: mcp/stackchan_server.py at 5a19488
