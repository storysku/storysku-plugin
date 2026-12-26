# Storysku

All-in-one AI video and image creation platform for coding and AI assistants. Edit videos and swap characters with HappyWan Video Edit, generate clips with Veo 3.1, Kling Video, and Seedance 2.5, create studio images with Nano Banana 3, GPT Image 2.6, Seedream 5.5, and FLUX.1 Kontext, build e-commerce listing sets, and localize creatives with locked credit quotes before anything runs.

Connects directly to the remote Storysku MCP server (`https://api.storysku.ai/api/v1/storysku/mcp`). Sign in with your Storysku account through OAuth; no API key is needed.

## Install

- **Cursor**: Install Storysku from the Cursor Marketplace, or install locally:
  ```bash
  git clone https://github.com/storysku/storysku-plugin.git
  mkdir -p ~/.cursor/plugins/local/storysku
  cp -R storysku-plugin/.cursor-plugin storysku-plugin/commands storysku-plugin/skills storysku-plugin/assets storysku-plugin/mcp.json storysku-plugin/README.md storysku-plugin/LICENSE ~/.cursor/plugins/local/storysku/.
  ```
- **Claude Code**:
  ```bash
  claude plugin marketplace add storysku/storysku-plugin
  claude plugin install storysku@storysku-plugin
  ```
- **Codex**:
  ```bash
  codex plugin marketplace add storysku/storysku-plugin
  codex plugin add storysku@storysku-plugin
  ```
- **Antigravity**: Install from the plugin marketplace, or clone this repository and run:
  ```bash
  agy plugin install ./storysku-plugin/storysku
  ```
- **Grok Build**:
  ```bash
  grok plugin install storysku/storysku-plugin --trust
  ```
- **Agent Skills CLI**:
  ```bash
  npx skills add storysku/storysku-plugin
  ```

## Try `/storysku`

- `/storysku Swap the character in my uploaded clip using a reference photo with HappyWan Video Edit`
- `/storysku Generate a 5s 9:16 product video from my hero shot using Veo 3.1 or Kling Video`
- `/storysku Turn this product photo into a 6-shot Amazon listing image set`
- `/storysku Translate the text in my product images into Japanese, German, and French`
- `/storysku How many credits do I have left?`

## Included Skills

- `video-character-swap`: Replace characters, pets, products, or outfits in existing video clips using HappyWan Video Edit.
- `listing-motion-ad`: Animate static product hero photos into short video ads.
- `marketplace-photo-rescue`: Improve and adapt product images for marketplace listings.
- `seasonal-campaign-refresh`: Refresh campaign creatives for seasonal promotions.
- `sku-global-launch`: Localize product images and listing sets for multi-market launches.

## MCP Configuration

The root `mcp.json` connects directly to the hosted Storysku MCP endpoint:

```json
{
  "mcpServers": {
    "storysku": {
      "type": "http",
      "url": "https://api.storysku.ai/api/v1/storysku/mcp"
    }
  }
}
```

## Links

- Website: https://storysku.ai
- MCP Overview: https://storysku.ai/mcp
- Support: support@storysku.ai
- Privacy Policy: https://storysku.ai/privacy-policy
- Terms of Use: https://storysku.ai/terms-of-use

## License

MIT — Copyright (c) 2026 Hash Technology Limited.
