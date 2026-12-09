---
type: Schema
title: "stackchan-openapi — Schema & Conventions"
description: Conventions for this OKF bundle — page types, folders, tags and team rules, layered on the OKF v0.3 spec.
status: draft
updated: 2026-12-09
generated: { by: "dsh/agent", at: "2026-12-09T07:06:38Z" }
wiki_name: "stackchan-openapi"
---

# stackchan-openapi — Schema & Conventions

Pages follow [OKF v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
as the official `okf-generate` skill writes them. This file adds what is
particular to this bundle: its domain, page types, folders, tags and team rules.

# Domain

This knowledge base documents **stackchan-openapi**, a project that turns a
M5Stack StackChan robot (CoreS3 / ESP32-S3) into a WiFi-controlled device: a
firmware sketch exposes the robot's camera, servos, display, speaker,
microphone and touch sensors over a plain HTTP API, while host-side Python
commands do all AI/ML work (face detection and identity, face tracking,
text-to-speech, speech-to-text) and a local MCP server wraps the API for an
agent. It is written for team members who flash, run or extend the robot, and
it draws only on the repository's own code and documentation at commit
`5a194883b318895b3f62769de1a312598a709cdf`: the two READMEs, `AGENTS.md`, the
firmware sketch and its config template, the `host/` scripts, and the `mcp/`
server and its README.

# Type registry

| type | meaning |
|------|---------|
| `Overview` | Project orientation: purpose, users, main flows |
| `Architecture` | Components, how they talk, where data lives |
| `Module` | A main code module or service and its job, files, interfaces, dependencies |
| `API` | An interface a component exposes (the HTTP API, MCP tools) |
| `Data Model` | The important entities, their fields and lifetimes |
| `Playbook` | How to build, run, test and deploy |
| `Conventions` | Team conventions, pitfalls and open questions |
| `Schema` | This file only |

A page's type is its `type` field; folders do not encode it. Add a type here
before its first use (`okf.js lint` warns about an unlisted one).

# Folders

Pages live at the bundle root until the bundle grows. Then they move into
topic folders: for a code project, one per main module or area, not one per
type. Only the folders listed here may hold pages, besides `archive/` (retired
pages); `sources/` holds no pages, only files handed over as-is. Adding a folder is a
change to this file, which a person reviews. Move pages with
`node scripts/okf.js move <page> <folder>/`, which repoints every link, then
run `index`: each folder gets its own `index.md`.

*(none yet: every page is at the bundle root)*

<!-- one line per folder, e.g.
- `payments/` — taking and refunding payments
-->

# Team rules

- **Drafts first.** A page an agent writes or changes is `status: draft`,
  with `generated: { by: "<tool>/<model>", at: "<RFC 3339 date-time>" }`.
- **Reviews are people.** A `verified` entry by `human:<id>` is written by
  the Team Wiki page's *Mark reviewed*, or by an agent only when that person
  confirmed the content and gave their id. A review counts only while it is
  not older than `generated.at`.
- **Review cycle.** A reviewed page carries `stale_after` (Mark reviewed sets
  it); a stable page to re-check sooner carries the `needs-review` tag.
- **Retire, don't delete.** Set `status: deprecated` with `superseded_by`, or
  explain why in a `## Deprecation` section. Archived pages are deprecated
  pages under `archive/`.
- **Cite sources by URL; keep no captures.** A page lists what it rests on in
  `sources`, each by its URL (a repository file pinned to a commit). No source
  is copied into the bundle as Markdown: `okf.js lint` fails on a
  `type: Source` page or any Markdown under `sources/`. Only a file a person
  hands over (a workbook, PDF, deck) is kept as-is under `sources/`, named
  `YYYY-MM-DD-<slug>.<ext>` and never edited; a file over 50 MB stays at its
  own home and is cited by URL.
- **Cite each claim** with a footnote whose label is a `sources[].id`
  (`…excludes tax.[^refund-policy]`). Pin a repository file a page rests on
  with `blob:` (`node scripts/okf.js drift --hash <file>`) so drift is caught.
- **Link** related pages with ordinary relative Markdown links; a stable page
  links at least two.
- **Folders come from this file.** Put a page at the root or in a folder
  listed under *Folders*. Past about 20 pages at the root, propose topic
  folders (a change to this file) instead of making them up.
- **Log every change**: `node scripts/okf.js log "**Update**: [Page](page.md) — why"`.
  Then run `links`, `index` and `lint` and fix what lint reports.

# Tag taxonomy

- `unverified` — claims not yet checked against a second source
- `contested` — sources actively disagree
- `needs-review` — a stable page to re-check (contradiction found, source changed)
- `firmware` — the ESP32 sketch, its build and device-side behavior
- `host` — the standalone Python commands in `host/`
- `http-api` — the device's HTTP endpoints and their parameters
- `hardware` — the StackChan camera, servos, microphone, speaker, touch and IMU
- `vision` — face detection, identity verification and tracking
- `audio` — microphone capture, WAV handling and playback
- `speech` — text-to-speech and speech-to-text flows
- `mcp` — the local Model Context Protocol server
- `setup` — configuration, build, run and deploy steps
- `data-model` — entities, formats and state lifetimes
- `pitfalls` — traps, limitations and workarounds worth remembering
- `open-question` — unresolved or contradictory behavior a person should check
