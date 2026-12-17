---
name: setup-mcp
description: >
  Set up a Deepgram MCP server for your AI coding tool. Offers three paths, each needing a
  Deepgram API key: the Deepgram CLI MCP proxy (dg mcp), the standalone deepgram-mcp package,
  and the hosted HTTP server at api.dx.deepgram.com/kapa/mcp with the key in a header. With no
  key, it points the agent at the documentation's llms.txt instead. Use whenever someone wants
  to install Deepgram's agentic tools, set up the MCP server, or connect their editor to Deepgram.
---

# Install a Deepgram MCP Server

You are setting up Deepgram MCP integration for the user. Follow these steps.

## Step 1: Pick a path

Three paths exist, and every one needs a Deepgram API key.

| Path | Server | Credentials | Install footprint |
|---|---|---|---|
| **A** | Deepgram CLI MCP proxy (`dg mcp`) | Deepgram API key **required** | Full CLI (`deepctl`) |
| **B** | Standalone `deepgram-mcp` | Deepgram API key **required** | One Python package |
| **C** | Hosted HTTP server (`api.dx.deepgram.com/kapa/mcp`) | Deepgram API key in a header | Nothing to install |

Decision rule:

- Default, or the user wants `dg listen` / `dg speak` / `dg init` too → **Path A**.
- The user has an API key but wants only the MCP server, no CLI → **Path B**.
- The user has an API key but cannot install anything, or the client only speaks HTTP → **Path C**.
- The user has no API key → no Deepgram MCP server answers without one. Follow "No API key" below.

Paths A and B are the same server: `dg mcp` wraps the `deepgram-mcp` package. Both proxy
Deepgram's developer API and fetch their tool list from Deepgram at runtime, so new tools
appear on reconnect without a package upgrade. As of this writing that list is a single
documentation and knowledge-source search tool (`search_deepgram_knowledge_sources`) — check
`tools/list` in the user's client for what is live rather than promising a tool set.

Path C is the hosted form of the same server and exposes the same tool, so install one path,
not several; adding two registers the same tool twice.

### No API key

The hosted documentation MCP at `https://developers.deepgram.com/_mcp/server` answers every
request with HTTP 404 and `{"error":"MCP requires Ask AI, which is disabled for this docs site"}`,
so do not configure it. With no key, `dg mcp` 0.5.0 still completes the MCP handshake, and the
client shows it connected, but every search returns `No API key is set`.

Until the user has a key, read the documentation directly. <https://developers.deepgram.com/llms.txt>
indexes every page, and appending `.md` to any `developers.deepgram.com` page URL returns it as
Markdown. The `docs` skill maps topics to pages. A key comes from signing up at
<https://console.deepgram.com>; then use Path A.

## Step 2: Detect the environment

Determine which AI coding tool the user is running. Check for:

- **Claude Code** — look for a `.claude/` directory in the project or user home
- **Cursor** — look for a `.cursor/` directory in the project root
- **Windsurf** — look for a `.windsurf/` directory in the project root

If multiple are detected, or none are detected, ask the user which tool they want to configure.

## Step 3: Ask about scope

Ask the user whether they want the MCP server configured:

- **For this project only** (recommended for team repos)
- **Globally** (available in all projects)

---

## Path A — Deepgram CLI MCP proxy (`dg mcp`)

### A1. Install the CLI

Check first: `dg --version` (or `deepctl --version`, or `where dg` on Windows). The package is
`deepctl` and installs three interchangeable binaries — `dg`, `deepctl`, and `deepgram`.

```sh
# macOS / Linux — Homebrew (also brings in ffmpeg and portaudio)
brew install deepgram/tap/deepgram

# macOS / Linux — install script
curl -fsSL https://deepgram.com/install.sh | sh

# pip / uv / pipx
pip install deepctl
uv tool install deepctl
pipx install deepctl
```

```powershell
# Windows — PowerShell
iwr https://deepgram.com/install.ps1 -useb | iex
```

To upgrade, use the installer that put it there: `pip install -U deepctl`,
`uv tool upgrade deepctl`, `pipx upgrade deepctl`, `brew upgrade deepgram`, or re-run the install
script. `dg update --check-only` reports whether a newer release exists; on a pip install, bare
`dg update` reports `installation_method: null` instead of upgrading.

