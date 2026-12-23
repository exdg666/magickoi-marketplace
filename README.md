# MagicKoi plugins

Multi-platform plugin marketplace for MagicKoi: AI image, video, voiceover, lip-sync, music, captions and multi-shot short film generation inside Claude, Claude Code, ChatGPT, Codex, Cursor and OpenClaw.

## Install

**Claude Code**

```bash
/plugin marketplace add exdg666/magickoi-marketplace
/plugin install magickoi@magickoi-marketplace
```

**Claude (web, desktop, mobile)**: open **Customize → Plugins → Add marketplace** and enter `exdg666/magickoi-marketplace` (or install from the official directory once listed), then open the plugin's **Connectors** tab and sign in to MagicKoi. You can also add `https://magickoi.com/mcp` directly under **Settings → Connectors → Add custom connector**.

**Cursor / Codex / ChatGPT / OpenClaw**: install MagicKoi from the plugin directory or connect the remote MCP server `https://magickoi.com/mcp`.

The plugin itself is in [`plugins/magickoi`](plugins/magickoi); see its README for what it does, what it sends, and its 20 included skills.
