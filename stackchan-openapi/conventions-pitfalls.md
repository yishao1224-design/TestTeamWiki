---
type: Conventions
title: "Conventions, pitfalls and open questions"
description: "The repository's coding and review conventions, the traps found while reading the code, and questions a person should settle."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [pitfalls, open-question, setup]
sources:
  - id: repo-agents
    title: "AGENTS.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/AGENTS.md"
  - id: gitignore
    title: ".gitignore"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/.gitignore"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
  - id: readme-zh
    title: "README.md (Chinese)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README.md"
  - id: config-example
    title: "firmware/config.h.example"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/config.h.example"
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
  - id: mcp-readme
    title: "mcp/README.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/README.md"
---

# Coding conventions

The repository guidelines ask for concise, procedural code that matches the existing scripts:[^repo-agents]

- **Python** — 4-space indentation, `snake_case` functions, uppercase constants, `argparse` for CLIs, and standalone scripts unless reuse clearly justifies a shared module.[^repo-agents]
- **Firmware** — the existing Arduino/C++ style: `camelCase` functions, uppercase constants/macros, handlers named `handleX`, and section banners.[^repo-agents]
- **Commits** — short imperative subjects, one focused change per commit, present tense, no trailing period.[^repo-agents]
- **Pull requests** — a brief summary, the affected firmware/API/host areas, commands run, hardware tested, new configuration or dependencies, and screenshots or logs for UI, camera, speech or tracking changes.[^repo-agents]
- **Secrets** — never commit `firmware/config.h`, `.env`, API keys, WiFi credentials, face databases, photos or audio captures; prefer environment variables such as `STACKCHAN_HOST`, `HOST_IP` and `WHISPER_MODEL`.[^repo-agents] The `.gitignore` enforces part of this for `config.h`, `*.pkl`, `*.jpg`, `*.wav`, `__pycache__/`, `.DS_Store` and `mcp/*.log`.[^gitignore]

# Pitfalls

**Configuration is compile-time.** WiFi credentials, static IP, callback host and mDNS name are macros in `config.h`; changing networks or moving the host means editing and reflashing, not a runtime setting.[^config-example][^firmware]

**The callback IP is not discovered.** Touch events and the PCM stream connect to `CALLBACK_HOST`, not to the address of the last HTTP client, so the device and the host must agree on that IP.[^config-example][^firmware]

**Microphone and speaker are exclusive.** Both live on one I2S bus; `startMic()` ends the speaker and `startSpeaker()` ends the microphone. The README states the half-duplex limitation explicitly.[^firmware][^readme-en]

**The camera has no hardware JPEG encoder.** Frames are captured as RGB565 and converted in software, which is why image quality is low and why `/camera` costs CPU on the device.[^firmware][^readme-en]

**macOS LAN access needs the curl workaround.** Python sockets can fail with `Errno 65` when talking to LAN devices under the local-network privacy permission; `host/curl_session.py` and the `curl` calls in `listen.py` exist for that reason.[^readme-en][^find-face][^listen]

**HTTP handlers block the main loop.** Recording, streaming and playback run synchronously inside `server.handleClient()`, so animations, touch reactions and other requests wait.[^firmware]

**Destination defaults disagree.** The host CLIs default to `192.168.0.162`, the config example uses the `192.168.0.x` network with callback host `192.168.0.186`, and the MCP server defaults to `192.168.1.120` with host `192.168.1.113`.[^find-face][^config-example][^mcp-server] A command run with defaults on the wrong network simply times out.

**Screen taps go to a port with no default receiver.** The firmware sends `screen_tap` to port 7072, but `touch_listener.py` listens on 7070 by default.[^firmware][^touch-listener]

**The face finder scans before it checks the current view.** The README's flow starts with "check current position", but `--check-current-first` is off by default, so the script always starts the twelve-position scan.[^readme-en][^find-face]

