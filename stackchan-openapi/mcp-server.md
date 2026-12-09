---
type: Module
title: "MCP server"
description: "mcp/stackchan_server.py is a local stdio MCP server exposing StackChan status, expressions, servos, photos, speech and tracking as agent tools."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [mcp, host]
sources:
  - id: mcp-server
    title: "mcp/stackchan_server.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/stackchan_server.py"
  - id: mcp-readme
    title: "mcp/README.md"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/README.md"
---

# Job

`mcp/stackchan_server.py` is a minimal Model Context Protocol server over stdio. It translates JSON-RPC `tools/call` requests into HTTP calls to the device or into subprocess runs of the host scripts, so an agent can control the robot without composing raw HTTP itself.[^mcp-server] The MCP README frames it the same way: a local stdio server that wraps the Stack-chan HTTP API and host-side tools.[^mcp-readme]

# Protocol

The server reads one JSON object per line from stdin and writes one JSON response per line to stdout. It implements `initialize`, `ping`, `tools/list` and `tools/call`; notifications without an `id` are ignored, an unknown method returns JSON-RPC error `-32601`, and a tool exception returns `-32000` with the exception message. `initialize` echoes the client's protocol version or defaults to `2024-11-05`, advertises the `tools` capability without list changes, and reports `stackchan-openapi` version `0.1.0`.[^mcp-server]

# Tools

| Tool | Arguments | Behavior |
|---|---|---|
| `stackchan_status` | none | GET `/status`[^mcp-server] |
| `stackchan_set_face` | `expr` (enum of the eight expressions) | GET `/face`[^mcp-server] |
| `stackchan_home` | none | GET `/home`[^mcp-server] |
| `stackchan_move_servo` | `yaw`, `pitch`, `speed` (default 300) | GET `/servo`; integers validated and ranges declared in the schema[^mcp-server] |
| `stackchan_take_photo` | none | GET `/camera`, write a JPEG to the temp directory, return text plus base64 image content[^mcp-server] |
| `stackchan_speech` | `text`, optional `duration_ms` | GET `/speech`[^mcp-server] |
| `stackchan_speak` | `text`, optional `expr`, `host`, `host_ip` | Run `host/speak.py --edge` and report its output[^mcp-server] |
| `stackchan_look_at_me` | `timeout_s`, `settle_s`, `active`, `flip_yaw`, `flip_pitch`, `host` | Run the tracker briefly, stop it after motion settles, return `looked` and a log tail[^mcp-server] |
| `stackchan_start_face_tracking` | `active`, `flip_yaw`, `flip_pitch`, `host` | Start the tracker in the background and return its PID and log paths[^mcp-server] |
| `stackchan_stop_face_tracking` | none | Kill the PID recorded by the tracker start[^mcp-server] |

The defaults differ from the command-line trackers: face tracking defaults to `active: true` and `flip_yaw: true`, and the speak tool always forces edge-tts.[^mcp-server][^mcp-readme]

# Configuration

The server reads its settings from environment variables and falls back to hard-coded values:[^mcp-server]

| Variable | Default |
|---|---|
| `STACKCHAN_HOST` | `192.168.1.120` |
| `HOST_IP` | `192.168.1.113` |
| `STACKCHAN_PYTHON` | `C:\Users\syadmi\AppData\Local\Python\pythoncore-3.14-64\python.exe` |
| `STACKCHAN_FLIP_YAW` | `1` (true) |
| `STACKCHAN_FLIP_PITCH` | `0` (false) |
| `STACKCHAN_TMP` | `C:\tmp` |

The MCP README documents the same settings and gives a Codex `mcp_servers.stackchan` TOML block with an absolute path to the server script and these env values.[^mcp-readme]

# Process management

The tracker tools do not use a service manager: `start_tracker()` checks a PID file in the temp directory, launches the tracker with `subprocess.Popen` and `CREATE_NO_WINDOW` on Windows, appends stdout/stderr to log files, and writes the new PID. `stop_tracker()` tests whether the PID is alive (`tasklist` on Windows, `os.kill(pid, 0)` elsewhere), kills it (`taskkill /T /F` or `SIGTERM`), waits up to 2 seconds, and removes the PID file.[^mcp-server]

`look_at_me()` stops any existing tracker, starts a fresh one, then polls the log for `servo->`, `] settled` or `[search] found face`; once motion is seen it waits `settle_s` seconds and then kills the process, returning the last 20 log lines.[^mcp-server]

`stackchan_speak` and the tracker launch use the configured Python executable and prepend its directory and `Scripts` subdirectory to `PATH`, so the `edge-tts`/`ffmpeg` entry points installed next to that interpreter are found.[^mcp-server]

# Direct smoke tests

The server has a `--call` mode for testing one tool without MCP, for example:[^mcp-readme]

```
python mcp/stackchan_server.py --call stackchan_status
python mcp/stackchan_server.py --call stackchan_set_face --args '{"expr":"happy"}'
```

The process exits 0 when the tool result is not an error and 1 when it is.[^mcp-server]

# Pitfalls

- The committed Python path and temp directory are one developer's Windows machine; every other machine must override `STACKCHAN_PYTHON` and `STACKCHAN_TMP`.[^mcp-server][^mcp-readme]
- The MCP README's tool list omits `stackchan_take_photo`, which the server actually exposes, so the README and the code disagree on the tool set.[^mcp-readme][^mcp-server]
- `stackchan_speak` always passes `--edge`, so the ElevenLabs path is unreachable through MCP.[^mcp-server]
- `look_at_me` depends on log strings from the tracker and on the tracker writing enough output to the redirected file; a silent tracker looks like "not looked".[^mcp-server]
- PID files can go stale or be reused; the server checks liveness but not that the process is still the tracker.[^mcp-server]

The tracker it drives is described on the [face tracking](face-tracking.md) page; the endpoints it calls are on the [HTTP API](http-api.md) page.

[^mcp-server]: mcp/stackchan_server.py at 5a19488
[^mcp-readme]: mcp/README.md at 5a19488
