---
title: How to set up email alerts
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to set up email alerts

The plugin can send you an email each time a visitor sends a form. The email lists each field and its value, the form ID, the date, and the IP address of the visitor.

Email alerts are on by default. They go to the administration email address of your site, which you set in **Settings > General**.

## Change who gets the alerts

1. In your WordPress admin, go to **Pluximo > Form Blocks**.
2. Open the **Settings** tab.
3. Find the **Email Notifications** section.
4. Make sure that **Enable Email Notifications** is on.
5. In **Recipient Email Address**, type the address that gets the alerts.
6. In **Subject Line Template**, type the subject of the alert email.
7. Click **Save changes** in the bar at the bottom of the screen.

![The Email Notifications section of the Settings tab](../images/settings-email-notifications.png)

The subject is plain text. The plugin uses the same subject for each alert.

## Turn off email alerts

1. Go to **Pluximo > Form Blocks** and open the **Settings** tab.
2. Turn off **Enable Email Notifications**.
3. Click **Save changes**.

Your site still saves each entry when the alerts are off.

## If alerts do not arrive

WordPress sends email through the mail server of your web host. Many hosts send email slowly, or the email goes to spam.

1. Look in the spam folder of the recipient address.
2. If the alerts are not there, install an SMTP plugin, for example WP Mail SMTP, FluentSMTP, or Post SMTP.
3. Set up the SMTP plugin with the email account that sends your site email.
4. Send a test form again.

An SMTP plugin sends email through a real email account, so Gmail and Outlook accept it more often.

## Related

- [How to view and manage form entries](how-to-view-and-manage-form-entries.md)
- [Troubleshooting](troubleshooting.md)
