---
name: video-character-swap
description: Swap the character, pet, product, or outfit in an existing video clip using Storysku HappyWan Video Edit while preserving original camera motion and timing, with a locked credit quote before submission.
---

# Video Character Swap SOP

Use this workflow when a user wants to replace the subject in an existing video clip (person, pet, product, or outfit) using a reference photo inside Storysku.

## Step-by-Step Playbook

1. **Gather Source Video & Reference Photo**:
   - Inspect existing project assets via `list_assets` (`include_previews=true`), or call `open_media_workbench` so the user can upload the source video clip and reference image cleanly.
2. **Inspect Video Edit Options & Cost**:
   - Call `list_tools` (`output_kind="video"`) to find the active video edit tool code (HappyWan Video Edit), then call `get_tool_form` with that `tool_code` to confirm supported inputs, resolution, and duration limits.
   - <presentation>MUST use show_tool_form only when the user needs to pick or adjust options on an interactive card.</presentation>
   - Optionally call `estimate_price` to compare output resolutions or durations before locking a quote.
3. **Craft Swap Prompt & Lock Quote**:
   - Describe clearly which subject to replace and what to preserve (camera motion, lighting, background, framing, and pacing) without altering untouched scene elements.
   - Call `quote_generation` with both the source video and reference photo bindings (`source_kind="user"`).
   - Display the source clip, reference image, output settings, total credits, and quote expiry.
4. **Confirm and Deliver MP4**:
   - Only after explicit user confirmation of the locked credit amount, call `submit_generation`.
   - <delivery>MUST poll get_generation_status with the original generation_id, waiting retry_after_seconds while present. NEVER resubmit to poll. Only open show_generation for live progress when requested. If a live card is open, let it update in place and NEVER open a duplicate. Otherwise, after settlement, MUST show one result using get_result for a single success when available or show_generation for a group or other outcome.</delivery>
