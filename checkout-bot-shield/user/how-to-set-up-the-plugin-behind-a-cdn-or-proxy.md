---
title: How to set up the plugin behind a CDN or proxy
category: Checkout Bot Shield
type: how-to
audience: site owners
---

# How to set up the plugin behind a CDN or proxy

When your store runs behind a CDN or proxy, your server must pass each shopper's real IP address so Checkout Bot Shield can tell visitors apart. A CDN or proxy sits between shoppers and your server, for example Cloudflare. If your server sees only the proxy address, all shoppers look like one visitor, and 3 checkouts in 5 minutes block everyone.

The plugin reads only the address that your web server gives it. It does not read forwarded headers, because a bot can fake them. Your host must set up the server so that it passes the real shopper address.

## What should I ask my host behind a CDN or proxy?

1. Send this message to your hosting provider:

```text
I use the Checkout Bot Shield plugin. It tells visitors apart by their IP address. Please make sure that my site sees the real IP address of each visitor. If we use a CDN or proxy, please set it up so that visitors cannot fake their address.
```

2. Wait for your host to reply that the server sees the real address of each visitor.

## How do I test the result?

Do this test with two devices on two different networks. For example, use a computer on your office Wi-Fi and a phone on mobile data.

1. On the computer, place 4 test orders within 5 minutes. The fourth order must show "Too many checkout attempts. Please try again later."
2. Right after that, place a test order on the phone.
3. Make sure that the order on the phone goes through.

If the phone is also blocked, both devices look like one visitor to the plugin. Send the message to your host again and include the test result.

After the test, delete the test orders in `WooCommerce > Orders`.
