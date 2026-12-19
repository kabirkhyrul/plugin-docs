---
title: How to connect an AI assistant
category: Checkout Bot Shield
type: how-to
audience: site owners
---

# How to connect an AI assistant

You can connect an AI app to your site from the Pluximo menu. The app can then tell you which shoppers are blocked and unblock them.

## Before you start

You need these items:

- WordPress 6.9 or later.
- A site address that starts with `https://`.
- An Administrator account. The Connect AI tab needs the `manage_options` capability.
- One of these AI apps: VS Code, Cursor, Claude Code, ChatGPT Desktop, or Claude Desktop.

## Connect the app

1. In your WordPress dashboard, go to `Pluximo > Extensions & Support`.
2. Click the Connect AI tab.
3. If the tab asks for the MCP Adapter plugin, click Install and activate MCP Adapter. If the plugin is installed already, the button says Activate MCP Adapter. The page reloads when it is done.
4. Click Connect AI.
5. Follow the steps on the screen for your AI app.
6. In your AI app, ask: "List the tools you can use on my WordPress site."

<!-- Screenshot: the Connect AI tab after a click on Connect AI. Highlight the one-time warning and the VS Code steps. -->

Do not leave the page before you finish step 5. The tab shows the connection links only once. If you leave, disconnect and connect again.

Keep the links private. Anyone with them can use your site with your account.

## Make sure that the connection works

1. In your AI app, send this prompt:

```text
Is Checkout Bot Shield blocking the shopper with IP address 203.0.113.10?
```

2. Make sure that the answer says whether that address is blocked.

If the app cannot find the Checkout Bot Shield tools, see [How to fix common problems](how-to-fix-common-problems.md#the-ai-assistant-cannot-find-checkout-bot-shield).

## Disconnect an app

1. Go to `Pluximo > Extensions & Support` and click the Connect AI tab.
2. In the Connected AI apps table, find the connection. Its name starts with `Pluximo AI` and ends with the date and time that you made it.
3. Click Disconnect in that row.

The app loses access to your site at once.