The fully qualified Homebrew name matters: Homebrew 6 loads a third-party formula only after it
is trusted, and `brew install deepgram/tap/deepgram` trusts that one formula, where
`brew tap deepgram/tap && brew install deepgram` fails until a separate `brew trust` step. The
tap formula and PyPI both ship `deepctl` 0.5.0.

### A2. Authenticate — required

Upgrading to 0.4.0 from an earlier browser login (`dg login` without `--api-key`)? Run `dg login`
once more; 0.4.0 stores credentials with an expiry and does not carry the old session over.

`dg mcp` cannot search without credentials: 0.4.0 exits 1 before serving, and 0.5.0 connects
but fails every tool call. Do this before configuring any editor:

```sh
dg login                  # interactive; or dg login --api-key <KEY>
dg whoami                 # confirm: "authenticated": true
```

`DEEPGRAM_API_KEY` in the environment works instead of `dg login`. Get a key at
<https://console.deepgram.com>.

### A3. Configure the editor

#### Claude Code

```sh
# Project scope
claude mcp add deepgram --scope project dg mcp

# User/global scope
claude mcp add deepgram dg mcp
```

#### Cursor

Write or merge into the project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "deepgram": {
      "type": "stdio",
      "command": "dg",
      "args": ["mcp"]
    }
  }
}
```

#### Windsurf

Write or merge into the project's `.windsurf/mcp.json`, using the same object as Cursor above.

#### Without a permanent install

`uvx` and `pipx run` fetch `deepctl` on demand. Credentials still come from `dg login` or
`DEEPGRAM_API_KEY`:

```json
{
  "mcpServers": {
    "deepgram": {
      "command": "uvx",
      "args": ["deepctl", "mcp"]
    }
  }
}
```

#### Other tools

- **Transport:** stdio
- **Command:** `dg`
- **Args:** `["mcp"]`

`dg mcp` serves stdio only. On 0.5.0, `dg mcp --transport sse` exits with
`ERROR: dg mcp supports only the stdio transport, not sse. Nothing was started.`, so remove
`--transport` from older configs. A client that needs HTTP uses Path C.

---

## Path B — Standalone `deepgram-mcp`

The MCP server without the rest of the CLI. One package, one binary.

```sh
pip install deepgram-mcp
export DEEPGRAM_API_KEY=your_key_here
```

`deepgram-mcp` is a PyPI package. The npm package of the same name is unrelated third-party code
that also asks for `DEEPGRAM_API_KEY`, so do not run `npx deepgram-mcp`.

#### Claude Code

```sh
claude mcp add deepgram -- deepgram-mcp
```

#### Cursor / Windsurf

Write or merge into `.cursor/mcp.json` or the Windsurf MCP config:

```json
{
  "mcpServers": {
    "deepgram": {
      "command": "deepgram-mcp",
      "env": {
        "DEEPGRAM_API_KEY": "your_key_here"
      }
    }
  }
}
```

`--api-key` overrides the environment variable, and `--transport sse --port 8000` serves SSE.
Source: <https://github.com/deepgram/mcp>.

---

## Path C: Hosted HTTP server (API key in a header)

`https://api.dx.deepgram.com/kapa/mcp` is the hosted HTTP form of the Path A and B server, with
nothing to install. It rejects an unauthenticated request with HTTP 401 plus a
`WWW-Authenticate: Bearer resource_metadata=...` header, and accepts a Deepgram API key sent as
`Authorization: Token <KEY>` or `Authorization: Bearer <KEY>`; `initialize` then returns 200 from
`deepgram-mcp-relay`, and `tools/list` returns the same single `search_deepgram_knowledge_sources`
tool. Pass the key as a header, or the client falls back to OAuth.

#### Claude Code

```sh
claude mcp add deepgram-docs --transport http https://api.dx.deepgram.com/kapa/mcp \
  --header "Authorization: Token $DEEPGRAM_API_KEY"
```

#### OpenAI Codex

```sh
codex mcp add deepgram-docs --url https://api.dx.deepgram.com/kapa/mcp \
  --bearer-token-env-var DEEPGRAM_API_KEY
```

#### Other tools

- **Type:** HTTP
- **URL:** `https://api.dx.deepgram.com/kapa/mcp`
- **Header:** `Authorization: Token <KEY>`

