# Installing the TextKit MCP server

This guide is for AI agents (Cline, Claude Code, Cursor and others) helping a user connect to the TextKit MCP server.

TextKit is a **remote** MCP server. There is nothing to clone, build, download or run locally, and no API key, token or environment variable is needed.

- Endpoint: `https://textkit.tech/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Step 1: Add the server to the client configuration

### Cline

Add this entry to Cline's MCP settings file (`cline_mcp_settings.json`). Cline treats an entry without `type` as legacy SSE, so set `type` to `streamableHttp`:

```json
{
  "mcpServers": {
    "textkit": {
      "type": "streamableHttp",
      "url": "https://textkit.tech/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the file already has an `mcpServers` object, add only the `textkit` entry to it and keep the other servers.

In the Cline panel the same result comes from: MCP Servers icon > Configure > Remote Servers, name `textkit`, URL `https://textkit.tech/mcp`, transport Streamable HTTP, then Add Server.

### Claude Code

```sh
claude mcp add --transport http textkit https://textkit.tech/mcp
```

### Cursor

In `.cursor/mcp.json` (one project) or `~/.cursor/mcp.json` (every project):

```json
{
  "mcpServers": {
    "textkit": {
      "url": "https://textkit.tech/mcp"
    }
  }
}
```

### Other clients

Use the client's own format for a remote Streamable HTTP server with the URL `https://textkit.tech/mcp` and no headers. Some clients name the transport `http`, others `streamable-http` or `streamableHttp`.

## Step 2: Check the connection

The client should list 28 tools: `count_text`, `count_tokens`, `split_text`, `clean_ai_text`, `find_invisible_characters`, `remove_em_dashes`, `convert_case`, `keyword_density`, `subtitles_to_text`, `validate_json`, `repair_json`, `token_budget`, `pack_context`, `compare_texts`, `hash_text`, `encode_decode`, `convert_table`, `readability`, `extract_emails`, `line_tools`, `check_ai_words`, `format_linkedin`, `make_thread`, `cite_apa`, `check_spam`, `roman_numerals`, `count_mcp_tools`, `chat_handoff`.

A quick test: call `count_tokens` with the text `How many tokens is this sentence?`. The answer is `{"tokens": 7, "encoding": "o200k_base", "characters": 33, "characters_per_token": 4.71}`.

## Troubleshooting

- **No tools appear:** check that the URL ends in `/mcp` and that the transport is Streamable HTTP, then restart the server or start a new chat.
- **HTTP 429:** the limit of 60 requests per minute per IP address was reached. Wait a minute and retry.
- **"text is longer than 200000 characters":** split the text first and send the parts one at a time.

Docs: https://textkit.tech/agents
