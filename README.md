# Goofmake MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-goofmake-goofmake-mcp-2fa4da07/badge.svg)](https://www.tensorblock.co/mcp/servers/github-goofmake-goofmake-mcp-2fa4da07)

Turn the people in a video into animals or any other character, from your AI agent. Goofmake keeps the scene, the movement and the original sound, and swaps the person.

This is a hosted (remote) server, so there is nothing to install or run. This repository holds its public description.

- Endpoint: `https://goofmake.com/mcp` (Streamable HTTP)
- Name in the official MCP Registry: `com.goofmake/goofmake`
- Docs: https://goofmake.com/api
- REST API description: https://goofmake.com/openapi.json

## Connect

You need a Goofmake plan (from $10 a month) and an API key, which you make on goofmake.com under Account, API. You can limit what a key may spend.

Claude Code:

```bash
claude mcp add --transport http goofmake https://goofmake.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

Cursor and other clients that read `mcp.json`:

```json
{
  "mcpServers": {
    "goofmake": {
      "url": "https://goofmake.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

Keep your key out of files you share.

## Main tools

| Tool | What it does |
|---|---|
| `get_guide` | How to make a good video, step by step |
| `get_price` | What a video will cost, before anything starts |
| `get_credits` | Your balance and what the key may still spend |
| `upload_video` | Upload a video from a public link and find the people in it |
| `get_video` | Status, the people found, the price and the finished video |
| `set_person` | What one person becomes, or keep them as they are |
| `render_video` | Make the video. This spends credits |
| `list_templates`, `use_template` | Start from a ready-made video |
| `list_animals` | Ready-made characters. Any other one works too, just name it |

There are more tools for picking keyframes, trimming, backgrounds and fixes. Your agent sees all of them once it's connected.

## Example

> Take this video, turn the man on the left into a golden retriever and keep everyone else as they are. Tell me the price before you render.

## Help

support@goofmake.com
