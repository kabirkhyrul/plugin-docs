# AI agent WordPress permissions and safety

AI agent WordPress permissions match your own account. This page explains what the agent can change, what it can never see, which safety checks the plugin runs, and how to keep your key private.

## How do AI agent WordPress permissions work?

Your AI agent connects as the WordPress user who clicked **Connect AI agent**. It can only do what that user is allowed to do.

- To edit pages, posts, styles, and settings, the user must be an administrator.
- To edit theme files, the user must be allowed to edit themes. If your site turns off file editing in the dashboard, the agent cannot change theme files either.
- On a multisite network, only network administrators, also called super admins, can let the agent change site data.

The key only works with Pluximo AI Editor. It cannot use other parts of your site's connection system, so it cannot do more than this plugin allows.

## What can the AI agent never see or change?

These stay hidden from the agent at all times:

- Passwords, login sessions, and connection keys.
- API keys, license keys, and other secret codes. The agent sees `[redacted]` in their place.
- Payment settings and email delivery or SMTP settings.
- User roles and what each role is allowed to do.
- Your site address, admin email, active plugins, user registration setting, and default user role.

## How does the AI agent handle orders and customer data?

If you use WooCommerce, your agent cannot see or change orders, refunds, subscriptions, or customer details by default.

If you want your agent to work with orders for a short time:

1. Go to **Pluximo > AI Editor** in your WordPress dashboard.
2. Turn on **Orders and customers**.
3. Ask your agent for the change.
4. Turn **Orders and customers** off again when the work is done.

Even when this setting is on, the agent cannot create store API keys or see payment settings.

## What safety checks does the plugin add?

- **Drafts first.** The agent saves new pages and posts as drafts unless you ask it to publish them.
- **Confirmation before risky edits.** The agent asks before it publishes a new page, deletes anything, or changes a theme PHP file you did not name.
- **Theme PHP checks.** The plugin checks PHP syntax before saving. After saving, it loads your home page. If the site breaks, the plugin restores the old file.
- **Data change limits.** Before the agent changes or deletes data, it checks how many rows will change. The plugin blocks changes over 100 rows unless you ask for more.
- **Your site only.** The helper tool sends your key only to the site you approved, and only over HTTPS.
- **Valid pages.** The plugin refuses any edit that breaks the structure of a page.

## How do I keep my connection key private?

During setup, your agent saves a private key at `.agents/wp-site-editor.curl` in your project folder.

- Do not open, share, email, or upload this file.
- Do not commit it to Git. The agent tells Git to ignore it.
- If you think someone else has it, [disconnect](09-disconnect-and-reconnect.md) right away.

## Is my AI agent a separate service?

Yes. Your AI agent's company may process your site content to answer you. Read their data policy before you connect your site.

## Good habits

- Keep a recent backup of your site.
- Test big changes on a staging copy of your site first.
- Check the link your agent sends after each change.
- Disconnect AI agents you no longer use.

See also [What you can ask](07-what-you-can-ask.md) and [FAQ](11-faq.md).
