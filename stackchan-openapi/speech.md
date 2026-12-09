---
type: Module
title: "Speech output (text-to-speech)"
description: "host/speak.py turns text into a 16 kHz WAV, serves it from the host, and makes the device fetch, play and subtitle it."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [host, speech, audio]
sources:
  - id: speak
    title: "host/speak.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/speak.py"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
---

# Job

`host/speak.py` makes the robot say a piece of text. The pipeline is TTS → MP3 → 16 kHz mono WAV → local HTTP server → device `/play`, with a subtitle sent to `/speech` and an optional expression set on `/face`.[^speak] The README documents two TTS engines: ElevenLabs, which needs an API key, and edge-tts, which is free.[^readme-en]

# Interface

```
python host/speak.py [--host <ip>] [--host-ip <ip>] [--expr happy] [--edge] [--env .env] "text"
```

- `--host` — StackChan address; default `$STACKCHAN_HOST` or `192.168.0.162`.
- `--host-ip` — the host's LAN address that the robot will fetch audio from; auto-detected by opening a UDP socket toward `8.8.8.8:80` when omitted.
- `--expr` — expression to set after the audio file is ready.
- `--edge` — force edge-tts instead of trying ElevenLabs first.
- `--env` — path to a dotenv-style file, default `.env`.
- The remaining positional words are joined with spaces into the text.[^speak]

# TTS engines

**ElevenLabs** is tried first unless `--edge` is given. The script reads `ELEVEN_API_KEY`, `ELEVEN_VOICE_ID` and optionally `ELEVEN_MODEL` (default `eleven_v3`) from the env file, calls the v1 text-to-speech endpoint for the configured voice, requests `mp3_44100_128`, and writes the response to `host/audio/speak.mp3`. Missing key or voice simply returns failure, which triggers the edge-tts path.[^speak]

**edge-tts** runs the external `edge-tts` command with `--voice`, `--text` and `--write-media`. The voice is chosen by counting CJK and Latin characters: an all-Latin string gets `en-US-AriaNeural`, otherwise `zh-CN-XiaoxiaoNeural`, unless `EDGE_TTS_VOICE` is set to something other than `auto`. If the chosen voice fails, it retries with the English voice, the Chinese voice and `zh-CN-YunxiNeural` in turn.[^speak]

Before synthesis the text is normalized (curly quotes to straight, en/em dashes to hyphen, ellipsis to three dots). For the subtitle, bracketed segments such as ElevenLabs audio tags are stripped, with a fallback to the normalized text if nothing remains.[^speak]

# Audio conversion and playback

`convert_to_wav()` uses `/usr/bin/afconvert` on macOS with `-f WAVE -d LEI16@16000 -c 1`, and on other platforms uses `ffmpeg` from `PATH` or from `imageio-ffmpeg` if present, with `-ar 16000 -ac 1 -f wav`. Failure prints an install hint and aborts.[^speak] The WAV is then scaled in place to `VOLUME = 0.3` by unpacking, multiplying and repacking its 16-bit samples.[^speak]

After conversion the script computes the duration in milliseconds from the WAV frame count, sends `/speech` with the subtitle text and `dur`, then ensures a local `http.server` is listening on `AUDIO_PORT = 7071` bound to the host IP and passes `http://<host-ip>:7071/speak.wav` to `/play`. Once playback returns it clears the subtitle with an empty `/speech` call.[^speak] The firmware's `/play` handler downloads the WAV, requires a `data` chunk, and plays it with lip sync.[^firmware]

# Pitfalls

- The intermediate and served files are fixed names (`host/audio/speak.mp3`, `host/audio/speak.wav`), so two simultaneous `speak.py` runs overwrite each other.[^speak]
- The check for an existing audio server only tests whether something is listening on the port; a server serving a different directory is accepted.[^speak]
- The spawned `http.server` is never stopped; it keeps running after the command exits.[^speak]
- The script defaults to ElevenLabs-first, so without keys every call makes a failed HTTP attempt before falling back; `--edge` avoids that.[^speak]
- The `.env` parser is minimal: it only splits on the first `=` and does not support quoting or `export`.[^speak]
- Volume is fixed at 0.3, not exposed as a flag.[^speak]

The capture side is [speech input](listening.md); the `/play` and `/speech` endpoints are specified on the [HTTP API](http-api.md) page.

[^speak]: host/speak.py at 5a19488
[^readme-en]: README_EN.md at 5a19488
[^firmware]: firmware/firmware.ino at 5a19488
