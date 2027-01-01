# @whatfontis/mcp

> Identify any font from inside Claude, Cursor, Claude Code, or any other MCP-compatible AI client.

This is the official [Model Context Protocol](https://modelcontextprotocol.io) server for [WhatFontIs](https://www.whatfontis.com). It plugs the WhatFontIs font-identification API into your AI workflow — give the address of a picture and ask "what font is this?".

**No key?** Use the hosted server instead. Add this address to your AI client as a remote MCP server (streamable HTTP, no account needed, shared limits):

```
https://www.whatfontis.com/api2/chatgpt/mcp.php
```

This package is for your own API key and its daily quota.

```
─── you, in Claude ───
What font is this? https://example.com/lettering.png

─── Claude calls the tool, gets back ───
Found 28 font matches (ordered by similarity):

 1. Matura MT Std  🔵 COMMERCIAL  — Myfonts.com
    Details: https://www.whatfontis.com/Matura-MT-Std.font
    Preview: https://d1ly52g9wjvbd2.cloudfront.net/.../Matura-MT-Stda.png

 2. ...
```

## Install

### 1. Get an API key

Sign up at <https://www.whatfontis.com>, then visit your dropdown menu → **MCP & Credits** → **API Keys & Credits** and click **Generate primary key**.

Every account gets **200 free identifications per day**. Beyond that you can top up at $1 = 1,000 credits (credits never expire).

Full docs and pricing: <https://www.whatfontis.com/mcp.html>

### 2. Wire it up to your MCP client

#### Claude Desktop

Open Settings → Developer → Edit Config (or open `claude_desktop_config.json` directly) and paste:

```json
{
  "mcpServers": {
    "whatfontis": {
      "command": "npx",
      "args": ["-y", "@whatfontis/mcp"],
      "env": {
        "WFI_API_KEY": "wfi_mcp_YOUR_KEY_HERE"
      }
    }
  }
}
```

Save, restart Claude Desktop, and ask "what font is this?" with the address of a picture. A picture attached to the chat may not reach a server that runs on your computer.

#### Claude Code

```bash
claude mcp add whatfontis -e WFI_API_KEY=wfi_mcp_YOUR_KEY_HERE -- npx -y @whatfontis/mcp
```

#### Cursor

Open `~/.cursor/mcp.json` (or Settings → MCP → Add new server) and paste the same JSON block as the Claude Desktop one above.

#### Gemini CLI

```bash
gemini extensions install https://github.com/whatfontis/wfi-mcp
```

This connects the hosted server. No key needed.

#### Cline / Continue / others

Any MCP client that supports stdio servers works. Add a server with command `npx -y @whatfontis/mcp` and env var `WFI_API_KEY`. For the hosted server and steps for AI agents, see [llms-install.md](./llms-install.md).

## The tool

### `identify_font`

Identify a font from an image and return a ranked list of matches.

| Parameter | Type | Notes |
| --- | --- | --- |
| `image_url` | string (URL) | Publicly fetchable PNG / JPG / WebP. **Either this or `image_base64` required.** |
| `image_base64` | string | Image as base64 (raw or `data:image/...;base64,...` data-URI). |

Works best with one line of clear, straight text.

Returns up to ~30 candidate fonts, each with:
- `title` — font name
- `url` — WhatFontIs details page (download / license info)
- `image`, `image1`, `image2` — preview renders (uppercase, lowercase, digits)
- `type` — `"Free"` or `"Commercial"`
- `site` — source catalog (Myfonts.com, Adobe, FFonts.net, Creative Fabrica, …)

## Environment variables

| Var | Default | Notes |
| --- | --- | --- |
| `WFI_API_KEY` | _(required)_ | Generate at <https://www.whatfontis.com/credits.html> |
| `WFI_BASE_URL` | `https://www.whatfontis.com` | Override for self-hosted clones or staging. |

## Try it on Glama

[![WhatFontIs MCP server](https://glama.ai/mcp/servers/whatfontis/wfi-mcp/badges/score.svg)](https://glama.ai/mcp/servers/whatfontis/wfi-mcp)

On the [Glama listing](https://glama.ai/mcp/servers/whatfontis/wfi-mcp) you can see the tool, check its quality score and test the server online before you install it.

## Changes

- **0.2.1**: fixed `identify_font` failing with "Cannot read properties of undefined (reading 'toLocaleString')" after a successful search. Removed the `text` parameter, which had no effect.

## Local development

```bash
git clone https://github.com/whatfontis/wfi-mcp.git
cd wfi-mcp
npm install
npm run build

# Run with the official endpoint:
WFI_API_KEY=wfi_mcp_xxx node dist/index.js

# Or wire your local checkout into Claude Desktop:
#   "command": "node",
#   "args": ["/absolute/path/to/wfi-mcp/dist/index.js"],
#   "env": { "WFI_API_KEY": "..." }
```

## Pricing

| Tier | Cost | Notes |
| --- | --- | --- |
| Free | $0 | 200 identifications / day, reset 00:00 UTC |
| Pay-as-you-go | $1 = 1,000 credits | Used only after free quota is exhausted. Credits never expire. |
| Enterprise | Custom | 100k+ requests / month, SLA, custom licensing — [contact us](https://www.whatfontis.com/contact-api.html) |

## Privacy and commission

- How we handle the pictures you send: <https://www.whatfontis.com/terms.html#plugin-images>
- We earn a commission on some font purchases made through links on our font pages. This does not change the order of the matches.

## License

MIT — see [LICENSE](./LICENSE).

WhatFontIs is © WHATFONTIS COM SRL.
