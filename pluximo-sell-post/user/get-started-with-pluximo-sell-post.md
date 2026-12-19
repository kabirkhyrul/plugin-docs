---
title: Get started with Pluximo Sell Post
category: Pluximo Sell Post
type: tutorial
audience: site owners
---

# Get started with Pluximo Sell Post

Follow this tutorial to get started with Pluximo Sell Post, connect a Paddle sandbox account, add a Buy Now button to a post, and complete your first test purchase. It takes about 15 minutes.

## What do you need to get started with Pluximo Sell Post?

You need these items:

- WordPress 7.1 or later and PHP 8.2.35 or later.
- An administrator account on your WordPress site.
- A free Paddle Sandbox account with one product and one price.
- A ZIP file to deliver to buyers.

Sandbox and Live are separate Paddle accounts. Always finish one test purchase in Sandbox before you switch to Live.

## Step 1: Install and activate the plugin

1. In your WordPress admin, go to **Plugins > Add New Plugin**.
2. Click **Upload Plugin** and choose the Pluximo Sell Post ZIP file.
3. Click **Install Now**, then click **Activate Plugin**.

Activation adds **Pluximo > Sell Post** to your WordPress menu and creates a protected folder for your downloadable files.

## Step 2: Connect your Paddle Sandbox account

1. Go to **Pluximo > Sell Post**.
2. Under **Paddle**, turn on **Use the sandbox environment**.
3. Open your Paddle Sandbox account and go to **My account > Settings > Authentication > API keys > New API key**.
4. Give the API key these permissions:
   - **Customer: Read**
   - **Transaction: Read**
   - **Client-side token: Write**
   - **Notification setting: Write**
   - **Checkout settings: Write**
5. Copy the new API key. Paddle shows it only once.
6. Back in WordPress, paste the key into **API key** and click **Save changes** at the bottom of the page.
7. Click **Set up automatically**. Sell Post creates your client-side token, webhook destination, webhook secret key, and default payment link in Paddle.
8. Click **Test connection**. Both **Customer: Read** and **Transaction: Read** must pass.

## Step 3: Verify the webhook

Paddle notifies your site whenever a payment or refund finishes.

1. In Paddle Sandbox, open **Events > Notifications** and send a test event to your new Sell Post destination, or wait until Step 6 when you place a test purchase.
2. Reload **Pluximo > Sell Post** and check that the webhook status shows **Verified**.

## Step 4: Add a Buy Now button and upload your ZIP

1. Create a new post or open an existing post in the WordPress block editor.
2. Add the **Buy Now Button** block.
3. In the block sidebar under **Paddle**, paste your Sandbox **Price ID**. A valid price ID starts with `pri_`.
4. Click **Save** or **Publish**.
5. Go to **Pluximo > Sell Post** and find your post under **Products**.
6. Click **Upload ZIP** and choose the ZIP file buyers should receive.
7. Preview the post and check that the **Buy now** button appears.

## Step 5: Test email delivery

1. In the **Getting Started** checklist at the top of **Pluximo > Sell Post**, go to step 4 (**Test email delivery**).
2. Click **Send test email**. WordPress sends a test message to your administrator email address.
3. Check your inbox and spam folder, then check **It arrived**.

If no email arrives, see [How to test and fix email delivery](how-to-test-and-fix-email-delivery.md) before you take real payments.

## Step 6: Complete a sandbox purchase

1. Open your product post in a browser (use a private window if you want to see the guest buyer experience).
2. Click **Buy now**. The Paddle checkout overlay opens.
3. Pay with test card `4242 4242 4242 4242`, any future expiry date, and security code `100`.
4. Wait a few seconds after checkout finishes. The button area switches to your new license key and a **Download** button.
5. Check **Pluximo > Sell Post > Licenses** to confirm the new license appears.
6. Check your inbox for the license email and click the download link to verify the ZIP downloads.

## Next steps

- [How to connect Paddle and go live](how-to-connect-paddle-and-go-live.md) when you are ready to accept real payments.
- [How to show a customer purchases page](how-to-show-a-customer-purchases-page.md) so logged-in buyers can view all their keys in one place.
- [How to manage licenses and refunds](how-to-manage-licenses-and-refunds.md) to search, revoke, restore, or resend keys.
