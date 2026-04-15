# Figma MCP Server

A [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that gives Claude (and other MCP clients) direct access to Figma design files. Built on Cloudflare Workers with Durable Objects.

**Tools provided:**
- `get_figma_data` — Fetch layout and design data from a Figma file or node
- `download_figma_images` — Download SVG/PNG assets from a Figma file to your local machine

---

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- [npm](https://www.npmjs.com/) (comes with Node.js)
- A [Cloudflare account](https://dash.cloudflare.com/sign-up) (free tier works)
- A Figma Personal Access Token (see below)

---

## 1. Get a Figma Personal Access Token

1. Log in to [figma.com](https://www.figma.com)
2. Go to **Settings** → **Security**
3. Under **Personal access tokens**, click **Generate new token**
4. Give it a name, set an expiry, and copy the token — you won't see it again

---

## 2. Clone and install

```bash
git clone <your-repo-url>
cd figma-mcp-server
npm install
```

---

## 3. Install Wrangler and log in

Wrangler is already a dev dependency, so it's available via `npx`. Optionally install it globally:

```bash
npm install -g wrangler
```

Log in to Cloudflare:

```bash
wrangler login
```

---

## 4. Deploy to Cloudflare Workers

```bash
npm run deploy
```

After deploying, set your Figma API key as a Cloudflare secret:

```bash
wrangler secret put FIGMA_API_KEY
# Paste your Figma token when prompted
```

Your server will be live at:
```
https://figma-mcp-server.<your-cloudflare-account>.workers.dev
```

---

## 5. Connect to Claude

### Claude Desktop

Edit your Claude Desktop config file:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://figma-mcp-server.<your-cloudflare-account>.workers.dev/sse"
      ]
    }
  }
}
```

Restart Claude Desktop after saving the config. The `get_figma_data` and `download_figma_images` tools will appear in Claude.

### Claude Code (CLI)

```bash
claude mcp add figma --transport sse https://figma-mcp-server.<your-cloudflare-account>.workers.dev/sse
```

---

## Usage

Once connected, share a Figma URL with Claude:

```
Here's my design: https://www.figma.com/design/ABC123/MyApp?node-id=10:20
Can you help me implement this component?
```

Claude will call `get_figma_data` automatically to fetch the design context.

To download assets, ask Claude:

```
Download the icons from this file to ./src/assets/icons
```

---

## Project structure

```
src/
├── index.ts                         # MCP server entry point & tool definitions
├── services/
│   ├── figma.ts                     # Figma REST API client
│   └── simplify-node-response.ts    # Parses & simplifies Figma responses
├── transformers/
│   ├── effects.ts                   # Shadow/blur → CSS
│   ├── layout.ts                    # Figma layout → flexbox
│   └── style.ts                     # Stroke styles
└── utils/
    ├── common.ts                    # Color conversion, image download helpers
    └── identity.ts                  # Type guards
```

---

## Available scripts

| Script | Description |
|---|---|
| `npm run deploy` | Deploy to Cloudflare Workers |
| `npm run format` | Format code with Biome |
| `npm run lint:fix` | Lint and auto-fix with Biome |
| `npm run cf-typegen` | Regenerate Cloudflare Worker types |
