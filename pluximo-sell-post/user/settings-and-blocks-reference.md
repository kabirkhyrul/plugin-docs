---
title: Pluximo Sell Post settings and blocks reference
category: Pluximo Sell Post
type: reference
audience: site owners
---

# Pluximo Sell Post settings and blocks reference

This reference lists all Pluximo Sell Post settings and blocks in the WordPress admin screen and block editor.

## What are the Pluximo Sell Post settings and blocks?

You manage store settings, products, and licenses on one admin screen under **Pluximo > Sell Post** (requires an administrator account). You place two blocks on your pages and posts: **Buy Now Button** and **My Purchases**.

## Getting Started checklist

The checklist at the top of **Pluximo > Sell Post** tracks six setup milestones. You can close it with **Close checklist** and reopen it anytime. Switching from Sandbox to Live reopens the checklist automatically so you can verify your live account.

| Step | What Sell Post checks | Confirmed by |
| --- | --- | --- |
| 1. Connect Paddle | Client-side token saved, API key saved, and **Test connection** passed | Automatic |
| 2. Verify the webhook | Webhook secret key saved and a signed event received from Paddle | Automatic |
| 3. Set up your first product | Buy Now Button block added, price ID entered, ZIP uploaded, and page previewed | Automatic + manual checkbox |
| 4. Test email delivery | Test email sent and arrived in your inbox | Manual checkbox |
| 5. Make a sandbox purchase | License created in **Licenses**, license email arrived, and ZIP downloaded | Automatic + manual checkboxes |
| 6. Go live | Sandbox off, live token and API key passing **Test connection**, default payment link set, live webhook verified, and live price IDs checked | Automatic + manual checkbox |

## Paddle settings

| Setting or control | Purpose |
| --- | --- |
| **Use the sandbox environment** | Switches between your Paddle Sandbox and Paddle Live accounts. Default: off. |
| **API key** | Connects WordPress to Paddle. Never shown again after saving. Requires **Customer: Read** and **Transaction: Read**; add **Client-side token: Write**, **Notification setting: Write**, and **Checkout settings: Write** to use **Set up automatically**. |
| **Set up automatically** | Creates your client-side token, webhook destination and secret key, and default payment link in Paddle using the saved API key. |
| **Test connection** | Checks **Customer: Read**, **Transaction: Read**, and your default payment link against the saved environment. |
| **Webhook status** | Shows **Verified** with the last signed event type and time, or **Check needed** whenever the environment or webhook secret changes. |
| **Client-side token** (Manual setup) | Opens the Paddle checkout overlay (`test_` for Sandbox, `live_` for Live). |
| **Webhook URL** (Manual setup) | The destination URL to paste into Paddle if you create the webhook by hand. |
| **Webhook secret key** (Manual setup) | Verifies Paddle webhook signatures (`pdl_ntfset_…`). Never shown again after saving. |
| **Paid files safe from direct download** | Shows **Protected** when uploaded ZIPs are guarded from direct links, or **Action needed** if an unprotected file is present. |
| **Save changes** / **Discard changes** | Appears in the bottom bar when you have unsaved edits. |

## Products table

The **Products** table lists every post or page that has a **Buy Now Button** block or a configured Paddle price.

| Column | What it shows |
| --- | --- |
| **Post** | Post title (links to the editor) and post status if not published. |
| **Price IDs** | All Paddle price IDs found on that post, or **No price**. |
| **Download file** | Uploaded ZIP file name, **Found** or **Missing** badge, and **Upload ZIP** / **Replace ZIP** button. |
| **Sites per license** | Maximum sites allowed per license for new purchases (default `1`). |
| **Sold** | Total number of licenses issued for that post. |

## Licenses table

The **Licenses** table displays the newest 100 licenses and supports searching by buyer email, license key, or Paddle transaction ID.

| Column | What it shows |
| --- | --- |
| **License key** | Generated license key and Paddle transaction ID. |
| **Product** | Link to edit the product post. |
| **Buyer** | Buyer email address from Paddle. |
| **Status** | **Active** or **Revoked**. |
| **Sites** | Active site count out of the license's site limit, plus each active domain. |
| **Created** | Local date and time the license was issued. |
| **Email** | **Sent**, **Failed**, or **Not recorded**, plus the last send time. |
| **Action** | **Revoke** or **Restore**, plus **Resend email** for active licenses. |

## Blocks

### Buy Now Button

| Option | Default | Description |
| --- | --- | --- |
| **Price ID** | Empty | Paddle price ID (`pri_…`) in the **Paddle** sidebar panel. |
| **Button label** | `Buy now` | Editable directly on the button in the block editor. |

On the front end, the block hides itself if no client-side token is saved or the price ID is invalid. For logged-in buyers who already hold an active license for that post, it shows their license key and **Download** button instead.

### My Purchases

The **My Purchases** block has no configuration options. It shows a login link for logged-out visitors, a message if the user has no purchases, or a table of the logged-in user's licenses and download links.

## Related

- [Get started with Pluximo Sell Post](get-started-with-pluximo-sell-post.md)
- [How to connect Paddle and go live](how-to-connect-paddle-and-go-live.md)
- [How to fix common Pluximo Sell Post problems](how-to-fix-common-problems.md)
