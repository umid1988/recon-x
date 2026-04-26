# 🔍 Recon-X Dashboard

A minimal, browser-based dashboard for security researchers and penetration testers — aggregating 24 OSINT & recon tools in one place.

---
<img width="1439" height="747" alt="image" src="https://github.com/user-attachments/assets/b89ff620-7263-4d61-b9e0-9b45f28f2710" />

## Overview

PentSearch is a single-file HTML application that provides quick access to the most widely used pentesting search engines. No installation, no backend, no dependencies — just open and use.

---

## Features

- **24 tools** across 7 categories in one unified interface
- **Inline viewer** — load sites directly via embedded iframe
- **Category filtering** — filter by Threat Intelligence, Server, OSINT, Attack Surface, and more
- **Live search** — instantly find tools by name or category
- **Bulk open** — open all filtered tools in new tabs at once
- **URL copy** — one-click clipboard copy for any tool

---

## Tools Included

| Category | Tools |
|---|---|
| Threat Intelligence | BinaryEdge, GreyNoise, FOFA, ZoomEye, LeakIX, URLScan, SOCRadar, Pulsedive |
| Server | Shodan, Onyphe, Censys, IVRE |
| Attack Surface | Netlas, FullHunt, BinaryEdge |
| Codes Search | Grep.app, Searchcode, PublicWWW |
| OSINT | IntelX |
| WiFi Networks | WiGLE |
| Vulnerabilities | Vulners |
| Certificate Search | crt.sh |
| Email | Hunter.io |
| Dorks | Google |

---

## Usage

```bash
# Simply open in any modern browser
open pentest-dashboard.html
```

No server required. Works fully offline for the UI — individual tools require internet access.

> **Note:** Some sites block iframe embedding (X-Frame-Options). Use the **"Open in new tab"** button for those.

---

## Tech Stack

- Pure HTML / CSS / JavaScript
- Zero dependencies
- Single file (~6KB)

---

## Disclaimer

This tool is intended for **authorized security testing and research only**. Always obtain proper permission before conducting reconnaissance on any target.
