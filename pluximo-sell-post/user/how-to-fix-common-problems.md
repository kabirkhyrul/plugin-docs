---
title: How to fix common Pluximo Sell Post problems
category: Pluximo Sell Post
type: how-to
audience: site owners
---

# How to fix common Pluximo Sell Post problems

Use this guide to fix common Pluximo Sell Post problems with Paddle setup, checkout buttons, webhooks, downloads, and buyer emails.

## How do I fix common Pluximo Sell Post problems with Paddle and checkout?

### The Buy Now button does not appear on the page

**Cause:** Sell Post hides the button when no client-side token is saved, or when the price ID is missing or not a valid Paddle price ID (`pri_…`).

**Fix:**
1. Open **Pluximo > Sell Post** and check that **Client-side token** under **Manual setup** is filled in and saved.
2. Open the post in the editor, select the **Buy Now Button** block, and confirm **Price ID** starts with `pri_` (not `pro_`).
3. Make sure the token, the price ID, and **Use the sandbox environment** all belong to the same Paddle account (Sandbox or Live).

### Checkout fails with "Something went wrong"

**Cause:** Your Paddle account does not have a default payment link set, your live domain is not approved, or your token and price ID come from different environments.

**Fix:**
1. In Paddle, go to **Checkout > Checkout configuration** and set **Default payment link** to a page on your site.
2. If you are in Live mode, go to **My account > Settings > Website approval** in Paddle Live and confirm your domain is approved.
3. Verify that **Use the sandbox environment**, your client-side token (`test_` or `live_`), and the block's price ID all match the same environment.

### Test connection says the API key is for the other environment

**Cause:** You pasted a Live API key while **Use the sandbox environment** is turned on, or a Sandbox key (containing `_sdbx`) while Sandbox is turned off.

**Fix:**
1. Either toggle **Use the sandbox environment** to match your key, or paste an API key from the selected Paddle account.
2. Click **Save changes**, then click **Test connection** again.

### Test connection says Paddle rejected the API key or could not reach Paddle

**Cause:** The API key is revoked, expired, or mistyped, or your server had a temporary network failure reaching Paddle.

**Fix:**
1. Create a fresh API key in Paddle under **My account > Settings > Authentication** with **Customer: Read** and **Transaction: Read**.
2. Paste it into **API key**, click **Save changes**, and run **Test connection**.
3. If your server could not reach Paddle, wait a minute and try again.

### Default payment link shows "Check in Paddle" or "Missing"

**Cause:** **Check in Paddle** means your API key does not have **Checkout settings: Read**, so Sell Post cannot read the link automatically. **Missing** means no default payment link is configured in Paddle.

**Fix:**
1. In Paddle, open **Checkout > Checkout configuration** and set **Default payment link** to your site's homepage.
2. Optional: add **Checkout settings: Read** to your API key and run **Test connection** again so Sell Post can display the link.

## How do I fix webhook, license, and download problems?

### Webhook status stays "Check needed"

**Cause:** Sell Post has not received a valid signed event for the current environment and webhook secret key. Changing between Sandbox and Live or saving a new secret resets this status.

**Fix:**
1. Confirm your Paddle notification destination points to the exact **Webhook URL** shown in **Pluximo > Sell Post**.
2. Confirm the destination includes `transaction.completed`, `adjustment.created`, and `adjustment.updated`.
3. Copy the destination's **Secret key** (`pdl_ntfset_…`), paste it into **Webhook secret key**, and click **Save changes**.
4. Send a test event from Paddle (your site must be reachable from the internet; local test sites need a tunnel).

### Buyer sees "Payment received, but your license key is not ready yet"

**Cause:** After checkout, Sell Post waits up to 60 seconds for the license to be created by the webhook or by checking Paddle directly. This message appears if the webhook did not arrive and Sell Post could not verify the transaction with Paddle in time.

**Fix:**
1. Run **Test connection** in **Pluximo > Sell Post** and confirm **Customer: Read** and **Transaction: Read** both pass.
2. Check **Pluximo > Sell Post > Licenses** using the buyer's transaction ID to see if the license arrived late.
3. If the license is there and active, click **Resend email** so the buyer gets their key and download link.

### Buyer cannot see a past purchase on the My Purchases page

**Cause:** Sell Post links a license to a WordPress account only at checkout time (when the buyer is logged in or uses an email that already matches an existing WordPress account). Creating a WordPress account *after* buying does not attach earlier purchases.

**Fix:**
1. Find the buyer's license in **Pluximo > Sell Post > Licenses** by searching their email or transaction ID.
2. Click **Resend email** so they receive their license key and direct download link again.

### Paid files status says "Action needed"

**Cause:** At least one file in the downloads folder does not have Sell Post's built-in guard and your web server allows direct downloads from that folder.

**Fix:**
1. In **Pluximo > Sell Post**, scroll to **Products**.
2. Click **Replace ZIP** (or **Upload ZIP**) for each affected product and upload the ZIP again. Sell Post saves the new copy behind its guard and deletes the unprotected copy.

### ZIP upload fails or says "Upload a .zip file"

**Cause:** The selected file is not a valid `.zip` archive, is larger than your server's maximum upload size, or your uploads folder is not writable.

**Fix:**
1. Compress the product into a standard `.zip` file smaller than the size shown in the error message.
2. If you see a message about not being able to save the file, ask your host to verify that WordPress's uploads directory is writable.

### License email does not arrive

**Cause:** Your server's default mail setup is blocked or filtered into spam.

**Fix:** Follow [How to test and fix email delivery](how-to-test-and-fix-email-delivery.md) to connect an HTTPS email plugin, then click **Resend email** in **Licenses**.

## Related

- [How to connect Paddle and go live](how-to-connect-paddle-and-go-live.md)
- [How to test and fix email delivery](how-to-test-and-fix-email-delivery.md)
- [How to manage licenses and refunds](how-to-manage-licenses-and-refunds.md)
