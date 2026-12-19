# Pluximo AI Editor troubleshooting

This Pluximo AI Editor troubleshooting guide lists the messages you may see. Find your message, then follow the fix.

## Messages in WordPress

### "The site needs HTTPS"

Your site address does not start with `https://`. Ask your host to turn on an SSL certificate, then make sure your WordPress Address and Site Address in **Settings > General** start with `https://`.

### "Setup requires HTTPS and all setup URLs on the same WordPress origin."

The plugin page must open on the same `https://` address as your site. Open the dashboard through your main site address, not through `http://`, a different domain, or a different port. Then click **Connect AI agent** again.

### "A setup file is missing or could not be verified."

A plugin file is missing or damaged. Reinstall the plugin from a fresh ZIP file, then try again.

### "WordPress did not return a valid setup code."

Reload the page and click **Connect AI agent** again. If it keeps happening, a security plugin or firewall may be blocking the request. Ask your host or developer to allow requests to `/wp-json/ai-bridge/v1/`.

### A license message on the plugin page

Activate your license or start your trial. The AI agent cannot connect or make changes without an active license or trial.

## Messages from your AI agent

### "not trusted to connect to ..."

You have not approved this folder yet. Follow [Approve your computer](05-approve-your-computer.md). If the message ends with "it was trusted for" another site, you approved this folder for a different site. Approve it again only if you meant to connect it to the new site.

### "plxai trust must be run by you in your own terminal, not by an agent"

Your agent tried to run the approval command. Run it yourself in Terminal. See [Approve your computer](05-approve-your-computer.md).

### "not trusted; nothing changed"

You did not type `yes`. Run the command again and type `yes` if the folder and site are correct.

### "is not a site ... lists"

On a multisite network, your agent asked to work on a site address that your main site does not list. Ask the agent to use one of the site addresses your main site lists. If your main site lists none, update Pluximo AI Editor on your network to the latest version.

### "Activate a Pluximo AI Editor license or trial" for one site in your network

That site has no license of its own, and your main site is not on a paid Agency plan. Do one of these:

1. Activate a license on that site, at **Pluximo > AI Editor** in its dashboard.
2. Move to the Agency plan, which covers every site in the network.

See [Which plan covers every site in my network?](03-install-and-activate.md).

### "key file .agents/wp-site-editor.curl not found" or HTTP 401

The connection key is missing, or **Disconnect AI agents** removed it. [Reconnect](09-disconnect-and-reconnect.md).

### The setup code expired or someone already used it

The setup message works once, for 10 minutes. Click **Connect AI agent** again and paste the new message.

### "... has mode ...; other users can read or change it"

Other users on your computer can read your key file, so the tool will not use it. If this is the key your agent saved during setup, run this in Terminal from your project folder:

```
chmod 600 .agents/wp-site-editor.curl
```

If you are not sure where the file came from, reconnect instead.

### "HTTP 403: Request to ... not allowed by policy"

Your AI agent's sandbox blocked the request to your site. Allow network access for your site in your agent's settings or when it asks.

### The agent says a firewall blocked a change with HTTP 403 or 406

A security plugin or your host's firewall blocked the request. The agent checks whether the site saved the change, then retries in a safer format. If it keeps failing, ask your host to allow requests to `/wp-json/ai-bridge/v1/` from your account.

### "file_edit_disabled"

Your site blocks theme file editing. The agent cannot change theme files. Ask your developer if you need this.

### The agent says a theme change was "not verified"

The plugin saved the change but could not load your home page to check it. Open your site and check that it works.

### The helper tool does not run on my computer

The included tool runs on Macs with Apple silicon. On other computers, you need a compatible build from a trusted source.

### The agent does not know how to edit my site in a new session

Tell your agent:

> Read .agents/skills/pluximo-ai-editor/SKILL.md and use it for site changes.

## Still stuck?

Contact Pluximo support and include the exact error message. Never send your connection key file or the setup message.
