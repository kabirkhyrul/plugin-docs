---
title: Build your first contact form
category: Pluximo Form Blocks
type: tutorial
audience: site owners
---

# Build your first contact form

In this tutorial, you add a contact form to a page, publish it, and send a test message. At the end, you see that message in your WordPress admin.

Before you start, activate Pluximo Form Blocks on the **Plugins** screen. You need an account that can publish pages.

## Step 1: Add the Form Wrapper block

The Form Wrapper is the block that holds all the fields of one form.

1. Go to **Pages > Add New Page**.
2. Type a title, for example "Contact us".
3. Click the **+** (Add Block) button.
4. Search for "Form Wrapper" and click it.

The plugin adds a ready-made contact form. It has these fields: Name, Email, Department, Preferred Contact Method, Services Needed, and Message. It also has a **Send Message** button.

![The block editor with a new Form Wrapper and its Form Settings panel](../images/editor-form-wrapper.png)

## Step 2: Remove the fields that you do not need

1. Click the field that you want to remove, for example **Department**.
2. Click the three-dot menu on the block toolbar.
3. Click **Delete**.

Do these steps again for each field that you do not need. Keep at least one field. If the form has no fields, the editor shows the "Empty Form Warning" notice.

## Step 3: Change the message after a visitor sends the form

1. Click the Form Wrapper block. You can also select it from the List View.
2. In the block settings sidebar, open **Form Messages**.
3. In **Success Message**, type the text that visitors see after they send the form.

![The Form Messages panel with the Success Message and Error Message fields](../images/editor-form-messages.png)

## Step 4: Publish the page

1. Click **Publish**.
2. Click **Publish** again to confirm.
3. Click **View Page**.

## Step 5: Send a test message

1. On the live page, fill in the form.
2. Click **Send Message**.

The form shows your success message under the button.

![The success message under the Send Message button](../images/frontend-success.png)

If you leave a required field empty or type a wrong email address, the form shows an error at that field.

![Errors at the Name, Email, and Department fields](../images/frontend-field-errors.png)

## Step 6: See the message in your admin

1. In your WordPress admin, go to **Pluximo > Form Blocks**.
2. Open the **Form Entries** tab.

Your test message is at the top of the list, with the status "Unread".

![The Form Entries tab with unread entries](../images/form-entries-tab.png)

## Next steps

- [How to set up email alerts](how-to-set-up-email-alerts.md)
- [How to turn on Cloudflare Turnstile](how-to-turn-on-cloudflare-turnstile.md)
- [Form block settings](form-block-settings-reference.md)
