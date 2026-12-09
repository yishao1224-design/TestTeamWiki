---
type: Module
title: "Face tracking"
description: "host/face_tracker.py continuously turns the servos toward a detected face in lazy or active mode."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [host, vision]
sources:
  - id: face-tracker
    title: "host/face_tracker.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/face_tracker.py"
  - id: test-face-tracker
    title: "host/test_face_tracker.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/test_face_tracker.py"
  - id: mcp-server
    title: "mcp/stackchan_server.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/mcp/stackchan_server.py"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
---

# Job

`host/face_tracker.py` keeps the robot's head pointed at a face while it runs. It grabs frames from `/camera`, detects faces with the same MediaPipe BlazeFace model as the finder, reads the current servo position from `/status`, and nudges the servos with `/servo`. It prints periodic log lines (on moves, settles, searches and errors) and stops on Ctrl+C, setting the expression back to `neutral`.[^face-tracker]

Unlike `find_face.py` it has no identity check and no one-shot exit: it is a long-running loop that can be started and stopped by the MCP server.[^face-tracker][^mcp-server]

# Modes

Two parameter sets control pacing, gain, dead zone and speed:[^face-tracker]

| Parameter | Lazy (default) | Active (`--active`) |
|---|---|---|
| Proportional gain `kp` | 0.6 | 0.8 |
| Dead zone | 60 px | 25 px |
| Servo speed | 150 | 300 |
| Check interval | 3.0 s | 0.3 s |
| Settled interval | 10.0 s | 0.3 s |
| Search after N misses | 10 | 8 |
| Search servo speed | 200 | 400 |
| Pause per search position | 1.0 s | 0.6 s |

The README describes the trade-off: lazy mode checks every few seconds and moves only on large displacement, while active mode follows tightly but is noisy.[^readme-en]

# Loop behavior

Each iteration sleeps for the mode's interval minus the work already done, so the configured rate is a ceiling rather than an exact period.[^face-tracker] When a face is detected, the tracker computes the offset between the face-box center and the frame center, and when either axis exceeds the dead zone it moves by `sign × kp × offset` from the current angles (default signs are negative, i.e. inverted) and clamps to the API's yaw and pitch ranges.[^face-tracker] Inside the dead zone it marks the tracker "settled" and logs that transition, then uses the longer settled interval if one is configured.[^face-tracker]

A detection is accepted when the score is at least 0.5 and the box is no larger than 160 px on either side; unlike the finder there is no minimum size filter, so a small distant face is still accepted.[^face-tracker] The test file pins both the accepted medium-confidence case and the rejected oversized "curtain" case.[^test-face-tracker]

# Losing and finding the face

After `search_after` consecutive missed frames the tracker enters a search: it sets `doubt`, walks the eight preset `(yaw, pitch)` positions, captures a single frame at each (no double confirmation), and on success sets `happy` and returns the detection to the normal loop. If the whole scan fails it sets `sleepy`, returns `None`, and the caller waits 5 s in lazy mode or 2 s in active mode before trying again.[^face-tracker]

While a face is present the tracker sets `happy` if it had been missing for more than three frames, so the expression recovers after a brief occlusion.[^face-tracker]

# Interface

`face_tracker.py` accepts:[^face-tracker]

- `--host` — default `$STACKCHAN_HOST` or `192.168.0.162`.
- `--active` — select the active parameter set.
- `--flip-yaw`, `--flip-pitch` — invert the default negative control sign per axis.

On macOS it uses `CurlSession`; elsewhere `requests`. The detector model is downloaded to `/tmp/blaze_face_short_range.tflite` on first use.[^face-tracker] The process handles `SIGINT` by clearing a `running` flag, closes the detector, sets `neutral`, and exits normally.[^face-tracker]

# How the MCP server uses it

The MCP server starts the tracker as a background process with `--host`, `--active` (default true), `--flip-yaw` (default true, unlike the CLI) and optionally `--flip-pitch`, writes its PID to a file, and redirects stdout/stderr to log files under its temp directory. `stackchan_look_at_me` starts the same command with a timeout, watches the log for motion markers, stops the process once it has settled, and returns the log tail; `stackchan_stop_face_tracking` kills the PID.[^mcp-server]

This means the MCP path flips yaw by default while the raw CLI does not; a direction that looks wrong through one entry point may be correct through the other.[^face-tracker][^mcp-server]

# Pitfalls

- The default control signs are negative on both axes; use `--flip-yaw` / `--flip-pitch` to change them.[^face-tracker]
- Search uses one frame per position, so a transient false positive can pull the head to a wrong position.[^face-tracker]
- The tracker assumes `/status` returns numeric `yaw` and `pitch` and `/servo` clamps silently; a firmware change to those fields breaks the loop.[^face-tracker]
- Log parsing by the MCP server depends on literal strings such as `servo->`, `] settled` and `[search] found face`; changing the tracker's log format breaks `stackchan_look_at_me`.[^mcp-server]

For the one-shot finder see [face detection](face-detection.md); the MCP wrapper that starts and stops this tracker is described on the [MCP server](mcp-server.md) page.

[^face-tracker]: host/face_tracker.py at 5a19488
[^test-face-tracker]: host/test_face_tracker.py at 5a19488
[^mcp-server]: mcp/stackchan_server.py at 5a19488
[^readme-en]: README_EN.md at 5a19488
