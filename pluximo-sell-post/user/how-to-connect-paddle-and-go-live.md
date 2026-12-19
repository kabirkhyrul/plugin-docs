---
title: How to connect Paddle and go live
category: Pluximo Sell Post
type: how-to
audience: site owners
---

# How to connect Paddle and go live

Learn how to connect Paddle and go live in Pluximo Sell Post so your site can open checkout overlays, verify webhooks, and issue licenses for real purchases. Paddle Sandbox and Paddle Live are separate accounts, so nothing carries over when you switch.

## How do I connect Paddle and go live in Sell Post?

Use **Set up automatically** for the fastest setup in either Sandbox or Live. It creates your client-side token, webhook destination, webhook secret key, and default payment link in one click.

1. In WordPress, go to **Pluximo > Sell Post**.
2. Under **Paddle**, set **Use the sandbox environment**:
   - Turn it **on** for Sandbox testing.
   - Turn it **off** when switching to Live.
3. In the matching Paddle account, go to **My account > Settings > Authentication > API keys > New API key**.
4. Give the key these permissions:
   - **Customer: Read** (required to read the buyer's email)
   - **Transaction: Read** (required to confirm payments and refunds)
   - **Client-side token: Write**, **Notification setting: Write**, and **Checkout settings: Write** (for automatic setup)
5. Copy the API key, paste it into **API key** in WordPress, and click **Save changes** at the bottom of the page.
6. Click **Set up automatically**.
7. Click **Test connection** and confirm that **Customer: Read** and **Transaction: Read** both pass.

Once saved, Sell Post never displays your API key or webhook secret key again. To replace either value later, paste the new value and click **Save changes**.

## How do I set up Paddle manually?

Use **Manual setup** only if you prefer not to grant Write permissions on your API key or if **Set up automatically** could not complete a step.

### Client-side token

1. In Paddle, go to **My account > Settings > Authentication > Client-side tokens > New client-side token**.
2. Copy the token. Sandbox tokens start with `test_`, and Live tokens start with `live_`.
3. In **Pluximo > Sell Post**, scroll to **Manual setup**, paste the token into **Client-side token**, and click **Save changes**.

### Webhook destination and secret key

1. In **Pluximo > Sell Post**, under **Manual setup**, click **Copy** next to **Webhook URL**.
2. In Paddle, go to **Events > Notifications > New destination**.
3. Paste the URL and select these three events:
   - `transaction.completed`
   - `adjustment.created`
   - `adjustment.updated`
4. Save the destination.
5. Click **⋯ > Edit destination** next to the destination and copy the **Secret key** (starts with `pdl_ntfset_`).
6. Back in WordPress, paste the secret into **Webhook secret key** and click **Save changes**.
7. Send a test event from Paddle or make a test purchase so the webhook status changes from **Check needed** to **Verified**.

### Default payment link

1. In Paddle, go to **Checkout > Checkout configuration**.
2. Set **Default payment link** to a page on your site, such as your homepage.

Without a default payment link, Paddle checkout fails with "Something went wrong." If your API key includes **Checkout settings: Read**, **Test connection** shows your current default payment link; otherwise it shows **Check in Paddle**.

## What must I do before going live?

Paddle Live requires domain approval and its own keys, webhook, and prices.

1. In your Live Paddle account, go to **My account > Settings > Website approval** and approve your domain.
2. Create your Live products and prices in **Catalog > Products**.
3. Create a Live API key with the permissions listed above.
4. In **Pluximo > Sell Post**, turn **off** **Use the sandbox environment**.
5. Paste your Live API key and click **Save changes**. Sell Post reopens the **Getting Started** checklist so you can confirm each live check.
6. Click **Set up automatically** (or fill in **Manual setup** with your Live client-side token, Live webhook secret key, and Live default payment link).
7. Click **Test connection** and verify your Live webhook with a test event.
8. Open every post that has a **Buy Now Button** block and replace the Sandbox price ID with the Live price ID.
9. In step 6 of the **Getting Started** checklist, check **Checked** next to **Buy Now blocks use live price IDs, not sandbox ones**.

## Related

- [Get started with Pluximo Sell Post](get-started-with-pluximo-sell-post.md)
- [How to sell a post and upload a download](how-to-sell-a-post-and-upload-a-download.md)
- [How to fix common Pluximo Sell Post problems](how-to-fix-common-problems.md)
