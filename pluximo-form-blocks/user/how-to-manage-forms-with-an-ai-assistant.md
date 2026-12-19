---
title: How to manage forms with an AI assistant
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to manage forms with an AI assistant

You can ask an AI app to make forms, change forms, and read entries for you. Examples of AI apps are VS Code, Cursor, Claude Code, ChatGPT Desktop, and Claude Desktop.

The AI app connects to your site through MCP Adapter, a free plugin from WordPress.org. MCP is the way that AI apps talk to other software.

Before you start, you need these items:

- An administrator account.
- A site address that starts with `https://`. If your site does not have one, ask your host to turn on SSL.
- Application passwords turned on for your account. Some security plugins turn them off.

## Connect your AI app

Do these steps one time for each AI app.

1. In your WordPress admin, click **Pluximo** in the left menu.
2. Open the **Connect AI** tab.
3. If you see **Install and activate MCP Adapter** or **Activate MCP Adapter**, click it.
4. Click **Connect AI**.
5. Follow the steps for your AI app on the screen. For example, click **Add to VS Code** or **Add to Cursor**.

![The Connect AI tab with the Connected AI apps list](../images/connect-ai-tab.png)

Do step 5 right away. The screen shows the links one time only. If you leave the page first, disconnect and connect again. Keep the links private, because they give access to your site.

## Make a form

1. In your AI app, describe the form in plain words. For example: "Create a contact form with name, email, phone and message. Make the message required."
2. The assistant makes a new draft page with the form. Visitors cannot see a draft.
3. In your WordPress admin, go to **Pages** and open the new draft.
4. If the form looks right, click **Publish**.

If you use Elementor, ask for an Elementor form. For example: "Create an Elementor contact form with name, email and message." Open the draft in Elementor and publish it. The form does not take messages until you publish the page.

## Other things that you can ask

- "List all my forms."
- "Add a Department dropdown with Sales, Support and Billing to my contact form."
- "Summarize the messages from this week."
- "How many unread messages do I have?"
- "Mark the last three messages as spam."
- "Move this message to the trash."

## Changes that need two steps

Some changes remove data. For these changes, the assistant first gets a preview. Then it must ask again to make the change.

- When the assistant changes a form, the preview lists the fields that the change removes.
- When the assistant deletes an entry, the preview shows the entry.

Ask the assistant to show you the preview before it continues. A deleted entry cannot be restored. To keep a copy, ask the assistant to move the entry to the trash.

## Privacy

When you ask about entries, the AI service gets what your visitors sent, such as names, email addresses, and messages. The plugin adds a note about this to the privacy policy guide in **Settings > Privacy**.

## Disconnect an AI app

1. Go to **Pluximo** and open the **Connect AI** tab.
2. In the **Connected AI apps** list, click **Disconnect** next to the app.

## Related

- [AI abilities reference](../developer/ai-abilities-reference.md)
