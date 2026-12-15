# Pushrank Claude plugin

Official [Pushrank](https://pushrank.io) plugin for Claude: it connects Claude to your Pushrank account
through the Pushrank MCP server and adds skills for SEO reviews, article generation, publishing, keyword
management, and project setup.

Articles are written by Pushrank's own generation pipeline, which runs third-party AI models (OpenAI,
Anthropic, Google and others) on Pushrank's servers, not by Claude. See the plugin README for details.

The plugin lives in [`plugins/pushrank`](plugins/pushrank); see its README for details.

## Install

- **claude.ai / Claude desktop**: Customize > Plugins > Add > Add marketplace, then enter
  `peak-lab/pushrank-claude-plugin`.
- **Claude Code**: `/plugin install pushrank --marketplace peak-lab/pushrank-claude-plugin`
- **Cursor**: the same plugin ships a Cursor manifest (`.cursor-plugin/`). To add only the MCP server,
  open [this install link](cursor://anysphere.cursor-deeplink/mcp/install?name=pushrank&config=eyJ1cmwiOiJodHRwczovL2FpLnB1c2hyYW5rLmlvL21jcCJ9)
  and sign in to Pushrank when Cursor asks.

## License

MIT
