# How to disconnect and reconnect your AI agent

You can disconnect an AI agent from WordPress in one click and reconnect it at any time.

## Disconnect your AI agents

1. In WordPress, go to **Pluximo > AI Editor**.
2. Under **Stop access**, click **Disconnect AI agents**.
3. Click **OK** to confirm.

Every AI agent you connected with your WordPress account loses access right away. The page shows how many keys it removed.

### Other administrators

**Disconnect AI agents** only removes the keys on your account. If another administrator connected an AI agent, they must disconnect it from their own account. You can also remove their keys. Go to **Users**, edit their profile, and under **Application Passwords**, revoke the passwords whose names start with "Pluximo AI Editor".

### Turning off the plugin does not disconnect

If you deactivate or delete the plugin, the keys still work for the standard WordPress features they can reach. Disconnect first, then deactivate the plugin.

## Reconnect

Reconnect when:

- You disconnected and want to use your AI agent again.
- Your agent says the connection key is missing or no longer works.
- You want to connect a new project folder.

Follow these steps:

1. Go to **Pluximo > AI Editor** and click **Connect AI agent**.
2. Copy the new setup message and paste it into your AI agent.

If you reconnect the same folder to the same site, you do not need to approve your computer again. For a new folder, follow [Approve your computer](05-approve-your-computer.md).

## Remove the helper from your computer

To remove everything from your computer:

1. Disconnect in WordPress using the steps above.
2. Delete these from your project folder: `.agents/wp-site-editor.curl`, `.agents/plxai/`, `.agents/skills/pluximo-ai-editor/`, `.agents/skills/remove-ai-patterns/`, `.agents/skills/redesign-ai-ui/`, and `.agents/skills/seo-audit/`.
3. If you use Claude Code, also delete `.claude/skills/pluximo-ai-editor/`, `.claude/skills/remove-ai-patterns/`, `.claude/skills/redesign-ai-ui/`, and `.claude/skills/seo-audit/`.
4. To remove the approval as well, open `~/.config/plxai/trusted` and delete the line for this folder.
