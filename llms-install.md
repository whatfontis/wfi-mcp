# Installing WhatFontIs (instructions for AI agents)

WhatFontIs identifies fonts from a picture. There are two ways to connect. Use option 1 unless the user says they have a WhatFontIs API key.

## Option 1: hosted server (no account, no key, nothing to install)

Add this remote server to the MCP settings. Cline example (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "whatfontis": {
      "type": "streamableHttp",
      "url": "https://www.whatfontis.com/api2/chatgpt/mcp.php"
    }
  }
}
```

Keep the servers that are already in the file. Tools: `identify_font`, `open_font_identifier`. Shared usage limits apply.

## Option 2: local server with the user's own API key

Needs Node.js 18 or newer. The user creates the key at https://www.whatfontis.com/credits.html (200 free identifications a day). Ask the user for the key; do not invent one.

```json
{
  "mcpServers": {
    "whatfontis": {
      "command": "npx",
      "args": ["-y", "@whatfontis/mcp"],
      "env": { "WFI_API_KEY": "THE_USER_KEY" }
    }
  }
}
```

Tool: `identify_font`.

## Check that it works

Ask: "Which font is in this picture? https://d1ly52g9wjvbd2.cloudfront.net/img16/G/E/NMY_GeorgiaA.png"

The answer should be a list of fonts with Georgia at or near the top.
