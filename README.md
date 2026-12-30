# Horizun PBI MCP: an MCP server that lets an AI agent build and fix Power BI reports

**Horizun PBI MCP** is an open-source Model Context Protocol (MCP) server for **Microsoft Power BI Desktop** and `.pbip` projects. It lets an AI agent in Claude, ChatGPT or Codex run DAX, edit the semantic model, write report pages and audit a report on your own Windows PC, and it re-reads every change to check it landed. Made by Horizun Group (Miami, USA). Free under Apache-2.0.

![Horizun PBI MCP connects Claude, ChatGPT or Codex to Power BI Desktop and to .pbip project files](https://raw.githubusercontent.com/HorizunGroup/horizun-pbi-mcp/main/docs/assets/como-funciona.png)

**v2.2.1** · 140 tools · Windows 10 and 11 · Claude Desktop, Claude Code, ChatGPT Desktop and Codex · December 2026

**[Download](https://github.com/HorizunGroup/horizun-pbi-mcp/releases/latest)** · [What it is and what it does not do](docs/POWER_BI_MCP.md) · [Tutorial](docs/TUTORIAL.md) · [Pro edition](https://horizunhub.com/en/apps/horizun-pbi-mcp-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp)

## What you can ask an AI agent to do in Power BI

- *Create a year-over-year sales growth measure, format it as a percentage and validate it.*
- *This measure returns blank for December. Find out why.*
- *Build a page with KPI cards, a monthly trend and a table by region, then check the layout.*
- *Visuals broke after a column rename. Find them and propose a mapping to fix them.*
- *Audit this PBIP project and explain the highest-risk issues before changing anything.*
- *Convert this .pbix to a .pbip project, document every measure and export it to Excel.*

## Install Horizun PBI MCP

No repository clone, DLL download or JSON editing is required. You need Windows 10 or 11, Power BI Desktop (free; this project does not install it) and one MCP client. The free tiers of ChatGPT Desktop and Claude Desktop work; no API key.

1. Install the plugin for your client (below).
2. Restart the client. The first start sets up the runtime (a few minutes, no admin rights). Ask *"Is the Power BI MCP ready?"*: the assistant calls `pbi_install_status`. When it says `ready`, restart once more.
3. Confirm the 140 `pbi_*` tools appear, then open a report in Power BI Desktop and ask: *"List the Power BI models that are open and connect to the first one."*

### Claude Desktop

Download the `.mcpb` from the [latest release](https://github.com/HorizunGroup/horizun-pbi-mcp/releases/latest) and double-click it. Claude Desktop says it is **not verified by Anthropic**, as for any extension installed outside its directory, and lets you continue.

### ChatGPT Desktop

Run the verified one-paste installer from [`docs/INSTALL.md`](docs/INSTALL.md), restart ChatGPT Desktop, then open **Plugins → Personal** and install **Horizun PBI MCP**.

### Claude Code

Needs Python 3.10 or newer (`winget install -e --id Python.Python.3.12 --scope user`).

```powershell
claude plugin marketplace add HorizunGroup/horizun-pbi-mcp
claude plugin install horizun-pbi-mcp@horizun
```

### Codex

Needs Python 3.10 or newer. Then open `/plugins`, pick the **Horizun** marketplace and install `horizun-pbi-mcp`.

```powershell
codex plugin marketplace add HorizunGroup/horizun-pbi-mcp
```

## What it provides: 140 Power BI tools by area

| Area | Capabilities |
|---|---|
| Live model | Discover Desktop sessions, run DAX, inspect metadata, refresh, and manage measures through TOM |
| Semantic model | Read and edit TMDL tables, columns, measures, relationships and calculation groups; list roles |
| Report authoring | Create pages and visuals, clone templates, arrange layouts, apply themes, bookmarks and interactions |
| Conversion | Convert `.pbix` to `.pbip`, migrate supported structures and validate the result |
| Quality | Audit models and reports, document schemas, detect broken references and normalize report structures |
| Delivery | Export verified PDF, Excel and HTML artifacts; ingest SharePoint data read-only |

The [tool catalog](docs/TOOL_CATALOG.md) lists every tool with its risk classification.

[![CI](https://github.com/HorizunGroup/horizun-pbi-mcp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/HorizunGroup/horizun-pbi-mcp/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/horizun-pbi-mcp?cacheSeconds=3600)](https://pypi.org/project/horizun-pbi-mcp/)
[![Python](https://img.shields.io/pypi/pyversions/horizun-pbi-mcp?cacheSeconds=3600)](https://pypi.org/project/horizun-pbi-mcp/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![HorizunGroup/horizun-pbi-mcp MCP server](https://glama.ai/mcp/servers/HorizunGroup/horizun-pbi-mcp/badges/score.svg)](https://glama.ai/mcp/servers/HorizunGroup/horizun-pbi-mcp)

## Compatibility and requirements

As of December 2026:

| | |
|---|---|
| Operating system | Windows 10 or 11 |
| Power BI | Power BI Desktop, and `.pbip` projects with PBIR enabled. Without Desktop only the `.pbip` tools work |
| AI clients | Claude Desktop, Claude Code, ChatGPT Desktop and Codex; other stdio MCP clients can register the server |
| Python | 3.10 or newer. The ChatGPT installer and the Claude Desktop `.mcpb` provide it |
| Small local models | `HORIZUN_PBI_MCP_PROFILE=local`: 22 core tools, short replies ([local profile](docs/TOOL_CATALOG.md#local-profile)) |

## Security and privacy

- **It runs on your PC.** The server is a local process under your Windows user. It talks to Power BI Desktop on `localhost`, needs no account and sends no telemetry.
- **Writes are backed up and re-read.** Files change only inside the active project folder, destructive tools require `confirm=true`, and DAX runs read-only.
- **No stored credentials.** The two optional SharePoint tools read their app credentials from environment variables and only download.

Tool results go to the AI client you connected, under its terms. Every network call and folder it writes: [data and network](docs/DATA_AND_NETWORK.md) · [security model](docs/SECURITY.md) · [recovery guide](docs/RECOVERY.md).

## Known limits

- Power BI does not expose pages or visuals through its live local endpoint, so those are edited in PBIR files while Desktop is safely closed.
- `mode="both"` is disabled for dual live/disk writes: Desktop being open and a PBIP project being safe to edit are mutually exclusive states.
- Three PBIR schemas are not published by Microsoft; affected writes fail closed.

## Community and Pro editions

This repository is the Community edition: free, open source, Apache-2.0, with the 140 tools above. [Horizun Power BI MCP Pro](https://horizunhub.com/en/apps/horizun-pbi-mcp-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp) is the paid edition: it adds 63 tools for renames that break nothing, security roles, Power Query, model size and reports with buttons and filters. It installs with [Horizun Suite](https://horizunhub.com/en/apps/horizun-suite/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp) and included in the [Horizun Pro plan](https://horizunhub.com/en/pricing/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp).

## Power BI next to Revit, Navisworks, Civil 3D and MS Project

Horizun makes one MCP server per application. They exchange files in a defined format that the agent carries from one to the next: model rows from [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp), tasks and earned value from [Horizun MS Project MCP](https://github.com/HorizunGroup/horizun-msproject-mcp) and issues from [NavisCoord](https://horizunhub.com/en/apps/naviscoord-pro/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp) are laid out for Power BI. Which connections are tested live: [Horizun ecosystem](https://horizunhub.com/en/ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp).

## Courses

Horizun Academy teaches this MCP in Spanish: [Opera agentes en Power BI](https://horizunhub.com/academia/power-bi-con-ia/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp), with a verifiable certificate. Free with an account: level 1 of [Opera agentes de IA desde cero](https://horizunhub.com/academia/agentes-ia-desde-cero/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp).

## FAQ

### What is a Power BI MCP server?

A Power BI MCP server is a program that connects an AI assistant to Power BI through the Model Context Protocol (MCP), the open standard AI clients use to call tools. With one installed, the assistant works on your model and report instead of only answering questions about DAX. Horizun PBI MCP is one, for Power BI Desktop and `.pbip` projects on Windows.

### Can Claude or ChatGPT build a Power BI report?

Yes, with an MCP server between them and Power BI. With Horizun PBI MCP, Claude or ChatGPT create measures, tables and relationships, write report pages with cards, charts and tables in a `.pbip` project, apply a theme and check the layout. Pages are written to PBIR files with Desktop closed, then opened to verify the render.

### Can an AI write and debug DAX measures in my model?

Yes. The agent reads the tables, columns and relationships of the model open in Power BI Desktop, runs read-only DAX against it, creates or edits measures and validates them. Any DAX the server's classifier does not recognize as read-only is refused.

### Is Horizun PBI MCP free?

Yes. The Community edition in this repository is free and open source under the Apache-2.0 licence, with 140 tools as of December 2026. It works with the free tiers of Claude Desktop and ChatGPT Desktop and needs no API key; Power BI Desktop is free too. A paid Pro edition comes with the Horizun Pro plan.

### Does my Power BI data leave my computer?

Nothing goes to Horizun: the server is a local process with no telemetry that talks to Power BI Desktop on `localhost`. What a tool returns, such as query results or model metadata, goes to the AI client you connected and to its model provider, under that client's terms.

### Does it work with the Power BI Service or Microsoft Fabric?

No. Horizun PBI MCP works with Power BI Desktop and with `.pbip` project files on your PC. It does not publish reports, run refreshes in the Power BI Service or administer Fabric workspaces. You publish from Power BI Desktop as usual.

### Does it work with .pbix files?

Yes. A `.pbix` open in Power BI Desktop is a live model the agent queries with DAX and edits through TOM. To edit pages and visuals, the server converts the `.pbix` to a `.pbip` project and validates the result, because Power BI only exposes pages as project files.

### Who makes Horizun PBI MCP?

Horizun Group, a digital engineering firm for construction based in Miami, USA, operating since 2018. It also makes MCP servers for Autodesk Revit, Navisworks, Civil 3D and Microsoft Project, all at [horizunhub.com](https://horizunhub.com/en/?utm_source=github&utm_medium=readme&utm_campaign=horizun-pbi-mcp).

## Documentation

| Document | Purpose |
|---|---|
| [Power BI MCP overview](docs/POWER_BI_MCP.md) | Use cases, boundaries, safety and first workflow |
| [Installation](docs/INSTALL.md) | Setup, repair, offline installation and client registration |
| [Tutorial](docs/TUTORIAL.md) | First connection through report authoring |
| [Tool catalog](docs/TOOL_CATALOG.md) | All tools, grouped by capability and risk |
| [Data and network](docs/DATA_AND_NETWORK.md) | What leaves the PC, what it may change, credentials |
| [Security](docs/SECURITY.md) | Threat model and operational guarantees |
| [Architecture](docs/ARCHITECTURE.md) | Components, boundaries and invariants |
| [Validation](docs/VALIDATION.md) | TMDL/PBIR validation layers; Node.js 20+ only for the optional Microsoft validator |
| [Migration guide](docs/MIGRACION_1x_A_2.0.md) | Breaking changes from 1.x to 2.0 |
| [Contributing](CONTRIBUTING.md) | Development checkout, tests and pull-request requirements |

Try it on [Glama](https://glama.ai/mcp/servers/HorizunGroup/horizun-pbi-mcp) with [MCP Inspector](https://glama.ai/mcp/inspector). Report vulnerabilities privately: [SECURITY.md](SECURITY.md).

## License and trademarks

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Microsoft, Power BI and Microsoft Fabric are trademarks of the Microsoft group of companies. Horizun PBI MCP is not affiliated with or endorsed by Microsoft.

MCP Registry name:

```
mcp-name: io.github.HorizunGroup/horizun-pbi-mcp
```
