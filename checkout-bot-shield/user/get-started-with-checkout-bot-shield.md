---
title: Get started with Checkout Bot Shield
category: Checkout Bot Shield
type: tutorial
audience: site owners
---

# Get started with Checkout Bot Shield

Follow this tutorial to get started with Checkout Bot Shield, watch it block a fourth checkout attempt, and find the entry in your WooCommerce logs. It takes about 10 minutes.

## What do you need to get started with Checkout Bot Shield?

You need these items:

- WordPress 6.5 or later and PHP 8.2.35 or later.
- WooCommerce 8.0 or later, installed and active.
- A product that you can buy on your own store.
- A payment method that does not charge money, for example Cash on delivery.

If your store has no such payment method, turn on Cash on delivery in `WooCommerce > Settings > Payments`. You can turn it off again at the end.

## Step 1: Activate the plugin

1. In your WordPress dashboard, go to `Plugins > Add New Plugin`.
2. Click Upload Plugin and choose the Checkout Bot Shield ZIP file.
3. Click Install Now.
4. When the install finishes, click Activate Plugin.

Protection starts at once. There is nothing to set up.

## Step 2: Place three test orders

The plugin counts each checkout attempt from your internet address, also called an IP address. Three attempts in 5 minutes are allowed.

1. Open your shop in a browser.
2. Add the product to the cart and go to the checkout page.
3. Fill in the form, choose Cash on delivery, and place the order.
4. Do steps 2 and 3 two more times.

You now have three orders. Do the next step within 5 minutes of the first order.

## Step 3: Try a fourth time

1. Add the product to the cart again and go to the checkout page.
2. Fill in the form and place the order.

The checkout shows this message:

```text
Too many checkout attempts. Please try again later.
```

WooCommerce does not create a fourth order.

<!-- Screenshot: the checkout page with the "Too many checkout attempts" error notice. Highlight the notice. -->

## Step 4: Find the blocked attempt in the log

1. In your dashboard, go to `WooCommerce > Status > Logs`.
2. Open the log file whose name starts with `cbshield-`.

The file has a warning with the text `CBShield: Session blocked due to velocity threshold`.

<!-- Screenshot: the WooCommerce Logs screen with the cbshield- log file selected. Highlight the warning line. -->

## Step 5: Clean up

1. Go to `WooCommerce > Orders`.
2. Move the three test orders to the trash.
3. If you turned on Cash on delivery for this test, turn it off in `WooCommerce > Settings > Payments`.

Wait 5 minutes before you place a real order from the same network. After that, the plugin lets you check out again.

## Next steps

- [How to unblock a shopper](how-to-unblock-a-shopper.md) without a 5-minute wait.
- [How to set up the plugin behind a CDN or proxy](how-to-set-up-the-plugin-behind-a-cdn-or-proxy.md), if your site uses one.
- [Checkout protection reference](checkout-protection-reference.md) for the full list of rules.
