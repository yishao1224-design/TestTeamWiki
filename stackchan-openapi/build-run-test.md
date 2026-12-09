---
type: Playbook
title: "Build, run, test and deploy"
description: "The exact commands to compile and flash the firmware, install host dependencies, run each tool, test it, and operate the robot."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [setup, firmware, host, mcp]
sources:
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
  - id: repo-agents
    title: "AGENTS.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/AGENTS.md"
  - id: config-example
    title: "firmware/config.h.example"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/config.h.example"
  - id: firmware
    title: "firmware/firmware.ino"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/firmware/firmware.ino"
  - id: gitignore
    title: ".gitignore"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/.gitignore"
  - id: mcp-readme
    title: "mcp/README.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/README.md"
  - id: mcp-server
    title: "mcp/stackchan_server.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/stackchan_server.py"
  - id: find-face
    title: "host/find_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/find_face.py"
  - id: test-find-face
    title: "host/test_find_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/test_find_face.py"
  - id: test-face-tracker
    title: "host/test_face_tracker.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/test_face_tracker.py"
  - id: touch-listener
    title: "host/touch_listener.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/touch_listener.py"
  - id: speak
    title: "host/speak.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/speak.py"
  - id: listen
    title: "host/listen.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/listen.py"
---

# Prerequisites

- A StackChan kit based on M5Stack CoreS3 (ESP32-S3) with its camera, servos, display, microphone, speaker and touch sensors.[^readme-en]
- `arduino-cli` with the M5Stack ESP32 core for the firmware.[^readme-en]
- Python 3 on the host for the scripts, plus the optional ML/TTS packages listed below.[^readme-en]
- A host IP reachable from the device; the firmware calls back to it for touch events and audio streaming.[^config-example]

# 1. Configure the firmware

```bash
cp firmware/config.h.example firmware/config.h
```

Edit `firmware/config.h` and set `WIFI_SSID`, `WIFI_PASSWORD`, the static IP block (`STATIC_IP`, `GATEWAY_IP`, `SUBNET_MASK`, `DNS_IP`), `CALLBACK_HOST` (the host that receives events) and `MDNS_NAME`.[^config-example] The real `config.h` is Git-ignored and must never be committed.[^gitignore]

# 2. Build and flash

```bash
brew install arduino-cli                 # macOS, if arduino-cli is missing
arduino-cli core install m5stack:esp32

arduino-cli compile --fqbn m5stack:esp32:m5stack_cores3 firmware/
arduino-cli upload  --fqbn m5stack:esp32:m5stack_cores3 --port /dev/cu.usbmodem* firmware/
```

The two `arduino-cli` commands are the documented build and flash steps; substitute the serial port for your machine on the upload (`COMx` on Windows).[^readme-en][^repo-agents] The board must be the CoreS3 FQBN or the pin map and board support will not match.[^readme-en]

# 3. Verify the device

Open `http://<stackchan-ip>/` in a browser; the firmware serves a small HTML control panel that links to the expression, servo, camera, record, volume and status endpoints.[^readme-en] If mDNS is configured, `http://stackchan.local/` should resolve too.[^config-example] The display prints the assigned IP and the camera/audio initialization status at boot.[^firmware]

# 4. Install host dependencies

```bash
pip install opencv-python mediapipe numpy
pip install insightface onnxruntime      # optional: identity verification
pip install edge-tts                     # optional: free TTS
pip install requests                     # optional: ElevenLabs TTS / non-macOS HTTP
pip install webrtcvad                    # optional: speech-to-text VAD
```

The first line is the common set in the README; the rest are the optional packages the repository guidelines list.[^readme-en][^repo-agents] `host/listen.py` additionally needs a `whisper-cli` binary and a GGML model, and `host/speak.py` needs either macOS `afconvert` or `ffmpeg` (or `imageio-ffmpeg`).[^listen][^speak]

# 5. Run the tools

The tools that talk to the device take `--host`, defaulting to `$STACKCHAN_HOST` or `192.168.0.162`; the touch listener instead takes `--port` and `--command`.[^find-face][^touch-listener]

