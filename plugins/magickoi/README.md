# MagicKoi

Create images and videos with leading AI models without leaving your assistant. MagicKoi connects Claude, ChatGPT and Codex to Nano Banana 2, GPT Image 2, Seedream 5.5 and FLUX.2 Pro for images, and Seedance 2.5, Seedance 2.0, Kling 4.0 and MiniMax H3 for video.

## What you can do

- Turn a product photo into store-ready shots and lifestyle scenes
- Make product video ads and UGC-style creator clips with generated speech
- Create social posts, thumbnails, banners and carousels in the right sizes
- Edit images: replace backgrounds, remove objects, restyle, combine images
- Keep a character or mascot consistent across images and videos
- Plan and generate multi-shot short films
- Explore logo concepts, icons and brand mockups

## Getting started

1. Install the plugin. In Claude Code:

   ```
   /plugin install magickoi --marketplace exdg666/magickoi-marketplace
   ```

   In Claude, ChatGPT or Codex, install it from the plugin directory, or add `https://magickoi.com/mcp` as a custom connector.
2. When asked, sign in with your MagicKoi account at https://magickoi.com and allow access.
3. Ask for what you want, for example "Turn this product photo into three studio shots" or "Make a 10 second vertical ad for my candle".

New accounts receive 100 free starter credits so you can test image, video, and audio workflows right away. Manage your balance and generation history anytime in your MagicKoi account settings.

## What the plugin does and sends

- The plugin contains skills (instructions for the assistant) and the address of one remote MCP server: `https://magickoi.com/mcp`. It runs no code on your computer.
- Signing in uses OAuth 2.1 with your MagicKoi account. The assistant receives an access token for that server only, which you can revoke by disconnecting it.
- When you generate something, the assistant sends your prompt, chosen options and any image URLs you provide to https://magickoi.com. MagicKoi forwards them to the AI model provider that runs the chosen model and stores the results on its own storage so the links keep working.
- Every generation spends credits on your MagicKoi account. The skills ask the assistant to quote the price and get your confirmation for videos, batches and anything over 20 credits. Failed generations are refunded automatically.
- No conversation history, memory or files are read beyond what you pass to a tool.

Privacy policy: https://magickoi.com/privacy · Terms: https://magickoi.com/terms · Support: support@magickoi.com
