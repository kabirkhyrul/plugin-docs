---
title: How to limit spam submissions
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to limit spam submissions

The plugin has two spam checks that do not need a Cloudflare account.

- Honeypot: a hidden field that visitors do not see. Bots fill it in, so the plugin rejects their message.
- Rate limit: a maximum number of messages that one IP address can send in one hour.

For a third check, see [How to turn on Cloudflare Turnstile](how-to-turn-on-cloudflare-turnstile.md).

The rate limit is on by default. The honeypot starts to work after you save the settings one time.

## Turn on the honeypot

On a new site, **Honeypot Protection** shows as on, but the check is off until the first save.

1. In your WordPress admin, go to **Pluximo > Form Blocks**.
2. Open the **Settings** tab.
3. In the **Anti-Spam & Security** section, turn off **Honeypot Protection**.
4. Turn on **Honeypot Protection** again.
5. Click **Save changes** at the bottom of the screen.

To turn off the honeypot, turn off **Honeypot Protection** and click **Save changes**.

![The Anti-Spam & Security section of the Settings tab](../images/settings-anti-spam.png)

## Change the rate limit

1. Go to **Pluximo > Form Blocks** and open the **Settings** tab.
2. In **Max Submissions Per Hour (Per IP)**, type a number. The default is 10.
3. Click **Save changes**.

When a visitor goes over the limit, the form shows "Too many submissions. Please wait N minutes before submitting again." N is the number of minutes until the visitor can send again.

## How the rate limit counts

The plugin counts each try, also a try that fails because of a wrong field. A visitor who makes many mistakes can reach the limit sooner.

Some visitors share one IP address, for example in an office or a school. When the plugin finds several browsers on one IP address, it gives that address 3 times the limit.

The plugin does not limit local or private IP addresses, for example `127.0.0.1` or `192.168.x.x`. On a test site on your own computer, you do not reach the limit.

## Related

- [How to turn on Cloudflare Turnstile](how-to-turn-on-cloudflare-turnstile.md)
- [Troubleshooting](troubleshooting.md)
