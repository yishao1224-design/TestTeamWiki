---
type: Module
title: "Firmware (device HTTP server)"
description: "The ESP32-S3 sketch that exposes StackChan hardware over HTTP and drives the avatar, camera, audio and touch reactions."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [firmware, hardware, http-api]
sources:
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: config-example
    title: "firmware/config.h.example"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/config.h.example"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
  - id: repo-agents
    title: "AGENTS.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/AGENTS.md"
---

# Job

`firmware/firmware.ino` is the only device-side source file. It turns the StackChan CoreS3 into an HTTP server for the robot's hardware: eight facial expressions, two servos, a JPEG camera, status, touch readings, WAV recording, raw PCM streaming, WAV playback, subtitles and a microphone volume reading.[^firmware] The repository guidelines describe it as containing the CoreS3 HTTP handlers, camera/audio/servo integration and avatar behavior.[^repo-agents]

# Key files

- `firmware/firmware.ino` — the whole sketch: custom avatar drawing, camera setup, audio buffers, HTTP handlers, touch/shake logic and the main loop.[^firmware]
- `firmware/config.h.example` — the committed template for `config.h`, holding WiFi credentials, a static IP block, the callback host and the mDNS name.[^config-example]
- `firmware/config.h` — the local, Git-ignored copy the sketch actually includes; it must exist before compilation.[^config-example][^repo-agents]

# Dependencies

The sketch includes the M5Stack StackChan board support (`M5StackChan.h`), `WiFi`, `WebServer`, `ESPmDNS`, `esp_camera`, the `Avatar`/`Face` drawing library and `HTTPClient` for fetching audio from the host.[^firmware] The target board is `m5stack:esp32:m5stack_cores3`, so the M5Stack ESP32 core must be installed for `arduino-cli`.[^readme-en]

# Startup and main loop

`setup()` starts serial at 115200, initializes `M5StackChan`, then configures a static IP (`STATIC_IP`, `GATEWAY_IP`, `SUBNET_MASK`, `DNS_IP`), connects to WiFi, disables WiFi sleep, and waits up to 30 attempts at 500 ms each.[^firmware][^config-example] It then starts mDNS with `MDNS_NAME`, allocates the audio buffers in PSRAM, initializes the camera, records whether the IMU is available, registers the twelve routes, starts the server, installs a custom `Face` made of custom eye/mouth/brow drawables, and sends the servos home.[^firmware]

`loop()` calls `M5StackChan.update()` and `server.handleClient()`, reconnects WiFi every 30 seconds when disconnected, and after a five-second startup grace period runs shake detection, head-touch and swipe reactions, screen-touch reaction, lip-sync updates, and resets touch expressions after 3 seconds and HTTP-set expressions after 30 seconds.[^firmware]

# Interfaces

The sketch's outward interface is the HTTP API documented on the [HTTP API](http-api.md) page; it also opens TCP connections to the host for touch callbacks and PCM streaming.[^firmware] Configuration is compile-time, through the macros in `config.h`.[^config-example]

# Avatar and display subsystem

The sketch replaces the library's default face parts with three custom drawables:[^firmware]

- `CustomEye` draws the rectangle eyes, the `^^` happy eyes, and two custom expressions — `love` (heart eyes plus blush) and `eyeroll` (eye socket with the pupil at the top).[^firmware]
- `CustomMouth` draws lip-sync bars when the avatar's mouth-open ratio is above 0.15, plus expression-specific arcs and lines.[^firmware]
- `CustomBrow` draws brows, the anger mark, the "Zzz" for sleepy, the "?" for doubt, and the subtitle bar.[^firmware]

The custom expressions are only active while the avatar's expression is `Neutral`; the code stores the requested name in `g_customExpr` and renders `love`/`eyeroll` from the neutral base.[^firmware] Subtitles are a separate bottom bar: the text is broken into at most 16 lines of at most 60 bytes, using 8 px per ASCII byte and 16 px per multi-byte character against a 292 px line width, and pages of two lines are timed against `dur` or a 250 ms-per-character fallback.[^firmware]

# Camera

The camera is a GC0308 connected through the sketch's explicit pin map, initialized at 20 MHz with `PIXFORMAT_RGB565`, `FRAMESIZE_QVGA` (320×240), two frame buffers in PSRAM and `CAMERA_GRAB_LATEST`.[^firmware] `/camera` asks the driver for a frame twice (to discard a possibly stale one), converts the RGB565 frame to JPEG at quality 80 with `frame2jpg`, and returns it as `image/jpeg`.[^firmware] The README explains why this is software conversion: the GC0308 has no hardware JPEG encoder, so quality is low but adequate for face detection.[^readme-en]

# Audio

The sketch treats microphone and speaker as mutually exclusive because they share the I2S bus: `startMic()` stops and ends the speaker first, and `startSpeaker()` waits for recording to finish and ends the microphone first.[^firmware] The README states the same half-duplex limitation.[^readme-en]

- **Recording** uses a PSRAM buffer sized for 15 seconds at 16 kHz mono 16-bit, writes a RIFF/WAVE header, records in 1600-sample chunks, and optionally stops early on voice activity: speech starts above RMS 200, and 30 consecutive chunks below RMS 150 end the recording.[^firmware] A 500 ms cooldown returns HTTP 429.[^firmware]
- **Streaming** records 1600-sample chunks and writes them raw to a host TCP connection for up to 120 seconds, stopping when the host disconnects.[^firmware]
- **Playback** fetches a WAV up to 2,000,000 bytes with a 10-second HTTP timeout and a 10-second stall timeout, parses the `data` chunk and sample rate from the header, then plays the raw samples with `M5.Speaker.playRaw`.[^firmware]
- **Lip sync** keeps a pointer into the WAV samples and, every 40 ms, computes a short RMS window around the elapsed playback position and sets the avatar's mouth-open ratio, capped at 1.0 with a scale of 1800.[^firmware]

# Touch, shake and callbacks

The loop reacts to four kinds of physical input:[^firmware]

- A forward head swipe sets `happy`, wiggles the pitch servo and notifies `pet`.
- A backward swipe sets `doubt` and notifies `pet_reverse`.
- A tap is accepted only after five samples confirm at least three pressed readings; two taps within 800 ms count as a double tap, set `happy` and notify `tap`.
- A screen press sets `happy` and notifies `screen_tap`.
- A shake is detected when the accelerometer magnitude changes by more than 0.8 three times, with a 5-second cooldown; it runs a short light/servo animation and notifies `shake`.

`notifyCallback()` opens a plain `WiFiClient` to `CALLBACK_HOST` and writes a minimal HTTP POST with `{"event":"touch","type":"<type>"}`; it does not check the response.[^firmware] Pet, tap and shake events go to port 7070, screen taps to port 7072.[^firmware]

# Limits worth knowing

The HTTP handlers are synchronous, so `/record`, `/stream` and `/play` block the main loop while they run.[^firmware] The camera is initialized once; if initialization fails, `/camera` returns 503 and `/status` reports the recorded error string.[^firmware] Subtitle text is truncated to 16 lines, and custom `love`/`eyeroll` faces disappear as soon as the expression changes or the 30-second HTTP expression timeout resets to neutral.[^firmware]

[^firmware]: firmware/firmware.ino at 5a19488
[^config-example]: firmware/config.h.example at 5a19488
[^readme-en]: README_EN.md at 5a19488
[^repo-agents]: AGENTS.md at 5a19488
