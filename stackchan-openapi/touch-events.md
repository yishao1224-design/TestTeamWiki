---
type: Module
title: "Touch and shake events"
description: "How the firmware detects taps, pets, shakes and screen touches, and how host/touch_listener.py receives them."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [firmware, host, hardware]
sources:
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: touch-listener
    title: "host/touch_listener.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/touch_listener.py"
  - id: config-example
    title: "firmware/config.h.example"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/config.h.example"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
---

# Job

The device reacts to physical interaction on its own — changing expression, flashing the RGB LED and moving the servos — and also reports each interaction to a host process over a one-way HTTP callback. `host/touch_listener.py` is the reference receiver: it prints labeled events and can run a shell command for each one.[^firmware][^touch-listener]

# Event types

| Event | Trigger on the device | Callback port |
|---|---|---|
| `pet` | Forward swipe over the head touch sensor; sets `happy`, wiggles pitch[^firmware] | 7070 |
| `pet_reverse` | Backward swipe; sets `doubt`[^firmware] | 7070 |
| `tap` | Two confirmed taps within 800 ms; sets `happy`[^firmware] | 7070 |
| `shake` | Accelerometer magnitude change above 0.8 three times; light/servo animation and `doubt`[^firmware] | 7070 |
| `screen_tap` | Press on the display; sets `happy`[^firmware] | 7072 |

The listener's documentation lists the same five types and their human-readable reactions.[^touch-listener]

# Firmware detection

A tap is not accepted from a single sample: after `wasPressed()`, the loop takes five further samples 8 ms apart and requires at least three pressed readings. Two accepted taps within an 800 ms window become a double tap and fire `tap`; a lone accepted tap only flashes the LED.[^firmware] The forward and backward swipe checks run first, and a swipe suppresses the tap branch for that iteration.[^firmware]

Shake detection reads the BMI270 accelerometer every 50 ms, compares the acceleration magnitude with the previous reading, increments a counter when the delta exceeds 0.8 and decrements it otherwise, and fires when the counter reaches three, with a 5-second cooldown. The reaction is a short sequence of colors and servo moves, after which it notifies `shake`.[^firmware]

Screen touches use `M5.Touch.getDetail()` and a latch so one press fires once until release.[^firmware]

# Callback format

`notifyCallback(type, port)` opens a `WiFiClient` to the compile-time `CALLBACK_HOST` and sends:[^firmware]

```
POST /touch HTTP/1.1
Host: <callback-host>
Content-Type: application/json

{"event":"touch","type":"<type>"}
```

The callback host and the device's static IP block live in `firmware/config.h`, copied from `config.h.example`; the example points at `192.168.0.186`.[^config-example] The firmware does not check the response, retry, or queue events, so a host that is offline or firewalled simply misses them.[^firmware]

# Host listener

`host/touch_listener.py` runs an `HTTPServer` on `0.0.0.0:<port>`, default 7070, and handles `POST` only. It parses the JSON body, maps the `type` to a label, and prints a timestamped line; a per-type 5-second debounce suppresses repeats, but the suppressed event is still acknowledged with `{"ok":true}`.[^touch-listener] With `--command`, it substitutes the event type into a `{type}` placeholder and runs the result through the shell with output discarded.[^touch-listener]

Arguments are `--port` (default 7070) and `--command` (default none).[^touch-listener] The README's hardware description says the head has three capacitive zones, which is what the `/touch` endpoint reports as front/middle/back intensities.[^readme-en][^firmware]

# Pitfalls

- **Port 7072 has no default receiver.** The firmware sends `screen_tap` to 7072, while `touch_listener.py` defaults to 7070; run a second listener on 7072 or screen taps are only handled locally.[^firmware][^touch-listener]
- The callback goes to the IP compiled into `config.h`, not to the machine that last called the API, so moving the host means reflashing.[^config-example][^firmware]
- There is no authentication or origin check on the callback; anything that can reach the listener can post events.[^touch-listener]
- The debounce map is in memory and per event type, so a restart clears it.[^touch-listener]
- `--command` is executed with `shell=True` and only replaces `{type}`; it is meant for trusted operators, not untrusted event text.[^touch-listener]

The device-side touch handling is part of the [firmware](firmware.md); the read-only `/touch` endpoint is on the [HTTP API](http-api.md) page.

[^firmware]: firmware/firmware.ino at 5a19488
[^touch-listener]: host/touch_listener.py at 5a19488
[^config-example]: firmware/config.h.example at 5a19488
[^readme-en]: README_EN.md at 5a19488
