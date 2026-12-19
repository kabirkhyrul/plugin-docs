---
title: How to see blocked checkout attempts
category: Checkout Bot Shield
type: how-to
audience: site owners
---

# How to see blocked checkout attempts

Checkout Bot Shield records blocked checkout attempts and AI assistant unblock requests in the WooCommerce logs.

## How do I view blocked checkout attempts?

1. In your WordPress dashboard, go to `WooCommerce > Status > Logs`.
2. Find the log files whose names start with `cbshield-`. WooCommerce starts a new file each day.
3. Open the file for the day that you want to see.

<!-- Screenshot: the WooCommerce Logs screen with the list of cbshield- files. Highlight one file name. -->

## What the entries mean

Each entry has a message and a list of details:

| Message | Level | When it appears |
| --- | --- | --- |
| `CBShield: Session blocked due to velocity threshold` | Warning | The plugin blocked a checkout attempt. |
| `CBShield: Unblock request completed` | Notice | An AI assistant unblocked one shopper or all shoppers. |
| `CBShield: Unblock request failed` | Warning | An unblock request from an AI assistant did not work. |

Each entry includes a 64-character shopper ID made from the shopper's IP address. Copy that full value if you want to [unblock that shopper](how-to-unblock-a-shopper.md).

If you see no `cbshield-` files, the plugin has not blocked anyone yet. For other causes, see [How to fix common problems](how-to-fix-common-problems.md#no-cbshield-log-files).