**The MCP README's tool list is incomplete.** The README lists nine tools and omits `stackchan_take_photo`, which the server registers.[^mcp-readme][^mcp-server]

**Tests are not hermetic.** `test_face_tracker.py` stubs the heavy modules, but `test_find_face.py` imports the real `find_face` and needs OpenCV, MediaPipe and ONNX Runtime; because `find_face` redirects descriptors 1 and 2 at import, a missing dependency can produce exit 1 with no message.[^find-face][^repo-agents]

**The AGENTS.md test statement is out of date.** It says there is no automated test suite yet, while two `unittest` files exist; it also predates the MCP server in its project-structure list.[^repo-agents]

**Fixed filenames collide.** `speak.py` always writes `host/audio/speak.mp3`/`speak.wav`, and `listen.py` always writes `listen_last.wav`, so concurrent runs overwrite each other.[^speak][^listen]

**The speech helper leaves a server running.** `speak.py` starts `python -m http.server 7071` and never stops it.[^speak]

**The stream and the listener disagree on length.** `listen.py` stops at 110 seconds by default while the firmware streams for up to 120 seconds.[^listen][^firmware]

**There is no authentication anywhere.** The HTTP API, the touch callback listener and the PCM stream are plain unauthenticated LAN services.[^firmware][^touch-listener]

**There is no dependency or build manifest.** The repository has no `requirements.txt`, lockfile, CI workflow or firmware test harness; versions are whatever the tools install.[^gitignore][^repo-agents]

**Subtitles and expressions are bounded.** `/speech` truncates to 16 lines, and a non-neutral HTTP expression resets to neutral after 30 seconds.[^firmware]

# Open questions

1. **Which network is canonical?** The config example, the host default and the MCP defaults describe different subnets and callback IPs; a person should say which one the team actually uses.[^config-example][^find-face][^mcp-server]
2. **Who consumes `screen_tap`?** The firmware sends it to 7072, but the only listener shipped defaults to 7070. Is a second listener expected, or is the port a leftover?[^firmware][^touch-listener]
3. **Is "check current view first" still the intended behavior?** The README describes it as step one, the code makes it opt-in; the test file explicitly pins the default to "skip current view".[^readme-en][^find-face]
4. **Should `stackchan_take_photo` be documented in the MCP README?** It exists in code but not in the README's tool list.[^mcp-readme][^mcp-server]
5. **How should the tests and firmware checks run in CI?** There is no workflow, and the two host tests have different dependency requirements.[^repo-agents]
6. **Is the `curl` branch in `listen.py` intentional on non-macOS?** It imports `requests` but still spawns `curl` on every platform.[^listen]
7. **Does `/tmp` work on the team's Windows machines?** The face tools download their model to `/tmp/blaze_face_short_range.tflite`, while the MCP defaults target Windows paths.[^find-face][^face-tracker][^mcp-server]
8. **Is MIT licensing complete?** The READMEs state MIT, but the checkout has no `LICENSE` file.[^readme-en][^readme-zh]

# Related pages

The [build, run and test](build-run-test.md) page turns the conventions into commands; the [firmware](firmware.md) and [MCP server](mcp-server.md) pages give the module-level detail behind several of these pitfalls.

[^repo-agents]: AGENTS.md at 5a19488
[^gitignore]: .gitignore at 5a19488
[^readme-en]: README_EN.md at 5a19488
[^readme-zh]: README.md at 5a19488
[^config-example]: firmware/config.h.example at 5a19488
[^firmware]: firmware/firmware.ino at 5a19488
[^find-face]: host/find_face.py at 5a19488
[^face-tracker]: host/face_tracker.py at 5a19488
[^speak]: host/speak.py at 5a19488
[^listen]: host/listen.py at 5a19488
[^touch-listener]: host/touch_listener.py at 5a19488
[^mcp-server]: mcp/stackchan_server.py at 5a19488
[^mcp-readme]: mcp/README.md at 5a19488
