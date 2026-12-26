---
name: seasonal-campaign-refresh
description: Refresh existing evergreen product photos into seasonal promo visuals (Black Friday, Holiday, Summer, Mother's Day) with brand profile consistency and multi-model cost comparison.
---

# Seasonal Campaign Refresh SOP

Use this workflow when an e-commerce store wants to reuse existing proven SKU photos (`list_assets`) and rapidly re-stage them for seasonal promotions across PDP banners, social feeds, and ad creatives.

## Step-by-Step Playbook

1. **Gather Brand Guardrails & Reference SKUs**:
   - Run `list_brands` (if available in scope) to pull saved tone and campaign terminology, and `list_assets` (`include_previews=true`) to surface top product images.
2. **Browse Seasonal Templates Visually**:
   - <presentation>MUST use list_templates for research. When the merchant needs to pick a campaign look, open show_templates once with `kind="style"` filtered by keyword or product category.</presentation>
3. **Compare Model Quality vs. Credit Cost Before Committing**:
   - Call `get_tool_form` (e.g., `image-to-image` or `text-to-image`) to inspect available model series (`GPT Image`, `Seedream`, `FLUX`, etc.).
   - Use `estimate_price` to compare credit cost across candidate models and aspect ratios (1:1 feed vs. 9:16 Stories/Reels vs. 16:9 hero banner).
4. **Quote & Submit Batch**:
   - Call `quote_generation` with verified bindings and campaign prompt, wait for user confirmation in `quote_approval`, then call `submit_generation`.
   - <delivery>MUST poll get_generation_status with the original generation_id, waiting retry_after_seconds while present. NEVER resubmit to poll. Only open show_generation for live progress when requested. If a live card is open, let it update in place and NEVER open a duplicate. Otherwise, after settlement, MUST show one result using get_result for a single success when available or show_generation for a group or other outcome.</delivery>
