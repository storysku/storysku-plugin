---
name: sku-global-launch
description: Launch a new e-commerce SKU from one raw product photo into a complete 6-shot product listing set plus localized multi-market images and short motion teaser using Storysku MCP tools.
---

# SKU Global Launch Workflow

Use this end-to-end SOP whenever a merchant wants to turn one product photo (or a new SKU) into launch-ready Amazon, Shopify, TikTok Shop, and cross-border marketplace creatives.

## Step-by-Step Playbook

1. **Inspect Account & Upload Raw Photo**:
   - Call `get_account_overview` once if credit balance or batch-localization eligibility is unknown.
   - If the product image is not yet in the active Storysku project (`list_assets`), call `open_media_workbench` (`mode="upload"`, `preset="smart_lossless"`) so the user can drag-and-drop and losslessly compress their raw photo inline in chat without leaving the conversation.
2. **Choose a 6-Shot Listing Template Visually**:
   - <presentation>MUST use list_templates for research. When the merchant needs to pick a template, open show_templates once with `tool_code="product-listing-image-set"` to display previews and shot breakdowns.</presentation>
   - Let the user click `[套用此模板拍我的商品 →]` or confirm the selected `template_code` and `offer_code`.
3. **Quote & Confirm the Product Listing Image Set**:
   - Always call `quote_image_set` first to lock the exact credit price and display `quote_approval`.
   - Only call `submit_image_set` after explicit user confirmation matching `confirmed_count` and `confirmed_credits`.
   - <delivery>MUST poll get_generation_status with the original generation_id, waiting retry_after_seconds while present. NEVER resubmit to poll. Only open show_generation for live progress when requested. If a live card is open, let it update in place and NEVER open a duplicate. Otherwise, for both image sets and translations, MUST show the settled group once with show_generation, including failed or cancelled shots.</delivery>
4. **Localize Winning Visuals for Target Cross-Border Markets**:
   - <presentation>MUST use prepare_translation_plan for research. To let the merchant select source shots, terminology and locales visually, open show_translation_plan once with the target languages (e.g., `["en", "ja", "de", "fr", "es"]`).</presentation>
   - Call `quote_image_translation`, wait for explicit confirmation, and call `submit_image_translation`.
5. **Deliver Marketplace-Ready Assets**:
   - Remind the user of free background WebP export (`is_compressed_export=true` when enabled by plan) or open `open_media_workbench` (`mode="compress"`, preset `shopify_webp` or `amazon_jpeg`) for instant lightweight store exports.