Keep the key out of a committed project config file; prefer user scope or an environment
variable the client expands.

`https://deepgram.mcp.kapa.ai` also exists, but a Deepgram API key gets 401 there with either
scheme. OAuth is the only way in, so use `api.dx.deepgram.com/kapa/mcp` instead.

---

## Step 4: Confirm

- **Claude Code** — run `/reload-plugins` to activate immediately, no restart needed.
- **Cursor / Windsurf / Other** — the user may need to restart or reload their tool.

Then tell the user the server is configured, and check what it actually exposes before
describing it — have the client list its tools rather than naming tools from memory.

Link them to [Deepgram Agentic Tools](https://developers.deepgram.com/developer-tools/agentic-tools)
for more details. Every MCP endpoint on that page needs credentials: an unauthenticated
`initialize` returns 401.

## Troubleshooting

**`Error: DEEPGRAM_API_KEY is not set in the configuration file (...config.yaml) or environment variable.`**
followed by `Run deepctl login to configure the CLI with your Deepgram account.`
→ Path A on 0.4.0 with no credentials. `dg mcp` exits 1 before serving anything. Run `dg login`,
or set `DEEPGRAM_API_KEY`. Confirm with `dg whoami`.

**`dg mcp can't start the documentation search: No API key is set. Run dg login or set DEEPGRAM_API_KEY, then restart the MCP server.`**
→ Path A on 0.5.0 with no credentials. The client lists the server as connected, but every tool
call returns this. Run `dg login` or set `DEEPGRAM_API_KEY`, then restart the server.

**`Error: No API key. Set DEEPGRAM_API_KEY or use --api-key.`**
→ Path B with no credentials. Export `DEEPGRAM_API_KEY`, put it in the server's `env` block, or
pass `--api-key`.

**`! Needs authentication` in `claude mcp list`, or HTTP 401 `{"status_code":401,"detail":"Authentication required"}` / `{"error":"invalid_token"}`**
→ You are pointed at a kapa endpoint with no credentials. On `api.dx.deepgram.com/kapa/mcp`, add
`--header "Authorization: Token $DEEPGRAM_API_KEY"`; that endpoint accepts a Deepgram API key.
On `deepgram.mcp.kapa.ai` an API key does not work; let the client run its OAuth flow, or move to
Path A or Path C.

**HTTP 404 `{"error":"MCP requires Ask AI, which is disabled for this docs site"}`**
→ The client is configured for `https://developers.deepgram.com/_mcp/server`, which serves no
MCP. Remove that entry (`claude mcp remove deepgram-docs`, or delete it from the client's MCP
config) and use Path A, B, or C.

**`Server "deepgram-docs" is defined in multiple scopes with different endpoints`**
→ An earlier setup registered `deepgram-docs` at a kapa URL in user scope, and this one added a
different URL in project scope. OAuth tokens are stored per endpoint, so authenticating one does
not carry over. Keep one: `claude mcp remove deepgram-docs -s user` (or `-s project`). Check for
a pre-existing entry with `claude mcp get deepgram-docs` before adding, and pick a distinct
server name if the user wants to keep both.

**`ImportError` mentioning `streamablehttp_client` on startup**
→ An incompatible `mcp` package. `deepgram-mcp` imports `streamablehttp_client` from
`mcp.client.streamable_http`, which `mcp` 2.0 removed. Install into a clean environment, or pin
`mcp>=1.0.0,<2.0.0`. Installing `deepctl` pins this for you.

**The server connects but exposes fewer tools than expected**
→ Expected. Paths A and B fetch their tool list from Deepgram at runtime, so it reflects what
the API serves right now, not what the package version implies. Reconnect to pick up new tools.

**Anything else on Path A**
→ Verify `dg --version` works and `dg mcp` runs in a terminal without errors, then
`dg update --check-only` to see whether a newer release exists.

## Sources

- Deepgram CLI: <https://github.com/deepgram/cli>
- `deepgram-mcp`: <https://github.com/deepgram/mcp>
- Deepgram Agentic Tools: <https://developers.deepgram.com/developer-tools/agentic-tools>
- `dg mcp`: <https://developers.deepgram.com/developer-tools/cli/mcp-server>
- Documentation index: <https://developers.deepgram.com/llms.txt>
