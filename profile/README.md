<div align="center">

<img src="https://avatars.githubusercontent.com/u/168100701?v=4" alt="SourceBox LLC" width="120" height="120">

# SourceBox LLC

### Open source software for local-first search, 3D printing automation, and private surveillance.

</div>

---

<!-- ────────────────────────────────────────────────────────────────────────── -->

## 🔭 Projects

### 🛡️ Sentinel — Private Security Camera System

A distributed camera surveillance platform with AI-driven incident management. Cloud-hosted, privacy-first, open source.

| Repo | Description | Tech |
|------|-------------|------|
| **[Sentinel-Command](https://github.com/SourceBox-LLC/Sentinel-Command)** | The hosted dashboard, API, and live-video hub | Python · FastAPI · React 19 |
| **[Sentinel-CameraNode](https://github.com/SourceBox-LLC/Sentinel-CameraNode)** | The camera daemon you install on your own hardware | Rust · FFmpeg · HLS |
| **[Sentinel-HomeAssistant](https://github.com/SourceBox-LLC/Sentinel-HomeAssistant)** | Bring your Sentinel cameras into Home Assistant | Python · HACS |

> **Live app:** [opensentry-command.fly.dev](https://opensentry-command.fly.dev) — sign up free, pair a CameraNode, watch your cameras from anywhere.

<!-- ────────────────────────────────────────────────────────────────────────── -->

### 🔍 SearchBox — Local Document Search Engine

Find anything on your computer — instantly, and completely private. Nothing leaves your machine.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⭐ Key Features</h3>
      <ul>
        <li>Searches <em>inside</em> files — PDFs, Word docs, spreadsheets, images</li>
        <li>Typo-tolerant full-text search powered by Meilisearch</li>
        <li>Encrypted vault for sensitive documents (AES-256-GCM)</li>
        <li>Optional AI summaries via local Ollama — still 100% on your machine</li>
        <li>Runs on localhost only — no cloud, no tracking, no account</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📋 Details</h3>
      <ul>
        <li><strong>Repo:</strong> <a href="https://github.com/SourceBox-LLC/SearchBox">SourceBox-LLC/SearchBox</a></li>
        <li><strong>Website:</strong> <a href="https://mysearchbox.org">mysearchbox.org</a></li>
        <li><strong>Language:</strong> Rust (Axum backend + embedded frontend)</li>
        <li><strong>License:</strong> AGPL-3.0</li>
        <li><strong>Download:</strong> Windows MSI (x86_64 + ARM64)</li>
      </ul>
    </td>
  </tr>
</table>

<!-- ────────────────────────────────────────────────────────────────────────── -->

### 🖨️ PrintMCP — 3D Printing Pipeline MCP Server

From "I want a coffee cup" to a finished 3D print — driven by your AI agent.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⭐ Key Features</h3>
      <ul>
        <li>One MCP server, the whole pipeline: search → download → slice → print</li>
        <li>Source from Thingiverse with license awareness</li>
        <li>Slice with real CuraEngine — true print time & filament estimates</li>
        <li>Print via OctoPrint with safety-by-default (dry runs until <code>confirm=true</code>)</li>
        <li>Works with Claude Desktop, Cursor, Windsurf & any MCP client</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📋 Details</h3>
      <ul>
        <li><strong>Repo:</strong> <a href="https://github.com/SourceBox-LLC/PrintMCP">SourceBox-LLC/PrintMCP</a></li>
        <li><strong>Website:</strong> <a href="https://printmcp.org">printmcp.org</a></li>
        <li><strong>Language:</strong> Python 3.10+ (FastMCP)</li>
        <li><strong>License:</strong> Apache-2.0</li>
        <li><strong>Install:</strong> <code>uv tool install printmcp</code></li>
      </ul>
    </td>
  </tr>
</table>

<!-- ────────────────────────────────────────────────────────────────────────── -->

## 🧭 What is SourceBox?

SourceBox LLC builds open source software with a simple principle: **your data stays yours.** Whether it's your documents, your security camera footage, or your 3D printer — we build tools that respect your privacy and give you control.

- **Local-first** — software that works on your own machine, not someone else's cloud
- **Open source** — every claim about privacy and security is auditable in the code
- **AI-native** — MCP servers and AI agents that augment, not replace, human judgment

<div align="center">

## 📊 By the Numbers

| | |
|---|---|
| **Open Source Repos** | 5 |
| **Languages** | Python · Rust · JavaScript |
| **Live Deployments** | 1 (Sentinel on Fly.io) |
| **MCP Tools** | 36 (23 Sentinel + 13 PrintMCP) |
| **Licenses** | AGPL-3.0 · GPL-3.0 · Apache-2.0 |

</div>

<!-- ────────────────────────────────────────────────────────────────────────── -->

<div align="center">

### 🔗 Connect

[🌐 mysearchbox.org](https://mysearchbox.org) · [🖨️ printmcp.org](https://printmcp.org) · [🛡️ opensentry-command.fly.dev](https://opensentry-command.fly.dev)

</div>

<div align="center">

<sub>© 2026 SourceBox LLC · Built with privacy as a feature, not a setting.</sub>

</div>