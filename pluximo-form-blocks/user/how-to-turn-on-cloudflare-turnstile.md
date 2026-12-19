---
title: How to turn on Cloudflare Turnstile
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to turn on Cloudflare Turnstile

Cloudflare Turnstile is a free spam check from Cloudflare. It stops bots without picture puzzles. When you turn it on, a small Turnstile box shows above the submit button of every form on your site.

Turnstile needs two keys from Cloudflare. The site key goes into your pages. The secret key stays on your server. You need a free Cloudflare account to get them.

## Get your keys from Cloudflare

1. Log in to the Cloudflare dashboard and open **Turnstile**.
2. Add a new widget.
3. Add the domain of your site, for example `example.com`.
4. Save the widget.
5. Copy the **Site Key** and the **Secret Key**.

You do not need to move your site to Cloudflare to use Turnstile.

## Add the keys to your site

1. In your WordPress admin, go to **Pluximo > Form Blocks**.
2. Open the **Settings** tab.
3. Find the **Cloudflare Turnstile (CAPTCHA)** section.
4. Turn on **Enable Cloudflare Turnstile**.
5. Paste the site key into **Turnstile Site Key**.
6. Paste the secret key into **Turnstile Secret Key**.
7. Click **Test & Verify Keys**.
8. When the section shows **Verified & Active**, click **Save changes** at the bottom of the screen.

![The Cloudflare Turnstile (CAPTCHA) section of the Settings tab](../images/settings-turnstile.png)

If you turn on Turnstile and fill in only one key, the plugin does not save. It shows "Both Turnstile Site Key and Secret Key are required when Turnstile is enabled."

## Make sure that Turnstile works

1. Open a page with a form in a private browser window.
2. Look above the submit button. The Turnstile box shows there.
3. Send a test message.

If the test message shows in **Form Entries**, Turnstile works.

## Turn off Turnstile

1. Go to **Pluximo > Form Blocks** and open the **Settings** tab.
2. Turn off **Enable Cloudflare Turnstile**.
3. Click **Save changes**.

The plugin also skips the Turnstile check when one of the two keys is empty.

## Related

- [How to limit spam submissions](how-to-limit-spam-submissions.md)
- [Troubleshooting](troubleshooting.md)
