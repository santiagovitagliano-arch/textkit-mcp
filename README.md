# TextKit MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/santiagovitagliano-arch-textkit-mcp-u39m68?v=344b898ac32149efeca06d742ec6887b&variant=verified)](https://m8ven.ai/mcp/santiagovitagliano-arch-textkit-mcp-u39m68?s=readme)

<img src="logo-400.png" alt="TextKit logo" width="96" height="96">

TextKit (textkit.tech) runs a remote MCP server with 28 read-only text tools: exact word, character and token counts, context-window checks, token-exact text splitting, AI text cleanup, invisible character detection, em dash removal, case conversion, keyword density, subtitles to text, JSON validation and repair, line-by-line diffs, hashes, Base64, binary and URL slugs, JSON, CSV and Markdown tables, readability scores, email extraction, line operations, words overused by AI, LinkedIn formatting, social threads, APA 7 citations, email spam-trigger checks and Roman numerals.

A language model sees tokens, not letters, so its own counts are guesses. These tools count with code and return the exact result as JSON.

- **Endpoint:** `https://textkit.tech/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none (no account, no key)
- **Official MCP Registry name:** `tech.textkit/textkit`
- **Docs:** https://textkit.tech/agents
- **Setup guide:** https://textkit.tech/blog/free-mcp-server-for-text

This repository holds documentation and registry metadata only. The server is a hosted service; there is nothing to install or run locally.

## Tools

Every tool is read-only (`readOnlyHint: true`, `destructiveHint: false`) and returns structured JSON.

| Tool | What it does |
|---|---|
| `count_text` | Words, user-perceived characters (grapheme clusters), characters without spaces, code points, UTF-16 units, UTF-8 bytes, sentences, paragraphs, lines, unique words, reading and speaking time, X (Twitter) weighted length, and remaining characters for X, Instagram, LinkedIn, SMS, Facebook and TikTok. |
| `count_tokens` | Exact OpenAI token count with `o200k_base` or `cl100k_base` (tiktoken byte pair encoding). Covers GPT-5 and earlier OpenAI models; for GPT-6, Claude or Gemini use `token_budget`. |
| `split_text` | Split text into parts by characters, words, exact o200k tokens, sentences, paragraphs, lines, or N equal parts, with optional overlap, whole-sentence and whole-word packing and `[1/N]` labels. |
| `clean_ai_text` | Clean chatbot output: strip Markdown (or convert it to HTML), replace em dashes, straighten smart quotes, remove emoji and hidden Unicode characters, tidy spaces; on request, remove the greeting and sign-off lines. |
| `find_invisible_characters` | List zero-width, special space, bidirectional, tag, variation selector and control characters with code point and count, and return the text without them. |
| `remove_em_dashes` | Replace em dashes (and spaced en dashes) with commas, periods, colons, hyphens or spaces; paired dashes become commas or parentheses. |
| `convert_case` | UPPER, lower, Title Case (English and Spanish), Sentence case, aLtErNaTe, and code styles that convert into each other: camelCase, PascalCase, snake_case, kebab-case, CONSTANT_CASE. |
| `keyword_density` | Every word or 2- or 3-word phrase by count and density, with English and Spanish stop words hidden from the table but kept in the total, and an optional target keyword. |
| `subtitles_to_text` | Turn SRT, WebVTT or SBV subtitles (including YouTube auto-captions) into a clean transcript. |
| `validate_json` | Check JSON against RFC 8259: the first error with a code, line, column and a plain explanation, plus warnings and stats. |
| `repair_json` | Rebuild broken JSON as valid JSON and list every change with its line and column (commas, quotes, unquoted keys, comments, Python and JavaScript literals, truncated JSON, JSON Lines). |
| `token_budget` | Estimate the tokens a text uses in current OpenAI GPT-6.x, Anthropic Claude 5.x and Google Gemini 4 models and whether it fits each context window after reserving room for the answer. Estimates are labelled with their method. |
| `pack_context` | Fit several documents into one prompt within a token budget or a model's context window; reports which documents were included, truncated or dropped. |
| `compare_texts` | Line-by-line difference between two versions of a text: added and removed lines with their line numbers, counts and a diff listing. |
| `hash_text` | MD5, SHA-1, SHA-256 and SHA-512 hex digests of a text's UTF-8 bytes, equal to `md5sum` / `sha256sum` of the same bytes. |
| `encode_decode` | Base64 encode and decode (standard or URL-safe), binary encode and decode, and URL slugs (accents transliterated, optional stop-word removal). |
| `convert_table` | Convert a table between JSON, CSV or TSV and a Markdown (GitHub) table, with correct quoting and escaping. |
| `readability` | English: Flesch Reading Ease, Flesch-Kincaid Grade, Gunning Fog and SMOG. Spanish: INFLESZ and Fernández Huerta. With the counts behind them. |
| `extract_emails` | Find every email address in a text (optionally decoding forms like `name [at] site [dot] com`), de-duplicate and sort, with a count per domain. |
| `line_tools` | Line-based edits by operation: remove duplicates, sort, find and replace (plain or regex), remove line breaks, remove spaces, add a prefix or suffix. |
| `check_ai_words` | Count the words that large language models made far more common (315 words from Kobak et al. 2025), plus em dashes; counts only, never a verdict on who wrote the text. |
| `format_linkedin` | Turn Markdown into the Unicode bold, italic and monospace letters LinkedIn displays, remove that styling or make lists; length checked against the 3,000-character limit. |
| `make_thread` | Split a long text into numbered posts for X, Bluesky, Threads or Mastodon, each within the platform's own limit counted its own way. |
| `cite_apa` | APA 7th edition reference plus parenthetical and narrative citations for a journal article, book, chapter, web page, YouTube video or report (English or Spanish conventions). |
| `check_spam` | Review an email's subject and body the way spam filters look at it: trigger phrases (English and Spanish), capitals, links, images, hidden text, unfilled placeholders and spintax. |
| `roman_numerals` | Numbers to Roman numerals and back (up to 3,999,999 with the vinculum), validation with a reason, and dates in Roman numerals. |
| `count_mcp_tools` | Measure how many tokens an MCP server's tool list takes in a model's context window: total, share of the window and one row per tool, heaviest first. Pass the JSON of a `tools/list` answer; estimates, labelled with their method. |
| `chat_handoff` | Build the opening message for a new chat from a short list of decisions and notes, with amounts, dates, links and file names kept word for word. It never needs the conversation itself. |

Example: `count_tokens` with the text `How many tokens is this sentence?` returns:

```json
{"tokens": 7, "encoding": "o200k_base", "characters": 33, "characters_per_token": 4.71}
```

## Connect

### Claude (web and desktop)

1. Open **Customize > Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Paste `https://textkit.tech/mcp` and click **Continue**.
4. Check the name (TextKit) and, under **Sign-in method**, choose **No sign-in**.
5. Click **Add**. In a chat, make sure the connector is switched on in the tools menu.

