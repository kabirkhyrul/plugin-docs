---
title: How to show a customer purchases page
category: Pluximo Sell Post
type: how-to
audience: site owners
---

# How to show a customer purchases page

Add the My Purchases block to any page to show a customer purchases page where logged-in buyers can view their license keys, check site activations, and download their files again.

## How do I show a customer purchases page?

1. In your WordPress admin, go to **Pages > Add New Page** (or open an existing account page).
2. Give the page a title such as **My Purchases**.
3. Click **+** to add a block and choose **My Purchases**.
4. Click **Publish** or **Save**.
5. Optional: add the page to your site's navigation menu so buyers can find it easily.

## What does the My Purchases block display?

What visitors see depends on whether they are logged in:

- **Logged-out visitors** see a **Log in to see your purchases.** link that signs them in and brings them back to the same page.
- **Logged-in users with no purchases** see **You have no purchases yet.**
- **Logged-in buyers** see a table of their purchases, newest first, with these columns:
  - **Product**: link to the post they bought.
  - **License key**: their license key.
  - **Status**: **Active** or **Revoked**.
  - **Sites**: active sites out of the maximum allowed sites (for example, `1 / 1`).
  - **Download**: a **Download** link for active licenses. Revoked licenses have no download link.

## Which purchases appear for a logged-in buyer?

Sell Post links a purchase to a WordPress user account at the time of purchase:

- If the buyer was logged in during checkout, the license is linked to their account.
- If the buyer checked out while logged out using an email address that already belonged to a WordPress account on your site, the license is linked to that account.
- If a buyer creates a new WordPress account *after* buying, their earlier purchase does not automatically appear on **My Purchases**. This prevents someone else from registering with a buyer's email address to steal their license key. Those buyers can still use the license key and download link from their email, or you can resend the email from **Pluximo > Sell Post > Licenses**.

## Related

- [How to sell a post and upload a download](how-to-sell-a-post-and-upload-a-download.md)
- [How to manage licenses and refunds](how-to-manage-licenses-and-refunds.md)
- [Pluximo Sell Post settings and blocks reference](settings-and-blocks-reference.md)