| Task | Command |
|---|---|
| Register a face | `python host/register_face.py photo1.jpg photo2.jpg -o my_face.pkl`[^readme-en] |
| Find and center a face | `python host/find_face.py --host <ip>` or with `--face-db my_face.pkl`[^readme-en] |
| Track continuously | `python host/face_tracker.py --host <ip>` (lazy) or `--active`[^readme-en] |
| Speak with free TTS | `python host/speak.py --edge --host <ip> "Hello"`[^repo-agents] |
| Listen and transcribe | `python host/listen.py --host <ip> --whisper-model <model.bin>`[^repo-agents] |
| Receive touch events | `python host/touch_listener.py --port 7070`[^touch-listener] |

The repository guidelines use `find_face.py` and `speak.py --edge` as smoke tests: the first exercises camera, face detection, HTTP and servos; the second exercises subtitle display and playback.[^repo-agents]

# 6. Run through MCP

The MCP server runs on stdio and is normally configured in the agent's MCP config rather than started by hand. For a local smoke test:

```bash
python mcp/stackchan_server.py --call stackchan_status
python mcp/stackchan_server.py --call stackchan_set_face --args '{"expr":"happy"}'
```

The MCP README gives the Codex TOML block, the environment overrides and the Python dependency line for `stackchan_speak` (`edge-tts` and `imageio-ffmpeg`).[^mcp-readme] Set `STACKCHAN_PYTHON` and `STACKCHAN_TMP` before running on any machine other than the one the defaults were written for.[^mcp-server]

# 7. Test

```bash
python host/test_face_tracker.py
python host/test_find_face.py
```

There is no separate test runner, CI workflow or dependency manifest in the repository; the two `unittest` files are run directly.[^test-find-face][^test-face-tracker] `test_face_tracker.py` stubs `cv2`, `numpy` and MediaPipe so it runs without the ML stack, while `test_find_face.py` imports the real `find_face` module and therefore needs the installed packages.[^test-face-tracker][^find-face] Because `find_face` redirects file descriptors 1 and 2 to `/dev/null` at import, a missing ML dependency can make that test exit 1 with no message.[^find-face]

The repository guidelines state that there is no automated test suite yet and recommend compiling the firmware and checking `/status`, `/camera`, `/face`, `/servo`, `/record` and `/play` against real hardware, plus running the affected host script against a real robot.[^repo-agents]

# 8. Deploy and operate

Deployment is a manual flash: connect the device over USB, run the upload command, and let it join WiFi with the configured static IP. There is no OTA update path, no service definition and no container packaging in the repository.[^readme-en][^repo-agents]

After flashing, the host pieces are plain long-running or one-shot commands: `touch_listener.py` is a server, `face_tracker.py` is a loop, `speak.py`/`find_face.py`/`listen.py` are one-shots, and `mcp/stackchan_server.py` is spawned by the MCP client.[^repo-agents][^mcp-readme] Keep the device and host on the same LAN, keep `CALLBACK_HOST` in sync with the host's address, and do not commit `config.h`, `.env`, face databases, photos or audio captures.[^repo-agents][^gitignore]

# What is missing

The repository has no `requirements.txt`, `pyproject.toml`, lockfile, Makefile, CI configuration or firmware test harness; dependency versions are whatever `pip` and `arduino-cli` install at the time.[^gitignore][^repo-agents] The only "test" automation is the two host `unittest` files.[^test-face-tracker][^test-find-face]

For what the pieces do, start from [overview](overview.md) and [architecture](architecture.md); the device internals are on the [firmware](firmware.md) page.

[^readme-en]: README_EN.md at 5a19488
[^repo-agents]: AGENTS.md at 5a19488
[^config-example]: firmware/config.h.example at 5a19488
[^firmware]: firmware/firmware.ino at 5a19488
[^gitignore]: .gitignore at 5a19488
[^mcp-readme]: mcp/README.md at 5a19488
[^mcp-server]: mcp/stackchan_server.py at 5a19488
[^find-face]: host/find_face.py at 5a19488
[^test-find-face]: host/test_find_face.py at 5a19488
[^test-face-tracker]: host/test_face_tracker.py at 5a19488
[^touch-listener]: host/touch_listener.py at 5a19488
[^speak]: host/speak.py at 5a19488
[^listen]: host/listen.py at 5a19488
