---
title: How to unblock a shopper
category: Checkout Bot Shield
type: how-to
audience: site owners
---

# How to unblock a shopper

A blocked shopper can check out again when their oldest counted attempt is 5 minutes old. If they cannot wait, you can unblock them through a connected AI assistant.

## Before you start

You need these items:

- WordPress 6.9 or later. Older versions do not have the Abilities API that the AI tools use.
- An AI assistant that is connected to your site. See [How to connect an AI assistant](how-to-connect-an-ai-assistant.md).
- A WordPress account with the `manage_woocommerce` or `manage_options` capability. Administrators and Shop Managers have one of them.

## Find the shopper

You can name a shopper in two ways:

- By IP address. Ask the shopper for it. They can search "what is my IP" in their web browser.
- By shopper ID. This is the `session_hash` value in a Checkout Bot Shield log entry. See [How to see blocked checkout attempts](how-to-see-blocked-checkout-attempts.md).

If you have neither, ask the assistant to list the blocked shoppers:

```text
Which shoppers is Checkout Bot Shield blocking right now?
```

The list shows each shopper ID and the seconds until that shopper can try again. If your site uses a persistent object cache, the list is not available. Then you must name one shopper at a time.

## Unblock one shopper

1. Open your connected AI assistant.
2. Replace the placeholder in one of these prompts, then send it:

```text
Use Checkout Bot Shield to unblock the shopper with IP address [shopper IP address].
```

```text
Use Checkout Bot Shield to unblock the shopper with shopper ID [shopper ID].
```

3. Ask the assistant for the block status of that shopper. The answer must say that the shopper is not blocked.

```text
Is Checkout Bot Shield blocking the shopper with IP address [shopper IP address]?
```

Shoppers on an IPv6 network share one counter for the first half of the address, the /64 network. If you unblock one IPv6 address, you also unblock the other shoppers on that network.

## Unblock everyone

1. Open your connected AI assistant.
2. Send this prompt:

```text
Use Checkout Bot Shield to unblock all shoppers now.
```

Unblocking clears the recent checkout attempts. New attempts count toward the normal limit again. The plugin writes each unblock request to the `cbshield-` log with your WordPress user ID.
