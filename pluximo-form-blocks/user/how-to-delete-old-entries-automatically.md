---
title: How to delete old entries automatically
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to delete old entries automatically

The plugin can delete entries after a fixed number of days. This keeps less personal data on your site, which helps with privacy laws such as GDPR. By default, the plugin keeps all entries.

Do not choose a short period if you need old messages. You cannot restore a deleted entry. Export the entries first if you want a copy. See [How to view and manage form entries](how-to-view-and-manage-form-entries.md#export-entries).

1. In your WordPress admin, go to **Pluximo > Form Blocks**.
2. Open the **Settings** tab.
3. Find the **Data Storage & Privacy** section.
4. In **Entry Retention Policy**, choose a period:
   - **Keep indefinitely**
   - **Delete after 30 days**
   - **Delete after 90 days**
   - **Delete after 180 days**
   - **Delete after 1 year**
5. Click **Save changes** at the bottom of the screen.

![The Data Storage & Privacy section with the Entry Retention Policy list](../images/settings-data-retention.png)

## When the plugin deletes entries

The plugin runs the cleanup one time each day with WP-Cron, the task scheduler of WordPress. Each run deletes up to 500 entries that are older than the period. The age of an entry starts on the day that the visitor sent it.

WP-Cron runs only when someone visits your site. On a site with few visitors, the cleanup can start late.

## Related

- [How to view and manage form entries](how-to-view-and-manage-form-entries.md)
- [Troubleshooting](troubleshooting.md)
