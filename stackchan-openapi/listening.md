---
type: Module
title: "Speech input (streaming STT)"
description: "host/listen.py streams PCM from the device, detects the end of an utterance with VAD and RMS gates, and transcribes it with whisper-cli."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [host, speech, audio]
sources:
  - id: listen
    title: "host/listen.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/listen.py"
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: repo-agents
    title: "AGENTS.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/AGENTS.md"
---

# Job

`host/listen.py` is the speech-to-text command. It binds a TCP port, asks the firmware to stream raw microphone PCM to it, watches the stream with WebRTC VAD plus an RMS energy gate, cuts the utterance at the end of speech, writes a WAV, and runs `whisper-cli` over it. The transcript goes to stdout; diagnostics go to stderr with timestamps.[^listen]

# Flow

1. Bind an ephemeral TCP port on `0.0.0.0`, listen with a 5-second accept timeout, and kick the firmware with `GET /stream?port=<port>` from a background `curl` process.[^listen][^firmware]
2. Accept the device connection, then read 320-sample frames (20 ms at 16 kHz, 640 bytes each).[^listen]
3. Discard the first 25 frames to skip the microphone's startup pop.[^listen]
4. Apply a gain of 15 with clipping, then mark a frame voiced only if both the frame RMS exceeds 3500 and `webrtcvad` (mode 3) says it is speech.[^listen]
5. Start the utterance after 3 consecutive voiced frames, and prepend the 15-frame (300 ms) preroll ring buffer so the first syllable is not clipped.[^listen]
6. End the utterance after 45 consecutive silent frames (about 0.9 s); trim most of the trailing silence before returning the samples.[^listen]
7. Give up with "no speech" after `--no-speech-timeout` seconds without a start, or stop at `--max-secs`.[^listen]

The double gate exists because WebRTC VAD alone flags amplified background noise as speech; the code documents calibration values of roughly 2000–2800 RMS for background and 6700–17500 RMS for speech.[^listen]

# Transcription

The samples are written to `host/audio/listen_last.wav` as 16 kHz mono 16-bit. If the whole clip's RMS is below 500 it is treated as too quiet and returns an empty transcript.[^listen] Otherwise the script runs:

```
whisper-cli -m <model> -l <language> -f <wav> --no-timestamps -t 4 [--prompt <prompt>]
```

It strips lines that look like Whisper/ggml loading output, converts a small set of traditional Chinese characters to simplified, trims punctuation, rejects transcripts shorter than two characters, and filters a hard-coded list of common silence hallucinations (for example "谢谢观看", "subscribe", "thank you").[^listen]

# Interface

| Argument | Default | Meaning |
|---|---|---|
| `--host` | `$STACKCHAN_HOST` or `192.168.0.162` | Device address[^listen] |
| `--no-speech-timeout` | 8.0 s | Give up when no speech starts[^listen] |
| `--max-secs` | 110.0 s | Maximum capture length[^listen] |
| `--whisper-model` | `$WHISPER_MODEL`, else `~/models/whisper/ggml-large-v3-turbo.bin` if it exists | GGML model path; required if neither is set[^listen] |
| `--language` | `zh` | Whisper language code[^listen] |
| `--prompt` | empty | Whisper prompt for vocabulary hints[^listen] |
| `--audio-dir` | `host/audio` | Where `listen_last.wav` is written[^listen] |

Exit codes are 0 for a transcript on stdout, 1 for no speech or a too-short/too-quiet/empty transcript, and 2 for a streaming error or a missing model argument.[^listen]

# Dependencies

- `webrtcvad` for voice activity detection.[^listen]
- `whisper-cli` on `PATH` plus a GGML model file.[^listen]
- `curl` for the kick request; the script always spawns `curl`, using `/usr/bin/curl` on macOS and plain `curl` elsewhere, even though it imports `requests` on non-macOS.[^listen]
- The firmware's `/stream` endpoint, which pushes 16 kHz mono int16 PCM over TCP for at most 120 seconds.[^firmware]

The repository guidelines list `webrtcvad` among the optional host packages and `WHISPER_MODEL` as the preferred local setting for the model path.[^repo-agents]

# Pitfalls

- `--max-secs` defaults to 110 s while the firmware cuts a stream at 120 s, so long monologues end when the command stops reading, not when the device does.[^listen][^firmware]
- The gain of 15 is applied before VAD and before writing the WAV, so the saved audio is deliberately hot and clipped; it is meant for recognition, not listening.[^listen]
- `listen_last.wav` is a single fixed filename, so concurrent runs overwrite each other.[^listen]
- The hallucination filter is a fixed word list and the traditional-to-simplified table covers only a small set of characters; other hallucinations or scripts pass through.[^listen]
- The device's `/stream` endpoint connects back to `CALLBACK_HOST`, not to the address of whoever sent the HTTP request, so the host IP must match the firmware's `config.h`.[^firmware]

The playback side is [speech output](speech.md); the `/stream` endpoint is specified on the [HTTP API](http-api.md) page.

[^listen]: host/listen.py at 5a19488
[^firmware]: firmware/firmware.ino at 5a19488
[^repo-agents]: AGENTS.md at 5a19488
