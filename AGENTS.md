<!--
SPDX-FileCopyrightText: 2026 Peter Lemenkov <lemenkov@gmail.com>
SPDX-License-Identifier: Apache-2.0
-->

# AGENTS.md — mcp-bodhi

Guidance for AI agents and contributors working in this repository.

## What this is

`mcp-bodhi` is a [Model Context Protocol](https://modelcontextprotocol.io/)
server that exposes **Fedora [Bodhi](https://bodhi.fedoraproject.org/)** (the
Fedora update system) as MCP tools, so an assistant can look up package updates,
releases and comments. It is a **read-only** client of the public Bodhi API — it
never submits or edits updates.

## Layout

```
src/mcp_bodhi/
  __init__.py
  client.py    # BodhiClient: async httpx wrapper over the Bodhi REST API
  server.py    # FastMCP server, tool definitions, and main() entry point
mcp-bodhi.service  # hardened systemd unit (reference deployment)
```

- `client.py` — `BodhiClient(base_url="https://bodhi.fedoraproject.org")` with
  async methods `get_updates`, `get_update`, `get_releases`, `get_comments`.
- `server.py` — builds `FastMCP("Bodhi MCP Server")` and registers the tools
  below; `main()` parses `--bodhi-server`, `--host` (default `127.0.0.1`) and
  `--port` (default `8801`), then serves over the `http` transport.

## Tools (all read-only)

Every tool is annotated `readOnlyHint: True`, `openWorldHint: True`, `tags={"read"}`:

- `list_updates` — list Bodhi updates (filterable).
- `get_update` — details for one update by id.
- `list_releases` — list Fedora releases known to Bodhi.
- `get_comments` — comments on an update.

Keep new tools read-only unless there is a deliberate decision (and auth design)
to add write access — see *Security posture* below.

## Dependencies & runtime

- Python **>= 3.11**.
- Runtime: `fastmcp >= 3.0.0`, `httpx >= 0.27.0` — both available as Fedora RPMs
  (`python3-fastmcp`, `python3-httpx`); do not vendor them.
- No network access is needed to build or lint; the server itself talks to
  `bodhi.fedoraproject.org` at runtime.

## Running

```console
$ mcp-bodhi --bodhi-server https://bodhi.fedoraproject.org --host 127.0.0.1 --port 8801
```

(`mcp-bodhi` is the console entry point `mcp_bodhi.server:main`.) The
`mcp-bodhi.service` unit runs it under `systemd` with `DynamicUser=yes` and full
hardening (`ProtectSystem=strict`, `SystemCallFilter=@system-service`,
`MemoryDenyWriteExecute`, `RestrictAddressFamilies`). Preserve that hardening
when editing the unit.

## Conventions

- **Licensing:** [REUSE](https://reuse.software/)-compliant. Every file carries
  an SPDX header declaring `Apache-2.0`; add one to any new file or CI will
  fail. License texts live in `LICENSES/`.
- **Lint/format:** [Ruff](https://docs.astral.sh/ruff/). Run `ruff check .` and
  `ruff format .` before committing; CI (`.github/workflows/lint.yml`) enforces it.
- **CI:** `reuse.yml` (license compliance) and `lint.yml` (Ruff) must pass.
  Dependencies are watched by Dependabot.
- **Commits:** sign off (`git commit -s`). Disclose AI authorship with a
  `Co-Authored-By:` trailer naming the actual model. Keep commits focused.
- **Versioning:** [SemVer](https://semver.org/) in `pyproject.toml`; tag releases
  `vMAJOR.MINOR.PATCH`.

## Packaging

This server is packaged as an RPM (initially in Copr, with the intent to submit
to Fedora proper) so it installs via `dnf` with all dependencies as system
packages rather than from a checkout or virtualenv. When packaged, the service
runs the installed console script (`/usr/bin/mcp-bodhi`) rather than a module
from a source tree.

## Security posture

The read-only design is deliberate: it keeps the server safe to expose broadly
and is a prerequisite for ever hosting it on shared infrastructure. Any future
write capability must come with real authentication/authorization (per-caller
identity, not a single shared credential) and audit logging — do not add
write tools casually.
