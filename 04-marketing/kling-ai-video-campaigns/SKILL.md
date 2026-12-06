---
name: kling-ai-video-campaigns
description: "Plan, storyboard, and generate marketing videos, product hero clips, social reels, and consistent brand visual assets via the official Kling AI OAuth 2.1 MCP server (https://kling.ai/mcp/plugin)."
---

# Kling AI Video Campaigns

## Overview
The Kling AI Video Campaigns skill guides corporate marketing, growth, and creative teams from campaign creative brief to shot-by-shot storyboard and rendered video/image assets using the official Kling AI Global remote MCP server (`https://kling.ai/mcp/plugin`). It enforces brand consistency with reusable Elements and requires explicit budget confirmation before executing credit-bearing renders.

## When to Use This Skill
- Launching product announcement videos, paid social ad creatives (`9:16`, `1:1`, `16:9`), or landing-page hero loops
- Animating static product photography or approved UI/design mockups (`image_to_video`, `omni_ref_video`)
- Maintaining spokesperson, mascot, or SKU visual consistency across multi-shot video sequences (`element_create`, `element_list`)
- Generating storyboard keyframes (`text_to_image`) before committing video rendering budget
- Applying controlled camera or subject motion (`motion_library_list`, `motion_control`)

## Campaign Execution Workflow

### 1. Creative Brief & Free Discovery (0 Credits)
1. Define target channel placement, aspect ratio (`16:9` YouTube/Web, `9:16` Reels/Shorts/TikTok, `1:1` Feed), duration (`5s` or `10s`), and brand tone.
2. Query `who_am_i` and `query_membership_and_credits` on `https://kling.ai/mcp/plugin` to verify available model capabilities and team credit balance.
3. Check `element_list` for existing registered brand products or characters, and stage local product stills via `file_upload` if needed.

### 2. Shot-by-Shot Storyboard & Pre-Spend Approval Gate
Before calling any of the 7 paid generation tools (`text_to_image`, `image_to_image`, `text_to_video`, `image_to_video`, `omni_ref_video`, `motion_control`, `element_create`), present a concise approval table for marketer sign-off:

| Shot | Tool | Aspect Ratio / Duration | Structured Prompt (Subject + Action + Lighting + Camera) |
|------|------|-------------------------|----------------------------------------------------------|
| 1 | `image_to_video` | `9:16` / `5s` | Matte black wireless earbuds resting on travertine stone, soft studio rim lighting, slow macro orbital pan |
| 2 | `omni_ref_video` | `9:16` / `5s` | Commuter tapping earbud on sunlit subway platform, shallow depth of field, steady tracking shot |

Wait for explicit confirmation before submitting paid generation calls.

### 3. Asynchronous Rendering & Asset QA
1. Submit the approved generation request once and record its `generationId`.
2. Poll `query_tasks` by `generationId` (0 credits) until status reaches `succeed` or `failed`. Never auto-retry a timed-out submission without checking `query_tasks` first.
3. Deliver the final `works[].url` MP4/PNG links alongside platform-specific caption and CTA variants.

## Best Practices
- **Approve keyframes before video**: For complex brand scenes, generate a fast `text_to_image` frame for creative director sign-off, then animate via `image_to_video`.
- **One clear camera move per 5-second shot**: Prefer a single deliberate camera directive (`slow dolly-in`, `locked tripod`, `gentle crane up`) rather than stacking conflicting movements.
- **Reuse Elements across campaign variants**: Register core SKUs or mascots once with `element_create` so localized or A/B ad variants keep identical product geometry.
