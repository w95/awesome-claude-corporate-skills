---
name: prospect-traxy
description: "Find qualified B2B leads already engaging in your market, score them against your ICP, and launch personalized LinkedIn and email outbound via traxy MCP."
user-invocable: true
argument-hint: "[describe your ICP or target signal]"
---

# Prospect with traxy

Connect Claude to [traxy](https://traxy.ai) using the official remote MCP server (https://api.traxy.ai/api/v1/mcp, OAuth) or the open-source plugin at [traxy-ai/traxy-plugin](https://github.com/traxy-ai/traxy-plugin).

## What this skill does

1. Define your ideal customer profile (ICP) criteria and market engagement signals.
2. Discover and score qualified B2B leads with the underlying engagement signal for each lead.
3. Organize leads into workspace views and draft personalized LinkedIn and email outbound sequences for human review before sending.

## Setup

- **Endpoint:** https://api.traxy.ai/api/v1/mcp (OAuth)
- **Plugin & CLI:** https://github.com/traxy-ai/traxy-plugin
- **Docs:** https://docs.traxy.ai/integrations/ai-clients

## Example prompts

- /prospect-traxy Find VP Sales and Head of Growth leads engaging with B2B outbound posts this week
- /prospect-traxy Score our latest discovery run against our Series A-C SaaS ICP and draft LinkedIn openers for review
