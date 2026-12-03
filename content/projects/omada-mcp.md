---
title: "Omada RF MCP — AI-Assisted Wi-Fi RF Tuning"
description: "A Python MCP server that lets an AI assistant read and safely tune enterprise Wi-Fi RF settings"
draft: false
tags: ["Python", "MCP", "Omada", "Wifi", "Automation", "Linux"]
showToc: true
weight: 201
cover:
    image: "/projects/omada-mcp.png"
---

## Project Overview
**omada-rf-mcp** is a small Python **MCP (Model Context Protocol)** server that connects an AI assistant directly to a **TP-Link Omada** wireless controller, so RF work on a large Wi-Fi estate can be done in plain language instead of hundreds of clicks in a web UI.

The goal was practical rather than academic. On a campus network with several hundred access points, answering a question such as *"which APs sit on the same channel as their neighbours?"* meant opening each AP in the controller one at a time. This server turns that into a single request, and lets the same assistant apply the resulting change — while keeping a human in control of every write.

It is deliberately minimal: no agent framework and no abstraction layers, just one MCP server, a thin API client, and typed tools that map closely onto what the controller actually exposes.

---

## Architecture & Workflow

### MCP Client
- Any MCP-capable assistant (Claude Desktop or CLI)
- Receives natural-language intent from the operator
- Shows the exact payload of every change before it is written

### omada-rf-mcp Server
- Python, speaking **MCP over stdio**
- Exposes a set of typed, documented tools
- Credentials live only in a local `.env` file, never in the code or the conversation
- Every write defaults to `dry_run=True`

### Omada Open API Path
- **OAuth2 client-credentials** authentication against the controller
- Site, device, client and per-radio configuration
- Used for inventory, analysis and configuration changes

### Direct AP SSH Path
- Uses the controller's own **Site Device Account**
- Runs `cliclientd wltool scan` on the access point itself
- Provides a real over-the-air read, which the Open API does not expose

---

## The Two Data Paths

The most interesting design problem in this project was that **TP-Link's real RF scanning features are UI-only**. RF Scan, Interference Detection and AI WLAN Optimization all live in the controller's web interface, and I could not confirm that any of them is reachable through the Open API.

So the server deliberately offers two different kinds of truth:

| Path | What it gives you | Honest limitation |
| --- | --- | --- |
| **Open API** | What every AP is *configured* to do — channel, width, transmit power | Configuration, not measurement |
| **AP over SSH** | What the AP *hears* on the air right now | Output format is undocumented and varies by model and firmware |

`analyze_channel_plan` is a solid first pass built on the configuration view, and `rf_channel_scan` exists for when a genuine over-the-air read is required. The scan tool intentionally does **not** parse or interpret its output — the raw text is returned so the operator reads it themselves until they trust the format on their own hardware.

---

## Tools Exposed

**Through the Open API**

- `list_sites` — list controller sites
- `list_aps` — list APs on a site with their radio fields
- `get_ap_detail` — raw detail for a single AP by MAC
- `analyze_channel_plan` — 2.4 GHz / 5 GHz crowding report with a least-crowded channel suggestion
- `set_ap_radio` — change channel, transmit power or width on one AP
- `raw_request` — call any Omada Open API endpoint directly

**Through direct SSH to the AP**

- `test_ap_ssh` — connectivity check using the AP's local device account
- `ssh_run_command` — run an arbitrary command on an AP
- `rf_channel_scan` — perform a real channel scan, following TP-Link's own troubleshooting documentation

---

## Safety Model

Pointing a language model at the radios of a production network deserves more care than an ordinary automation script, so the safeguards are built into the tools rather than bolted on afterwards:

- **Writes are opt-in per call.** `set_ap_radio` runs with `dry_run=True` by default and returns the payload it *would* send, so the change can be reviewed before anything is applied.
- **Read-only by default.** Most of the tools cannot modify the network at all.
- **No interpretation of scan output.** Raw results are surfaced rather than summarised, so a parsing assumption can never silently become a configuration decision.
- **Credentials stay local.** Secrets are loaded from `.env`; only `env.example` is committed.
- **Pilot first.** The documentation is explicit that the API header format and the `wltool` syntax shift between firmware versions, and that both should be verified on a handful of APs before being trusted across an entire estate.

---

## Technologies Used
- **Python 3** — MCP server and API client
- **Model Context Protocol** — tool interface to the AI assistant
- **TP-Link Omada Open API** — OAuth2 client credentials over REST
- **SSH** — direct access to access points for live channel scans
- **Linux** — deployment host

---

## Use Case

Built for and used against a live university campus network of several hundred access points across more than thirty buildings. Typical sessions include auditing which APs share a channel with their neighbours, identifying access points that have dropped off the controller, reviewing transmit power across a building, and applying a reviewed channel or power change to a specific AP.

---

## What This Project Demonstrates
- Designing an MCP integration around a real vendor API, including its undocumented gaps
- Treating an AI assistant as an operator interface without surrendering control of production changes
- Combining two imperfect data sources — configuration state and live measurement — and being explicit about what each can and cannot tell you
- Practical wireless engineering: channel planning, transmit power, interference and co-channel overlap at campus scale
- Secure handling of controller and device credentials in a tool intended to be shared publicly
