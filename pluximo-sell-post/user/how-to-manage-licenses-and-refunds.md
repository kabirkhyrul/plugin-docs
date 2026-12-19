---
title: How to manage licenses and refunds
category: Pluximo Sell Post
type: how-to
audience: site owners
---

# How to manage licenses and refunds

Use the Licenses table in WordPress to manage licenses and refunds, search for a buyer's key, resend a license email, or manually revoke and restore access.

## How do I manage licenses and refunds in WordPress?

1. In your WordPress admin, go to **Pluximo > Sell Post**.
2. Scroll to the **Licenses** section.

The table shows the newest 100 licenses. Each row shows the license key, Paddle transaction ID, product post, buyer email, status (**Active** or **Revoked**), active sites out of the site limit, creation time, and last email delivery status.

## How do I find a specific license?

1. Click the **Search by email, key, or transaction ID** box above the **Licenses** table.
2. Type part of the buyer's email address, license key, or Paddle transaction ID.
3. Click **Search**.

To see the full list again, clear the search box and click **Search**.

## How do I revoke or restore a license by hand?

Revoking a license blocks downloads and causes software license checks to fail. Restoring a license makes the same key work again.

1. Find the license in **Pluximo > Sell Post > Licenses**.
2. In the **Action** column, click **Revoke** (for an active license) or **Restore** (for a revoked license).

The status badge updates right away.

## How do I resend a buyer's license email?

If a buyer lost their email or had a temporary mail problem, you can send their original license key and download link again.

1. Find the license in **Pluximo > Sell Post > Licenses**.
2. Confirm the status is **Active** (revoked licenses cannot be resent).
3. Click **Resend email**.

The **Email** column updates with the new send time and shows **Sent** or **Failed**.

## How do Paddle refunds and chargebacks affect licenses?

When you refund a purchase in Paddle, Sell Post updates the license automatically using your Paddle webhook:

- **Full refund or chargeback**: Sell Post revokes the license automatically.
- **Combined partial refunds**: If multiple partial refunds add up to the full order total, Sell Post revokes the license.
- **Smaller partial refund**: The license stays **Active**.

Automatic revocation requires a verified webhook destination in Paddle subscribed to both `adjustment.created` and `adjustment.updated`.

## Related

- [How to test and fix email delivery](how-to-test-and-fix-email-delivery.md)
- [How to connect Paddle and go live](how-to-connect-paddle-and-go-live.md)
- [How to fix common Pluximo Sell Post problems](how-to-fix-common-problems.md)
