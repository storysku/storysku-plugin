---
name: storysku
description: Create, edit, and localize AI videos and images with Storysku remote MCP tools, Quote-Lock-Confirm credit protection, and canonical workflows.
---

# /storysku

Natural-language entrypoint for Storysku. Treat the live Storysku MCP tool schemas as the source of truth, preserve every user constraint and reference asset, and always lock and confirm credits before running any paid generation.

## Usage

```
/storysku <natural language request>
```

## Examples

```
/storysku Swap the character in my uploaded clip using a reference photo with HappyWan Video Edit
/storysku Generate a 5s 9:16 product video from my hero shot using Seedance 2.6 or Kling 4.5
/storysku Turn this product photo into a 6-shot Amazon listing image set
/storysku Translate the text in my product images into Japanese, German, and French
/storysku Show my recent Storysku generations and downloads
/storysku How many credits do I have left?
```

## Routing

- **Catalog and model discovery** → MUST use `list_tools` once for discovery, `get_tool_form` for active model settings and parameters, and `list_templates` for ready-made templates. Only use `show_tools`, `show_tool_form`, or `show_templates` when the user needs to browse or configure options interactively.
- **Media uploads and organization** → Use `list_assets` (`include_previews=true`) to inspect existing project files, or call `open_media_workbench` / the upload flow for local files and confirm uploads before passing `asset_id` bindings.
- **Price comparisons and account overview** → Use `estimate_price` to compare durations, resolutions, or models. Use `get_account_overview` for credit balance and eligibility, and `summarize_generations` for usage summaries.
- **Single image, video edit, upscale, resize, or video generation** → Call `quote_generation` with the required input bindings and settings.
- **Multi-shot listing image sets** → Call `quote_image_set` with template selections, `shot_texts`, `edited_shots`, and matched input bindings.
- **Image or video localization** → Use `prepare_translation_plan` (or `show_translation_plan` for interactive editing), then call `quote_image_translation`.

## Quote-Lock-Confirm Safety

- MUST display source assets, target settings or languages, exact output count, total locked credits, and quote expiry before any paid submission.
- MUST obtain explicit user confirmation for that exact batch and credit amount before calling `submit_generation`, `submit_image_set`, or `submit_image_translation`.
- NEVER submit solely on OAuth sign-in consent, after a user declines, or across mismatched workflow kinds.

## Polling and Delivery

- After submission returns a `generation_id`, MUST poll `get_generation_status` with that original ID, waiting `retry_after_seconds` while present.
- NEVER resubmit a generation to poll status.
- When `retry_after_seconds` is absent, report the outcome and `charged_credits` once. If no live progress card is already open, use `get_result` for a single success when available, or `show_generation` for a group, partial result, or failure.
- NEVER invent tool names, model IDs, parameters, durations, or credit prices when the live MCP schema provides them.
