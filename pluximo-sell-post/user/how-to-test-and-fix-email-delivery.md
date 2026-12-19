---
title: How to test and fix email delivery
category: Pluximo Sell Post
type: how-to
audience: site owners
---

# How to test and fix email delivery

Use the built-in test email tool to test and fix email delivery so buyers receive their license key and download link right after checkout.

## How do I test and fix email delivery?

Sell Post sends license emails through WordPress's mail system. Run a test before you accept real payments.

1. In your WordPress admin, go to **Pluximo > Sell Post**.
2. Open the **Getting Started** checklist at the top of the page. (If it is closed, click the **Getting Started** button to reopen it.)
3. Under step 4 (**Test email delivery**), click **Send test email**.
4. WordPress sends a test message to your logged-in administrator email address.
5. Check your inbox and spam folder.
6. When the email arrives, check **It arrived**.

## What if the test email does not arrive?

Many web hosts block outgoing mail or send messages without proper authentication, which causes inbox providers to reject or hide them.

1. Install a WordPress email plugin that sends through an HTTPS email API, such as **WP Mail SMTP** or **FluentSMTP**.
2. Connect it to a transactional email provider such as **Brevo**, **Mailgun**, **Postmark**, or **SendGrid**.
3. Return to **Pluximo > Sell Post** and click **Send test email** again.
4. Confirm the message arrives in your inbox.

## How do I check whether a buyer's email was sent?

1. Go to **Pluximo > Sell Post** and scroll to **Licenses**.
2. Look at the **Email** column for the buyer's row:
   - **Sent**: WordPress handed the email to your mail system at the time shown. It does not guarantee the message reached the buyer's inbox rather than spam.
   - **Failed**: WordPress could not hand off the email. Fix your site's mail setup, then click **Resend email**.
   - **Not recorded**: No send status was saved for that license.

During Sandbox testing, Paddle's own receipt emails go to your Paddle account email unless the buyer email uses your Paddle account's domain. Sell Post's license email always uses your WordPress site's mail setup and goes to the buyer email entered at checkout.

## Related

- [Get started with Pluximo Sell Post](get-started-with-pluximo-sell-post.md)
- [How to manage licenses and refunds](how-to-manage-licenses-and-refunds.md)
- [How to fix common Pluximo Sell Post problems](how-to-fix-common-problems.md)
