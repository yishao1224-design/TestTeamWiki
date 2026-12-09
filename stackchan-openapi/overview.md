---
type: Overview
title: "Project overview"
description: "What stackchan-openapi is for, who uses it, and the main flows across firmware and host tools."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [firmware, host, http-api]
sources:
  - id: readme-zh
    title: "README.md (Chinese)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README.md"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
  - id: repo-agents
    title: "AGENTS.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/AGENTS.md"
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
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

# What it is

stackchan-openapi turns a [StackChan](https://github.com/stack-chan/stack-chan) — an M5Stack CoreS3 robot built on an ESP32-S3 — into a WiFi-controlled device. A firmware sketch exposes the robot's camera, servos, display, speaker, microphone and touch sensors through a small HTTP API, while all AI/ML processing runs on a host computer.[^readme-zh][^readme-en] The repository therefore has two halves: `firmware/firmware.ino` for the device and standalone Python commands under `host/`, with an optional `mcp/` server that wraps both for an agent.[^repo-agents]

The design trade-off is deliberate: the ESP32 cannot run ML models, but it owns the hardware, so the firmware is a "dumb terminal" and the host can drive it from any language or framework that can send HTTP requests.[^readme-en]

# Who uses it

The repository's guidelines are written for team members who flash firmware and run host tools from a development machine; the README's flashing and audio-conversion examples are macOS-first, and the MCP documentation uses Windows paths. A user needs the M5Stack StackChan kit, a USB connection to flash it, and Python on the host for the AI-side commands.[^readme-en][^repo-agents]

# Main flows

1. **Flash and verify** — copy `firmware/config.h.example` to `firmware/config.h`, fill in WiFi, static IP and callback host, then compile and upload with `arduino-cli` for the `m5stack:esp32:m5stack_cores3` board; browse to the device's IP to see the control panel.[^readme-zh][^repo-agents]
2. **One-shot face finding** — `host/find_face.py` scans a list of preset servo positions, captures JPEG frames from `/camera`, detects a face with MediaPipe, optionally verifies identity against a stored embedding, then uses `/servo` and `/status` to center the face in frame.[^find-face]
3. **Continuous face tracking** — `host/face_tracker.py` runs the same detect-and-move loop indefinitely, with a quiet "lazy" mode and a tight "active" mode, and falls back to a scan after repeated misses.[^face-tracker]
4. **Speaking** — `host/speak.py` turns text into an MP3 with ElevenLabs or edge-tts, converts it to 16 kHz mono WAV, serves it from the host over a local HTTP server, then asks the device to fetch and play it with `/play`; subtitles are sent with `/speech`.[^speak]
5. **Listening** — `host/listen.py` opens a TCP port, calls the firmware's `/stream` endpoint to make the device push raw PCM to it, applies WebRTC VAD plus an RMS gate to find the end of an utterance, and transcribes the WAV with `whisper-cli`.[^listen]
6. **Touch and shake reactions** — the firmware reacts locally to taps, pets, screen touches and shakes, and POSTs a small JSON event to a host listener on the configured callback IP.[^firmware][^touch-listener]
7. **Agent control** — `mcp/stackchan_server.py` is a local stdio MCP server whose tools read status, set expressions, move servos, take photos, show subtitles, speak, and start or stop face tracking.[^mcp-server]

The [architecture](architecture.md) page maps these flows onto components and channels; [firmware](firmware.md) and the host-tool pages describe each participant, and [build-run-test](build-run-test.md) lists the exact commands.

# Scope of this wiki

The bundle documents the project at commit `5a194883b318895b3f62769de1a312598a709cdf`. It does not document the upstream StackChan hardware or the `M5StackChan` Arduino library beyond how this repository uses them.[^firmware]

[^readme-zh]: README.md at 5a19488
[^readme-en]: README_EN.md at 5a19488
[^repo-agents]: AGENTS.md at 5a19488
[^firmware]: firmware/firmware.ino at 5a19488
[^find-face]: host/find_face.py at 5a19488
[^face-tracker]: host/face_tracker.py at 5a19488
[^speak]: host/speak.py at 5a19488
[^listen]: host/listen.py at 5a19488
[^touch-listener]: host/touch_listener.py at 5a19488
[^mcp-server]: mcp/stackchan_server.py at 5a19488
