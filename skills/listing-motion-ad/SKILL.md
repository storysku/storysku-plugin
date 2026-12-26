---
name: listing-motion-ad
description: Convert a high-performing static product hero shot or scene into a short e-commerce motion video ad using Storysku video models, cost estimation, and confirmed generation.
---

# Listing Motion Ad SOP

Use this workflow when a merchant wants to animate a static product hero photo into a high-converting video loop for Amazon Video, TikTok, Instagram Reels, or Meta Ads.

## Step-by-Step Playbook

1. **Select Source Hero Frame**:
   - Pick the best high-resolution product photo from `list_assets` (`include_previews=true`), or call `open_media_workbench` so the user can drop one in cleanly.
2. **Inspect Video Models, Durations & Cost**:
   - Call `list_tools` (`output_kind="video"`) or `get_tool_form` (`tool_code="image-to-video"`) to inspect the active video model offers, duration options, aspect ratios, and resolution parameters.
   - <presentation>MUST use show_tool_form only when the user needs to configure these options on a card.</presentation>
   - Optionally call `estimate_price` if comparing multiple durations or models (e.g., 5s vs. 10s, standard vs. HD).
3. **Craft Motion-Focused Prompt & Quote**:
   - Keep camera motion subtle and product-faithful (slow orbital studio pan, soft rim-light reflection, gentle fabric/steam motion; never morph labels or brand logos).
   - Call `quote_generation` with `[image1]` binding referencing the chosen asset (`source_kind="user"`).
4. **Confirm and Deliver MP4**:
   - After explicit confirmation, call `submit_generation`.
   - <delivery>MUST poll get_generation_status with the original generation_id, waiting retry_after_seconds while present. NEVER resubmit to poll. Only open show_generation for live progress when requested. If a live card is open, let it update in place and NEVER open a duplicate. Otherwise, after settlement, MUST show one result using get_result for a single success when available or show_generation for a group or other outcome.</delivery>
