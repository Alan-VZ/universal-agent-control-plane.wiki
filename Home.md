# Universal Agent Control Plane

The Universal Agent Control Plane (UACP) lets VS Code, GitHub Copilot, Claude Code,
and other compatible agents consume one canonical collection of instructions, Agent
Skills, prompts, tools, and optional shared state.

- **Project status:** Alpha
- **License:** MIT
- **Source:** [Alan-VZ/universal-agent-control-plane](https://github.com/Alan-VZ/universal-agent-control-plane)

## Why it exists

Agent hosts support different instruction files, skill directories, and tool transports.
Copying the same customization into every host and project creates drift. UACP keeps the
authored content in one registry and delivers it through each host's supported mechanism:

1. **Native user-scope installation** creates compatible instruction projections and live
   links to canonical skills.
2. **MCP delivery** exposes tools, prompts, resources, and namespaced state through the
   Model Context Protocol.

Project-level instructions remain additive, so each repository can specialize the global
defaults without duplicating them.

## Architecture

[![Universal Agent Control Plane architecture](https://raw.githubusercontent.com/Alan-VZ/universal-agent-control-plane/main/docs/universal-agent-control-plane.svg)](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/docs/universal-agent-control-plane.html)

The canonical registry feeds a resolver, allow-listed skill executor, native MCP server,
REST compatibility gateway, global installer, and governed local state. See the
[interactive architecture map](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/docs/universal-agent-control-plane.html)
and the [README architecture section](https://github.com/Alan-VZ/universal-agent-control-plane#architecture-map).

## Quick start on Windows

```powershell
git clone https://github.com/Alan-VZ/universal-agent-control-plane.git
Set-Location universal-agent-control-plane
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

Start the native stdio MCP server:

```powershell
.\.venv\Scripts\python.exe .\server.py
```

Or start Streamable HTTP MCP plus the REST compatibility gateway:

```powershell
.\.venv\Scripts\python.exe .\server.py --http
```

## Install once for every project

Preview the global installation:

```powershell
.\.venv\Scripts\uacp.exe install-global --dry-run
```

Install user-scope instructions, live skill links, and MCP configuration:

```powershell
.\.venv\Scripts\uacp.exe install-global
```

Check or reconcile the installation:

```powershell
.\.venv\Scripts\uacp.exe doctor
.\.venv\Scripts\uacp.exe sync-global
```

Remove only UACP-managed projections:

```powershell
.\.venv\Scripts\uacp.exe uninstall-global
```

The installer preserves unrelated user instructions, skill directories, and MCP servers.
It refuses to overwrite skill paths it does not manage.

## Canonical content

| Content | Repository location |
| --- | --- |
| Global instructions | [`registry/instructions/global.md`](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/registry/instructions/global.md) |
| Agent Skills | [`registry/skills/`](https://github.com/Alan-VZ/universal-agent-control-plane/tree/main/registry/skills) |
| Prompt templates | [`registry/prompts/`](https://github.com/Alan-VZ/universal-agent-control-plane/tree/main/registry/prompts) |
| Profiles and runners | [`registry/manifest.yaml`](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/registry/manifest.yaml) |

## MCP capabilities

The server exposes:

- resources for the registry manifest, effective instructions, and skill manifests
- the `review_code` prompt
- tools for registry validation, resolution, search, skill execution, orchestration, and
  namespaced state
- stdio and Streamable HTTP MCP transports
- REST compatibility routes for scripts and older integrations

MCP provides capabilities; it does not inject hidden instructions or override an agent
host's safety and approval controls.

## Project-specific overrides

Keep repository-specific rules in native project files such as:

- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`
- `AGENTS.md`
- `CLAUDE.md` and `.claude/rules/`
- project-local `.github/skills`, `.claude/skills`, or `.agents/skills`

Do not copy the global instruction set into every project.

## Contributing and security

- [Contributing guide](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/SECURITY.md)
- [Code of Conduct](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/CODE_OF_CONDUCT.md)
- [Changelog](https://github.com/Alan-VZ/universal-agent-control-plane/blob/main/CHANGELOG.md)
- [Issue tracker](https://github.com/Alan-VZ/universal-agent-control-plane/issues)

Do not expose the HTTP gateway beyond localhost without authentication, authorization,
TLS, origin validation, and appropriate network controls.
