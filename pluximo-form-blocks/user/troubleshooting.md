---
title: Troubleshooting
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# Troubleshooting

## The form does not send after the page was open for a long time

The form uses a security code that WordPress makes when it loads the page. A page cache can serve an old copy of the page with an old code. Then the form cannot send.

1. In your caching plugin or at your host, exclude the pages that have a form from the page cache.
2. Clear the cache.
3. Reload the page and send the form again.

## The form shows "Too many submissions"

The visitor sent more messages in one hour than the rate limit allows. Failed tries also count.

1. Wait the number of minutes that the message shows.
2. If real visitors see this message often, raise **Max Submissions Per Hour (Per IP)**. See [How to limit spam submissions](how-to-limit-spam-submissions.md).

## The form shows "Security check failed. Please complete the CAPTCHA verification."

The Turnstile box did not load or the visitor did not finish it.

1. Reload the page and wait until the Turnstile box above the submit button is ready.
2. If the box does not show, make sure that no script optimizer delays the scripts from `challenges.cloudflare.com`.
3. In the Cloudflare dashboard, make sure that the Turnstile widget lists the domain of your site.
4. Go to **Pluximo > Form Blocks > Settings** and click **Test & Verify Keys**.

## The Turnstile box does not show

The plugin shows Turnstile only when these conditions are true:

- **Enable Cloudflare Turnstile** is on.
- **Turnstile Site Key** has a value.
- **Turnstile Secret Key** has a value.

If one is missing, the form works without Turnstile.

## An optional field shows "This field is required."

On the server, the plugin treats a field as required when its Field ID contains `name` or `email`. For example, a field with the ID `company-name` is required, even when **Required** is off.

1. Click the field in the block editor.
2. In **Field ID**, type an ID without `name` or `email`, for example `company`.
3. Update the page.

## A field shows "Please enter a valid phone number." or "Please enter a valid URL."

On the server, the plugin guesses the kind of field from its Field ID. A Field ID with `phone` or `tel` gets the phone check. A Field ID with `url`, `website`, or `link` gets the link check. If the field is plain text, change the Field ID.

## Email alerts do not arrive

See [How to set up email alerts](how-to-set-up-email-alerts.md#if-alerts-do-not-arrive).

## Old entries are not deleted on time

The cleanup uses WP-Cron, which runs only when someone visits your site. Each run deletes up to 500 entries. On a site with few visitors, ask your host to run WP-Cron from a server cron job.

## The Elementor form does not take messages

The Elementor form takes messages only on a published page or post without a password. In the Elementor editor, the form is only a preview. See [How to add a form in Elementor](how-to-add-a-form-in-elementor.md#publish-the-page).

If the editor shows "Check the form settings. Use 1–50 fields with valid types and up to 50 options. Forms must belong to a page or post.", reduce the number of fields or options.
