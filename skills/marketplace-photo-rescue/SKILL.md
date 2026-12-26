---
name: marketplace-photo-rescue
description: Turn cluttered phone or factory supplier photos into compliant Amazon pure-white main images, Shopify lightweight WebP gallery assets, or high-resolution studio scenes.
---

# Marketplace Photo Rescue SOP

Use this workflow when a merchant has imperfect supplier shots, dark phone photos, cluttered backgrounds, or low-resolution images that violate marketplace listing standards.

## Step-by-Step Playbook

1. **Ingest & Pre-Optimize Locally**:
   - Check `list_assets` first. If images are still on the merchant's computer, invoke `open_media_workbench` (`mode="upload"`) so huge camera photos are shrunk locally and synced straight into the Storysku project.
2. **Select the Right Restoration Path**:
   - Call `list_tools` (`category="image-editing"` or inspect edit/upscale tools) or directly call `get_tool_form` for `background-remover`, `background-changer`, or upscaling tools depending on what needs fixing:
     - **Transparent / Clean Cutout**: `background-remover`
     - **Studio Lifestyle Re-Scene**: `background-changer` or `image-to-image` (pair with `list_templates` style templates)
     - **Detail & Sharpness Boost**: upscale tool (`image-upscaler` / active catalog upscaler)
3. **Lock Quote -> Confirm -> Export Compliant Formats**:
   - Call `quote_generation` (prefer `is_compressed_export=true` when supported by account plan).
   - Never run `submit_generation` without explicit confirmation of credits and count.
   - <delivery>MUST poll get_generation_status with the original generation_id, waiting retry_after_seconds while present. NEVER resubmit to poll. Only open show_generation for live progress when requested. If a live card is open, let it update in place and NEVER open a duplicate. Otherwise, after settlement, MUST show one result using get_result for a single success when available or show_generation for a group or other outcome.</delivery>
   - For a requested export after success, offer compressed WebP via `get_result` or `open_media_workbench` (`preset="amazon_jpeg"` for `#FFFFFF` pure-white `<=1600px` JPEGs, or `preset="shopify_webp"` for `<=200KB` PDP speed).
