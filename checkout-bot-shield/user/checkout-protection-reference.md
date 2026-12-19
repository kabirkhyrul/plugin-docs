---
title: Checkout protection reference
category: Checkout Bot Shield
type: reference
audience: site owners
---

# Checkout protection reference

Checkout Bot Shield applies fixed checkout protection rules with no settings screen. This page lists every rule it uses.

## What checkout protection limits apply?

| Rule | Value |
| --- | --- |
| Attempts allowed | 3 in any 5-minute period. A developer can change this limit in code. See [Hooks reference](../developer/hooks-reference.md). |
| Time window | 5 minutes (300 seconds). You cannot change it. |
| When an attempt stops counting | 5 minutes after it happened. |
| Blocked attempts | Do not count. A bot that keeps trying does not make its block longer. |
| Message to the shopper | `Too many checkout attempts. Please try again later.` |

The window moves with time. For example, a shopper makes attempts at 10:00, 10:01, and 10:02. The plugin blocks a fourth attempt until 10:05. At 10:05, one more attempt is allowed. The next block lasts until 10:06.

## Which checkout attempts count?

Every checkout request counts, whether the order succeeds or fails. A declined card counts. A successful order also counts.

| Checkout type | What counts |
| --- | --- |
| Block checkout | Each click on Place Order. |
| Block checkout, pay for an existing order | Each payment attempt for that order. |
| Classic checkout | Each order submit, with or without JavaScript. |
| Classic "pay for order" page | Each payment attempt. |

## How does the plugin tell shoppers apart?

| Address type | Who shares one counter |
| --- | --- |
| IPv4 | One full address. |
| IPv6 | All addresses in the same /64 network, the first half of the address. |

If the server gives no valid IP address for a request, the plugin does not limit that request. Behind a CDN or proxy, see [How to set up the plugin behind a CDN or proxy](how-to-set-up-the-plugin-behind-a-cdn-or-proxy.md).

## Where are the logs saved?

| Item | Value |
| --- | --- |
| Location | `WooCommerce > Status > Logs` |
| Log source | `cbshield` |
| File name start | `cbshield-` |

For the meaning of each entry, see [How to see blocked checkout attempts](how-to-see-blocked-checkout-attempts.md#what-the-entries-mean).

## What AI tools are included?

| Item | Value |
| --- | --- |
| Requirement | WordPress 6.9 or later and the MCP Adapter plugin. |
| Who can use them | Administrator and Shop Manager accounts. |
| What they do | List blocked shoppers, show the status of one shopper, unblock one shopper or everyone. |

## What does the plugin remove when you delete it?

When you delete the plugin from the Plugins screen, it removes its saved checkout counters and its unblock token. It does not remove its WooCommerce log files.
