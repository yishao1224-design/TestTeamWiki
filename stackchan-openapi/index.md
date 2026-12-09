---
okf_version: "0.3"
title: "stackchan-openapi"
description: "The stackchan-openapi project wiki: what the project is, how it works, and how the team works on it."
license: "MIT"
---

# Bundle Index

* [Architecture](architecture.md) - The firmware, host tools and MCP server, the channels between them, and where each kind of data lives. *(draft)*
* [Build, run, test and deploy](build-run-test.md) - The exact commands to compile and flash the firmware, install host dependencies, run each tool, test it, and operate the robot. *(draft)*
* [Conventions, pitfalls and open questions](conventions-pitfalls.md) - The repository's coding and review conventions, the traps found while reading the code, and questions a person should settle. *(draft)*
* [Data model](data-model.md) - The device state, media formats, face embedding, callback event and configuration entities the project passes around. *(draft)*
* [Face detection and registration](face-detection.md) - host/find_face.py scans for a face, optionally verifies identity, and centers it; host/register_face.py builds the embedding file. *(draft)*
* [Face tracking](face-tracking.md) - host/face_tracker.py continuously turns the servos toward a detected face in lazy or active mode. *(draft)*
* [Firmware (device HTTP server)](firmware.md) - The ESP32-S3 sketch that exposes StackChan hardware over HTTP and drives the avatar, camera, audio and touch reactions. *(draft)*
* [HTTP API](http-api.md) - The device endpoints exposed by the firmware: parameters, ranges, response bodies and failure codes. *(draft)*
* [MCP server](mcp-server.md) - mcp/stackchan_server.py is a local stdio MCP server exposing StackChan status, expressions, servos, photos, speech and tracking as agent tools. *(draft)*
* [Project overview](overview.md) - What stackchan-openapi is for, who uses it, and the main flows across firmware and host tools. *(draft)*
* [Speech input (streaming STT)](listening.md) - host/listen.py streams PCM from the device, detects the end of an utterance with VAD and RMS gates, and transcribes it with whisper-cli. *(draft)*
* [Speech output (text-to-speech)](speech.md) - host/speak.py turns text into a 16 kHz WAV, serves it from the host, and makes the device fetch, play and subtitle it. *(draft)*
* [Touch and shake events](touch-events.md) - How the firmware detects taps, pets, shakes and screen touches, and how host/touch_listener.py receives them. *(draft)*
* [stackchan-openapi — Schema & Conventions](SCHEMA.md) - Conventions for this OKF bundle — page types, folders, tags and team rules, layered on the OKF v0.3 spec. *(draft)*
