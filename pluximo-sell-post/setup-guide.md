# Sell Post setup guide

Stable URL: https://pluximo.com/docs/sell-post/setup/

Each heading below has a fixed anchor. The Getting Started checklist in **Pluximo > Sell Post** links to these anchors, so do not rename them.

## Paddle setup {#paddle-setup}

Sell Post takes payments through Paddle. Sandbox and Live are two separate Paddle accounts. Each has its own keys, products, prices, and webhooks.

1. Start in Sandbox. In **Pluximo > Sell Post**, turn on **Use the sandbox environment**.
2. In Paddle, go to **My account > Settings > Authentication**.
3. Create an **API key** with these permissions:
   - **Customer: Read** (required). Sell Post reads the buyer's email.
   - **Transaction: Read** (required). Sell Post confirms payments and refunds.
   - **Client-side token: Write**, **Notification setting: Write**, and **Checkout settings: Write** (recommended). These let **Set up automatically** create your client-side token, webhook destination, and default payment link. If you set those up by hand, you can add **Checkout settings: Read** (optional) so Sell Post can show your default payment link.
4. Paste the API key in **API key** and click **Save changes**. Paddle shows the key only once.
5. Click **Set up automatically** to create the client-side token, webhook destination, webhook secret key, and default payment link. If you prefer manual setup, create a **client-side token** in Paddle (sandbox tokens start with `test_`), paste it under **Manual setup > Client-side token**, and click **Save changes**.
6. Click **Test connection**. Both required permissions must show as passed.
7. Make sure your **default payment link** is set in Paddle under **Checkout > Checkout configuration** to a page on your site. Without it, checkout fails with "Something went wrong."

If Test connection says the key is for the other environment, you pasted a Live key in Sandbox, or a Sandbox key in Live. Sandbox keys contain `_sdbx`.

If the default payment link shows **Check in Paddle**, the key does not have Checkout settings: Read. The connection still works. Check the link in Paddle yourself.

## Webhooks {#webhooks}

Paddle tells your site about payments and refunds through a webhook.

If you clicked **Set up automatically**, Sell Post already created the destination and saved its secret key. To set it up by hand:

1. In Sell Post, under **Manual setup**, click **Copy** next to **Webhook URL**.
2. In Paddle, go to **Events > Notifications > New destination**.
3. Paste the URL and select these events:
   - `transaction.completed`
   - `adjustment.created`
   - `adjustment.updated`
4. Save the destination. Open **⋯ > Edit destination** and copy the **Secret key** (starts with `pdl_ntfset_`).
5. Paste the secret in **Webhook secret key** and click **Save changes**.
6. Send a test event from Paddle, or make a sandbox purchase.

Sell Post shows the last signed event and its time. It accepts only events with a valid signature.

You must check again after you switch between Sandbox and Live, or paste a new secret key. The status shows **Check needed** until a new signed event arrives.

## Product setup {#product-setup}

1. Open a post or page in the editor.
2. Add the **Buy Now Button** block.
3. Enter the Paddle **price ID**. It starts with `pri_`. Use a price from the same environment as your keys.
4. Save the post.
5. In **Pluximo > Sell Post > Products**, click **Upload ZIP** for that post. Buyers download this file.
6. Preview the page. Check that the Buy Now button shows.

## Email delivery {#email-delivery}

Sell Post emails each buyer their license key and download link. It sends through WordPress (`wp_mail()`).

1. In the checklist, click **Send test email**. The test goes to your admin email.
2. Check your inbox and spam folder. Confirm that it arrived.

If the email does not arrive, your host may block SMTP. Many hosts do. Install an email plugin that sends through an HTTPS API instead of SMTP, for example WP Mail SMTP or FluentSMTP, with a provider such as Brevo, Mailgun, Postmark, or SendGrid. Then send the test again.

In **Licenses**, the **Email** column shows the last send result for each license. Click **Resend email** to send an active license's original key and download link again.

"Sent" means WordPress handed the email to the mail system. It does not prove the email reached the inbox.

## Sandbox purchase {#sandbox-purchase}

1. Make sure Sandbox is on and steps 1 to 4 are done.
2. Open your product page and click Buy Now.
3. Pay with test card `4242 4242 4242 4242`, any future date, and security code `100`.
4. Check that a new license shows in **Licenses**.
5. Check that the license email arrived. Sell Post's email uses your site's mail setup. Paddle's own sandbox receipts go to your Paddle account email unless the buyer address is on your account's domain.
6. Click the download link in the email. Check that you get the ZIP.

## Refunds {#refunds}

When you refund a purchase in full in Paddle, Sell Post revokes its license. A revoked key stops downloads and fails license checks.

- A full refund or chargeback revokes the license.
- Several partial refunds that add up to the full total also revoke it.
- A smaller partial refund keeps the license active.

Sell Post learns about refunds from the `adjustment.created` and `adjustment.updated` events. Keep both on your webhook destination.

You can also revoke or restore a license by hand in **Licenses**.

## Going live {#going-live}

Live is a separate Paddle account. Nothing carries over from Sandbox.

1. In Paddle Live, approve your domain under **My account > Settings > Website approval**.
2. Create a live API key with the same permissions as in Sandbox.
3. Create your live products and prices.
4. In Sell Post, turn off **Use the sandbox environment**, paste the live API key, and click **Save changes**.
5. Click **Set up automatically** to create the live client-side token, webhook destination, webhook secret key, and default payment link. Or create them by hand in Paddle (live tokens start with `live_`, default payment link under **Checkout > Checkout configuration**, and notification destination with the same three events), paste them under **Manual setup**, and click **Save changes**.
6. Click **Test connection** again.
7. Verify the live webhook again by sending a test event or making a purchase.
8. Change the price ID in every Buy Now Button block to the live price ID.

After you switch to Live, the checklist asks you to recheck the credentials, default payment link, webhook, and live prices.
