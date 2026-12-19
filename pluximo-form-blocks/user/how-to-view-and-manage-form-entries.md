---
title: How to view and manage form entries
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to view and manage form entries

An entry is one message that a visitor sent with a form. Your site saves each entry in its own database table. You need an administrator account to see entries.

## Open the entry list

1. In your WordPress admin, go to **Pluximo > Form Blocks**.
2. Open the **Form Entries** tab.

The list shows the newest entries first. To show only some entries, click **All**, **Unread**, or **Read** above the list. To find an entry, type a word in **Search entries...**.

If a visitor sends a message while the screen is open, click **Refresh Data** to load it.

![The Form Entries tab with three unread entries](../images/form-entries-tab.png)

## Read one entry

1. In the row of the entry, click the **⋯** (Actions) button.
2. Click **View Details**.

![The Actions menu with View Details, Mark as Read, and Delete](../images/entries-actions-menu.png)

The **Submission Details** window shows each field that the visitor filled in. It also shows the date, the form ID, and the email address. To close it, click **Close**.

![The Submission Details window for one entry](../images/entry-details.png)

## Mark entries as read or unread

To change one entry, click the **⋯** (Actions) button in its row, then click **Mark as Read** or **Mark as Unread**.

To change many entries:

1. Select the checkbox of each entry.
2. Click **Mark Read** or **Mark Unread** above the list.

![Two selected entries with the Mark Read, Mark Unread, and Delete buttons](../images/entries-bulk-actions.png)

## Delete entries

Do not delete an entry that you want to keep. You cannot restore a deleted entry.

1. In the row of the entry, click the **⋯** (Actions) button.
2. Click **Delete**.
3. When the site asks "Are you sure you want to delete this entry?", click **OK**.

To delete many entries, select their checkboxes and click **Delete** above the list. Then click **OK** to confirm.

## Export entries

1. Click **Export** above the list.
2. Click **Download CSV**, **Download JSON**, or **Copy CSV to Clipboard**.

![The Export menu](../images/entries-export-menu.png)

A CSV file opens in Excel, Numbers, or Google Sheets.

## What happens to entries when you delete the plugin

If you delete Pluximo Form Blocks on the **Plugins** screen, WordPress also deletes the entries table. Export your entries first if you want to keep them. Deactivating the plugin does not delete entries.

## Related

- [How to delete old entries automatically](how-to-delete-old-entries-automatically.md)
- [How to set up email alerts](how-to-set-up-email-alerts.md)
