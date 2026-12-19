---
title: How to connect an AI assistant
category: Filterable Post Gallery Block
type: how-to
audience: site owners
---

# How to connect an AI assistant

You can connect an AI app to your site so that it can preview galleries, clear the gallery cache, and make shop pages. The app connects through MCP (Model Context Protocol, a standard way for AI apps to work with a site).

Before you start, make sure that you have these things:

- An administrator account.
- A site address that starts with `https://`. If your site does not have one, ask your host to turn on SSL.
- One of these AI apps: VS Code, Cursor, Claude Code, ChatGPT Desktop, or Claude Desktop.

## Connect the app

1. In your WordPress admin, click Pluximo in the left menu.
2. Click the Connect AI tab.
3. If you see Install and activate MCP Adapter, click it. The page reloads. If you see Activate MCP Adapter, click it.
4. Under the tab description, click the Connect AI button.
5. Find the section for your AI app, and do the steps in that section.

![The Connect AI tab with the Connect AI button and the Connected AI apps list](../images/connect-ai-tab.png)

Do step 5 before you leave the page. The page shows the links and the keys one time only. If you leave the page first, disconnect and connect again.

Keep the links and the keys private. They give access to your site.

The AI app acts as your user account. It can use only the MCP connection of your site, not other parts of the WordPress REST API.

## Test the connection

1. Open a new chat in your AI app.
2. Ask: "Preview the gallery for my posts."

If the assistant shows a list of your posts, the connection works.

## Disconnect an app

1. Go to `Pluximo > Extensions & Support`.
2. Click the Connect AI tab.
3. In the Connected AI apps list, click Disconnect next to the app.

## If the tab shows a warning

- "Your site must use a secure address (https://)": ask your host to turn on SSL, then reload the tab.
- "Application passwords are turned off for your account": a security plugin or your host turned them off. Ask your site admin to turn them on.
- "Your account cannot add plugins": ask a site admin to install and activate the MCP Adapter plugin.

## Related pages

- [How to manage galleries with an AI assistant](how-to-manage-galleries-with-an-ai-assistant.md)
