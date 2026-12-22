# Mirabase in Cline

Cline runs in the editor and in the terminal, and the two read different settings files:

- The `cline` CLI reads `~/.cline/data/settings/cline_mcp_settings.json`; `CLINE_MCP_SETTINGS_PATH` points it at
  another file.
- The extension opens its own MCP settings JSON: in the Cline panel, the MCP Servers icon, the Configure tab, then
  Configure MCP Servers.

Merge the `mirabase` entry of [`cline_mcp_settings.json`](cline_mcp_settings.json) under `mcpServers` in each file you
use, keeping your other servers. Get a key for the agent (Mirabase Cloud: in the console; a self-hosted server: as in
[docs/mcp.md](../../../../docs/mcp.md#give-the-agent-its-own-key)) and export it as `AGENT_KEY` in the shell that starts
Cline. Cline expands `${env:AGENT_KEY}` in the URL and in header values (from 3.43.0), so the file names the variable
and never holds the key. A variable that is not set is left as it is, and the server then answers `401`.

`"type": "streamableHttp"` matters: without `type`, Cline falls back to the legacy SSE transport.

The config uses `/mcp/lean`, a short tool list for memory and files that costs the agent the fewest tokens per
turn: `mira_search`, `mira_read`, `mira_save`, `mira_forget`, `mira_list_spaces` and `mira_history`. For every
tool (branches, proposals, cited answers), change `/mcp/lean` to `/mcp`; its tools are named `mira.*`, the names
the documentation, the plugin's skills and the Codex section use.

**Which key to give it.** Give Cline a key of its own, limited to one Space, and a read-only one if it should only
search. `autoApprove` is empty, so Cline asks before each Mirabase tool call; add only tools you trust to run without
asking.

**Mirabase Cloud.** The file here points at Mirabase Cloud: keep `https://api.mirabase.io/mcp/lean`, or use
`https://api.mirabase.io/mcp` for every tool, and the `Authorization` header with the agent's key.

**Self-hosted server.** Replace `https://api.mirabase.io/mcp/lean` with your server's address and `/mcp/lean` or
`/mcp`; on the starter that is `http://127.0.0.1:4010/mcp/lean`. Keep the `Authorization` header. A self-hosted server
has no OAuth sign-in: issue the agent's key as in
[docs/mcp.md](../../../../docs/mcp.md#give-the-agent-its-own-key) and give it to Cline through `AGENT_KEY`.

From the CLI you can add the same server with one command. Use single quotes: in double quotes the shell replaces
`${env:AGENT_KEY}` with the key itself before Cline sees it, and the key lands in the file.

```sh
cline mcp add mirabase http://127.0.0.1:4010/mcp --transport http --header 'Authorization: Bearer ${env:AGENT_KEY}'
```

Never commit a config with the key itself in it, only with the variable name, as this file does. If a key was
committed or shared anyway, revoke it ([A key leaked](../../../../docs/troubleshooting.md#a-key-leaked)).

Format: `mcpServers.<name>` with `type: streamableHttp`, `url` and `headers`; `${env:VAR}` is expanded in `env`,
`headers`, `url` and `args` from Cline 3.43.0 (Cline MCP documentation and
[cline/cline#3129](https://github.com/cline/cline/issues/3129), read 2026-12-23).
