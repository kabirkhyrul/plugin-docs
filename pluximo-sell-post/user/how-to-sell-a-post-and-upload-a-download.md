---
title: How to sell a post and upload a download
category: Pluximo Sell Post
type: how-to
audience: site owners
---

# How to sell a post and upload a download

Follow these steps to sell a post and upload a download in Pluximo Sell Post so buyers can pay with Paddle and receive a protected ZIP file automatically.

## How do I sell a post and upload a download?

You connect a post to a Paddle price in the block editor, then upload the ZIP file in the Sell Post admin screen.

1. In Paddle, go to **Catalog > Products**, open your product, and copy the **Price ID** from the **Prices** section. It starts with `pri_`. Do not copy the product ID (`pro_`).
2. In WordPress, open the post or page you want to sell.
3. Click **+** to add a block and choose **Buy Now Button**.
4. In the block sidebar under **Paddle**, paste the **Price ID**.
5. Optional: click the button text in the editor to change the label from **Buy now** to your own text.
6. Save or publish the post.
7. Go to **Pluximo > Sell Post** and scroll to **Products**.
8. Find your post in the table and click **Upload ZIP**.
9. Choose the `.zip` file buyers should download after payment.
10. Preview the post and verify that the **Buy now** button appears.

The button appears on the front end only when a valid client-side token is saved in **Pluximo > Sell Post** and the price ID is valid.

## How do I replace a product's ZIP file?

When you release a new version of your download, replace the ZIP file in place. Existing active license keys automatically download the new file.

1. Go to **Pluximo > Sell Post** and scroll to **Products**.
2. In the row for your post, click **Replace ZIP**.
3. Choose the new `.zip` file.

Sell Post saves the new file and removes the old file unless another post uses it.

## How does Pluximo Sell Post protect paid files?

Visitors cannot guess the direct URL to your uploaded ZIP files or download them without an active license key.

- Every uploaded ZIP is stored with an unguessable secret name and a server-side guard so direct links fail.
- In **Pluximo > Sell Post > Paddle**, check **Paid files safe from direct download**. It should show **Protected**.
- If it shows **Action needed**, re-upload the ZIP from **Products** so Sell Post replaces any unprotected copy.

## What do buyers see on the product post?

- **Visitors who have not bought the post** see the **Buy now** button. Clicking it opens the Paddle checkout overlay.
- **After checkout finishes**, the button area updates automatically to show the buyer's license key and a **Download** button.
- **Logged-in buyers who already own an active license for that post** see their license key and **Download** button instead of the **Buy now** button.

## Related

- [Get started with Pluximo Sell Post](get-started-with-pluximo-sell-post.md)
- [How to show a customer purchases page](how-to-show-a-customer-purchases-page.md)
- [Pluximo Sell Post settings and blocks reference](settings-and-blocks-reference.md)
