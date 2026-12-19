---
title: How to fix common problems
category: Checkout Bot Shield
type: how-to
audience: site owners
---

# How to fix common problems

Use this guide to fix common problems with Checkout Bot Shield, including blocked shoppers, missing logs, and AI assistant errors.

## How do I fix common problems with checkout blocking?

### Many real shoppers are blocked at the same time

Your server probably sees one address for all shoppers. This happens behind a CDN or proxy that is not set up to pass the real address.

1. Do the steps in [How to set up the plugin behind a CDN or proxy](how-to-set-up-the-plugin-behind-a-cdn-or-proxy.md).
2. Until your host fixes it, [unblock everyone](how-to-unblock-a-shopper.md#unblock-everyone) when shoppers report the message.

### A real shopper is blocked after a declined card

This is how the plugin works. Each attempt counts, also a declined one.

1. Tell the shopper to wait 5 minutes and try again.
2. If they cannot wait, [unblock the shopper](how-to-unblock-a-shopper.md#how-do-i-unblock-a-shopper).

### Checkout is not limited at all

1. Make sure that WooCommerce and Checkout Bot Shield are both active.
2. Do the test in [Get started with Checkout Bot Shield](get-started-with-checkout-bot-shield.md#step-2-place-three-test-orders).
3. If the fourth attempt goes through, ask your host whether the server gets a valid visitor IP address. The plugin skips requests without one.

## How do I fix log and AI assistant problems?

### No cbshield log files

1. Make sure that the plugin blocked at least one attempt. The plugin writes nothing to the log until it blocks an attempt or gets an unblock request.
2. Go to `WooCommerce > Status > Logs` and open the log settings. Make sure that logging is on.
3. If WooCommerce keeps logs in the database, look for entries from Checkout Bot Shield instead of a file.

### The AI assistant cannot find Checkout Bot Shield

1. Make sure that your site runs WordPress 6.9 or later.
2. Make sure that the MCP Adapter plugin is active in `Plugins > Installed Plugins`.
3. Make sure that the account that you connected has the Administrator or Shop Manager role.
4. If you still have the problem, [disconnect the app and connect it again](how-to-connect-an-ai-assistant.md#disconnect-an-app).

### The AI assistant cannot list blocked shoppers

The assistant reports this message:

```text
This site keeps blocks in an object cache, which WordPress cannot list. Check one visitor at a time.
```

Your site uses a persistent object cache, for example Redis or Memcached. WordPress cannot list the items in that cache.

1. Get the IP address or the shopper ID of the shopper. See [Find the shopper](how-to-unblock-a-shopper.md#find-the-shopper).
2. Ask the assistant about that one shopper.

### The Connect AI tab shows a warning

| Warning starts with | What to do |
| --- | --- |
| "First, add the free MCP Adapter plugin" | Click the button under the warning. If you cannot, ask a site admin to install and activate MCP Adapter. |
| "Your site must use a secure address (https://)" | Ask your host to turn on SSL. Then open the tab again. |
| "Application passwords are turned off for your account" | A security plugin or your host turned them off. Ask your site admin to turn them on. |
