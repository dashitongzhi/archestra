---
title: Using Claude Desktop (Cowork)
category: Examples
description: Route Claude Desktop's Cowork inference and tools through Archestra with one importable configuration profile.
order: 9
lastUpdated: 2026-06-30
---

<!--
Check ../docs_writer_prompt.md before changing this file.

Walkthrough for the /connection_beta?clientId=claude-desktop flow: connecting
Anthropic's Claude Desktop (Cowork) to Archestra with a single downloadable
configuration profile. Cover:
- What the profile wires up: inference through an LLM proxy + tools through an
  MCP gateway, both in one import.
- The two credentials it embeds (standard virtual key as the upstream API key,
  passthrough virtual key in X-Archestra-Virtual-Key for per-user attribution).
- Prerequisites (LLM proxy with an Anthropic provider key, optional MCP gateway,
  llmVirtualKey:create, Claude Desktop developer mode).
- The end-to-end steps shown on the Connect page and mirrored in Claude Desktop:
  download profile -> Enable Developer Mode -> Configure Third-Party Inference ->
  Import configuration -> Apply Changes + relaunch -> connect the archestra-mcp-*
  connector via OAuth.
Screenshots live in /docs/automated_screenshots/platform-claude-desktop-example_*.
Don't restate obvious UI; keep it short.
-->

Claude Desktop's Cowork mode lets non-technical teammates run agentic tasks. Pointing it at Archestra brings that traffic under the same governance as the rest of your platform: every Claude request is routed through an [LLM proxy](/docs/platform-llm-proxy), and Cowork gets your organization's tools through an [MCP gateway](/docs/platform-mcp-gateway). You do this with one importable configuration profile generated on the **Connect** page, so nobody hand-edits JSON.

![The Connect page generating a Claude Desktop configuration profile](/docs/automated_screenshots/platform-claude-desktop-example_connect-page.webp)

## What the profile wires up

The downloaded profile carries two independent connections:

- **Inference** points Claude Desktop at `…/v1/anthropic/<proxy-id>` instead of Anthropic directly. Spend now lands in [Costs & Limits](/docs/platform-costs-and-limits), requests are traced in [Observability](/docs/platform-observability), and the [Dual-LLM](/docs/platform-dual-llm) and guardrail policies apply.
- **Tools** registers the gateway as a managed MCP server named `archestra-mcp-<slug>`. It uses OAuth, so tools run as the signed-in user, not a shared key — see [MCP Authentication](/docs/mcp-authentication). This block is optional: drop the gateway and you get governed inference only.

It also embeds two credentials, which is why the profile is generated for you rather than typed in:

- The **Gateway API key** is a [standard virtual key](/docs/platform-llm-proxy-authentication) minted from your Anthropic provider key. It is the upstream API key the proxy uses to call Anthropic.
- The **`X-Archestra-Virtual-Key`** header carries your personal passthrough virtual key. It identifies *you* to the proxy, which is what attributes cost, enforces per-user limits, and applies policy.

## Prerequisites

- An [LLM proxy](/docs/platform-llm-proxy) with an Anthropic [provider key](/docs/platform-supported-llm-providers) configured (the standard virtual key is minted from it).
- Permission to create virtual keys (`llmVirtualKey:create`). Without it, ask an admin to generate the profile.
- Optional: an [MCP gateway](/docs/platform-mcp-gateway) to expose tools.
- Claude Desktop with Cowork.

## 1. Generate and download the profile

On the **Connect** page choose **Claude Desktop**, confirm the gateway, proxy, and base URL under **Review the setup**, then click **Download configuration**. The file holds your real keys in plain text, so treat it like a secret and delete it after import.

## 2. Enable Developer Mode

In Claude Desktop, open **Help → Troubleshooting → Enable Developer Mode**. This unlocks the **Configure Third-Party Inference** screen used below.

![Enabling Developer Mode in Claude Desktop](/docs/automated_screenshots/platform-claude-desktop-example_enable-developer-mode.webp)

## 3. Import the configuration

Open **Developer → Configure Third-Party Inference…**, then use the **Default** dropdown in the top-right to pick **Import configuration…** and select the file you downloaded.

![Opening Configure Third-Party Inference](/docs/automated_screenshots/platform-claude-desktop-example_configure-third-party-inference.webp)

![Importing the downloaded configuration profile](/docs/automated_screenshots/platform-claude-desktop-example_import-configuration.webp)

![Confirming the imported profile](/docs/automated_screenshots/platform-claude-desktop-example_import-configuration-confirm.webp)

The import fills the **Connection** form: provider **Gateway**, the base URL, the Gateway API key, and the `X-Archestra-Virtual-Key` custom header. Use **Test connection** to confirm the proxy answers before saving.

![Connection credentials populated from the profile](/docs/automated_screenshots/platform-claude-desktop-example_gateway-credentials.webp)

## 4. Apply and relaunch

Click **Apply Changes**. Claude Desktop must restart to start routing through the proxy.

![Relaunch prompt after applying changes](/docs/automated_screenshots/platform-claude-desktop-example_relaunch.webp)

After it reopens, the home screen shows you are running on **Gateway** — inference is now flowing through Archestra.

![Claude Desktop running on the Archestra gateway](/docs/automated_screenshots/platform-claude-desktop-example_gateway-active.webp)

## 5. Connect the MCP gateway

The managed server is imported but not yet authorized. Open **Settings → Connectors**, select the new `archestra-mcp-*` connector, and click **Connect**.

![The Archestra MCP connector before authorizing](/docs/automated_screenshots/platform-claude-desktop-example_connector-connect.webp)

Claude Desktop opens your browser to Archestra's consent screen. Sign in and **Allow** the `mcp` and `offline_access` scopes to finish the OAuth flow.

![Approving the gateway in the OAuth consent screen](/docs/automated_screenshots/platform-claude-desktop-example_oauth-consent.webp)

The connector then lists its tools with per-tool approval controls. Tighten or loosen these in Claude Desktop; the gateway still enforces your Archestra permissions on every call.

![The connected gateway with its tools and permissions](/docs/automated_screenshots/platform-claude-desktop-example_connector-tools.webp)

## Done

Start a Cowork task. Inference runs through your proxy and tool calls go through the gateway as you — billed, traced, and policy-checked along the way.

![A Cowork task running through Archestra](/docs/automated_screenshots/platform-claude-desktop-example_first-task.webp)
