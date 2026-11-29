---
name: zooop
description: Make AI videos and images with ZOOOP through its MCP tools. Run one-click trend templates (holiday cards, pet videos, action figures, dance and transformation effects) on the user's photos, or generate images and videos from a prompt with top models. Use when the user asks to make, generate or edit an image or video, wants a trending AI effect for a photo, or mentions ZOOOP or a zooop.ai link.
---

# ZOOOP

[ZOOOP](https://zooop.ai) makes AI images and videos. This plugin connects the
ZOOOP MCP server (`https://mcp.zooop.ai/mcp`). The first tool call opens a
browser sign-in at zooop.ai/connect, where the user picks whose credits to use
and a daily credit limit. No API key is pasted into the chat.

## Tools

| Tool | What it does |
| --- | --- |
| `search_templates` | Find ready-made templates by keyword; returns slugs |
| `get_template` | Inputs a template needs (photos, options) and its typical cost |
| `list_models` | Image and video models for `generate_image` / `generate_video` |
| `estimate_cost` | Price a run without spending anything |
| `upload_media` | Copy a photo, video or audio file into ZOOOP; returns a ZOOOP URL |
| `run_template` | Run a template (spends credits) |
| `generate_image` / `generate_video` | Generate with a chosen model (spends credits) |
| `get_task` / `list_tasks` | Status and result URLs of a generation |
| `cancel_task` | Cancel an unfinished generation; its credits are refunded |
| `get_account` | Credit balance and the connection's daily limit |

## Workflow

1. **Pick the route.** If the user wants a known effect ("Christmas video of my
   dog", "action figure of me"), call `search_templates` and pick a slug. Browse
   the same catalog at [zooop.ai/templates](https://zooop.ai/templates). For a
   free-form request, call `list_models` and pick a model.
2. **Learn the inputs.** Call `get_template` (or `list_models` with `model_id`).
   Note how many photos it needs and which options are allowed.
3. **Upload media.** Generation tools only accept ZOOOP URLs. Pass each photo or
   clip the user gives you through `upload_media` first. A video can return
   `processing`; call again with the `upload_id` until it is ready.
4. **Confirm the cost.** Call `estimate_cost` with the same inputs, tell the
   user how many credits the run will use, and wait for their OK before running.
5. **Run.** Call `run_template`, `generate_image` or `generate_video`.
6. **Collect the result.** Images usually finish in seconds; videos take
   minutes. Call `get_task` (it can wait up to 50 seconds per call). For a video,
   tell the user it has started and check back instead of polling in a tight
   loop. Show the output URLs when the status is `succeeded`.

## Rules

- Only use photos of the user or of people who agreed to it.
- Never start a paid run without the user's OK on the estimated credits.
- If the account is out of credits, say so plainly. The user can manage their
  account at zooop.ai.
- A failed generation is refunded automatically; cancelling an unfinished one
  refunds it too.

More: [MCP documentation](https://zooop.ai/api-docs#mcp) ·
[REST API](https://zooop.ai/api-docs) · [CLI](https://zooop.ai/cli)
