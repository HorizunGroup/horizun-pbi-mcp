# Horizun PBI MCP: what leaves your PC, what it may change and where credentials live

Horizun PBI MCP is a local Model Context Protocol (MCP) server for Power BI Desktop and `.pbip` projects. It runs as a process on your own Windows PC, talks to Power BI Desktop on `localhost` and sends no telemetry. This page lists every network call it makes, the files it may write and how it treats credentials. Last updated: December 2026.

**Runs locally.** The server is a process on your PC, under your Windows user.
It talks to Power BI Desktop's engine on `localhost` and needs no account.
There is no telemetry: its logs go to stderr or local files, with DAX,
expressions and row data reduced to their size and secrets masked.

**What leaves the PC.**
- During setup or repair: the installer from this repository's GitHub release,
  Python packages from PyPI against a hash-locked requirements file, the
  Microsoft Analysis Services DLLs from NuGet and the PBIR JSON schemas from
  Microsoft. Each of these is pinned by version and checked by SHA-256 before
  use. If Python, Git or Node.js are missing, the installer gets them with
  winget, which applies its own checks.
- At run time, only the two optional SharePoint tools reach the network: Microsoft
  Graph and the Microsoft Entra sign-in endpoint. They download files; they never
  upload your content. A refresh makes Power BI Desktop itself query the report's
  data sources, as it does when you click Refresh.
- Whatever a tool returns goes to the AI client you connected, and from there to
  its model provider under that client's terms.

**What it may change.**
- Project files only inside the active project directory. Backups, recovery
  journals, exports and logs go to the server's own data folder
  (`%LOCALAPPDATA%\horizun-pbi-mcp` when installed).
- Every project write is backed up first and re-read afterwards. Project files
  are not written while Power BI Desktop may have the project open.
- Destructive tools require `confirm=true`. DAX runs read-only; anything the
  classifier does not recognize is refused.

**Credentials.** None are stored or passed as tool parameters. The SharePoint
tools read their app credentials from environment variables, and a generated
Power Query with a credential embedded in it is refused.

Details: [security model](SECURITY.md) and [recovery guide](RECOVERY.md).
Report vulnerabilities privately as described in [SECURITY.md](../SECURITY.md).
