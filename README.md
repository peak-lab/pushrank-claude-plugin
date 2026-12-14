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

## License

MIT
