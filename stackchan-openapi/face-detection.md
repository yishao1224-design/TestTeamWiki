---
type: Module
title: "Face detection and registration"
description: "host/find_face.py scans for a face, optionally verifies identity, and centers it; host/register_face.py builds the embedding file."
status: draft
created: 2026-12-09
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
tags: [host, vision]
sources:
  - id: find-face
    title: "host/find_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/find_face.py"
  - id: register-face
    title: "host/register_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/register_face.py"
  - id: curl-session
    title: "host/curl_session.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/curl_session.py"
  - id: test-find-face
    title: "host/test_find_face.py"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/host/test_find_face.py"
  - id: readme-en
    title: "README_EN.md (English)"
    resource: "https://github.com/yishao1224-design/stackchan-openapi/blob/5a194883b318895b3f62769de1a312598a709cdf/README_EN.md"
---

# Job

`host/find_face.py` is a one-shot "look at me" command: it scans servo positions until it finds a face, optionally checks that the face belongs to a registered person, centers the face, prints a JSON result and exits. Exit code 0 means found, 1 means not found.[^find-face] `host/register_face.py` is the offline companion that turns one or more photos into the embedding file the finder compares against.[^register-face]

# Key files and dependencies

| File | Role |
|---|---|
| `host/find_face.py` | Detection, optional identity check, centering, JSON output[^find-face] |
| `host/register_face.py` | Photo → normalized average embedding → `.pkl`[^register-face] |
| `host/curl_session.py` | macOS HTTP workaround used by the finder[^curl-session] |
| `host/test_find_face.py` | Unit tests for the detection-size policy[^test-find-face] |

Detection uses MediaPipe's BlazeFace short-range task through `mediapipe.tasks.python.vision`; identity uses InsightFace `buffalo_l` on the CPU. The finder also imports OpenCV, NumPy and ONNX Runtime, and downloads the detector model to `/tmp/blaze_face_short_range.tflite` on first use.[^find-face] The README lists the same dependency split: `opencv-python mediapipe numpy` required, `insightface onnxruntime` optional.[^readme-en]

# Interface

`find_face.py` accepts:[^find-face]

- `--host` — StackChan address; default `$STACKCHAN_HOST` or `192.168.0.162`.
- `--face-db` — optional `.pkl` embedding for identity verification.
- `--save-photo` — save the frame when a face is found.
- `--check-current-first` — check the current camera view before scanning; false by default.

The result printed to the real stdout is JSON. On success it contains `found: true`, `search` (whether the scan phase found it), optionally `position`, `confidence`, `centered`, and `similarity` when a face database was loaded; on failure it prints `{"found": false}`.[^find-face]

The finder deliberately redirects file descriptors 1 and 2 to `/dev/null` before importing the ML libraries, keeps duplicates of the originals, and writes its JSON result through `os.write` to the saved descriptor; this keeps library chatter out of the command's output.[^find-face]

# Detection and search flow

1. Ensure the detector model exists, and load the face database if one was given.[^find-face]
2. Create a MediaPipe `FaceDetector` with a minimum confidence of 0.5.[^find-face]
3. If `--check-current-first` was passed, try the current view. Otherwise skip straight to scanning, so the robot visibly looks around before it finds someone.[^find-face]
4. Move through twelve preset `(yaw, pitch)` positions with speed 400, waiting 0.6 s per position. The positions cover center, left/right at several pitches, and low/high pitch.[^find-face]
5. At each view, capture two frames 0.3 s apart; both must contain an accepted detection. This double confirmation avoids false positives.[^find-face]
6. On success set `happy`, center the face, optionally save a photo, close the detector, and print the result. On exhaustion set `sleepy`, return to `(0, 200)` and exit 1.[^find-face]

A detection is accepted only when its score is at least 0.5 and its box is between 60 and 160 pixels in both width and height; the largest detection is chosen before the size filter.[^find-face] The test file pins the oversized-box rule with two "curtain" false-positive cases.[^test-find-face]

# Identity verification

If `--face-db` points at an existing pickle, the finder loads `data["embedding"]`, builds an InsightFace `FaceAnalysis(name="buffalo_l", providers=["CPUExecutionProvider"])`, and prepares it at 320×320.[^find-face] For each candidate frame it takes the largest detected face and compares the normalized embeddings by dot product; a similarity of at least 0.5 passes.[^find-face] If the DB path does not exist, identity checking is silently skipped rather than failing.[^find-face]

`register_face.py` reads each photo, takes the largest face per photo, collects the normalized embeddings, averages them, re-normalizes the average, and pickles `{"embedding": <vector>}`. Photos that cannot be read or contain no face are skipped; if no embedding remains it exits 1.[^register-face]

# Centering

Centering is a proportional controller, not a closed-form solve: for up to 15 iterations it reads the current angles from `/status`, computes the face center's offset from the 320×240 frame center, and moves by `1.5 × offset` on yaw and the opposite on pitch, with a 30-pixel dead zone. Five consecutive missed frames or exceptions abort centering; the caller treats that as `centered: false` and still reports the find as successful.[^find-face]

# HTTP access and macOS

On macOS the finder imports `CurlSession`, a drop-in object with `.get()` and `.json()` that shells out to `/usr/bin/curl`, because Python's socket layer can hit `Errno 65` when connecting to LAN devices under the local-network privacy permission. On other platforms it uses `requests.Session`.[^curl-session][^find-face] Every call the finder makes is a plain GET to `/camera`, `/servo`, `/status` or `/face`.[^find-face]

# Pitfalls

- The README describes "check current position" as the first step, but the CLI default is to scan first; current-view checking is opt-in with `--check-current-first`.[^readme-en][^find-face]
- The model path is `/tmp/...` on every platform, which is not a normal Windows location even though the MCP server targets Windows.[^find-face]
- The face database lookup only checks existence; a corrupt pickle or a missing InsightFace install raises during load.[^find-face]
- A successful find with `centered: false` still exits 0, so callers must inspect the JSON, not just the exit code.[^find-face]

The continuous version of this loop is [face tracking](face-tracking.md); the endpoints both tools call are on the [HTTP API](http-api.md) page.

[^find-face]: host/find_face.py at 5a19488
[^register-face]: host/register_face.py at 5a19488
[^curl-session]: host/curl_session.py at 5a19488
[^test-find-face]: host/test_find_face.py at 5a19488
[^readme-en]: README_EN.md at 5a19488