On a Team or Enterprise plan, an Owner adds it once for everyone under **Organization settings > Connectors** (Add, then Custom, then Web); each member then finds it in **Customize > Connectors** and clicks **Connect**.

### Claude Code

```sh
claude mcp add --transport http textkit https://textkit.tech/mcp
```

The server is added for the current project by default. Add `--scope user` to have it in every project, or `--scope project` to write it into a shared `.mcp.json` file.

### Cursor

Add TextKit to `.cursor/mcp.json` in a project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "textkit": {
      "url": "https://textkit.tech/mcp"
    }
  }
}
```

### VS Code

With GitHub Copilot in VS Code, run **Chat: Open Customizations**, select **MCP Servers**, then **Add Server (+)**. Choose **HTTP**, enter `https://textkit.tech/mcp`, give it an ID such as `textkit`, and pick a global or workspace configuration. The command **MCP: Add Server** in the Command Palette starts the same flow.

### Cline and other apps

Any app that supports remote MCP servers over Streamable HTTP can use the same URL. Step-by-step instructions for AI agents, including Cline, are in [llms-install.md](llms-install.md).

## Limits

- Up to 200,000 characters of text per call.
- 60 requests per minute per IP address; above that the server answers HTTP 429 for the rest of the minute.

## Privacy

Text sent to the server is processed in memory to answer that single request and then discarded: it is not stored, not written to any log and not used to train any model. For each request the hosting provider, Netlify, records the URL, the time, the IP address and the response status, as for any page; TextKit's own log adds only the tool name, that status and the processing time. Details: https://textkit.tech/privacy#api

## Links

- Docs for AI agents: https://textkit.tech/agents
- Setup guide: https://textkit.tech/blog/free-mcp-server-for-text
- Official MCP Registry entry: [`server.json`](server.json)
- Privacy Policy: https://textkit.tech/privacy#api
- Terms of Service (API section): https://textkit.tech/terms#api
- Contact: https://textkit.tech/contact-form

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). Use of the hosted service at `https://textkit.tech/mcp` is governed by the [TextKit Terms of Service](https://textkit.tech/terms).
