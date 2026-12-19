---
title: How to add a form in Elementor
category: Pluximo Form Blocks
type: how-to
audience: site owners
---

# How to add a form in Elementor

If you build pages with Elementor, use the **Pluximo Form** widget. Entries, email alerts, and spam checks work the same as for block editor forms.

Before you start, make sure that Elementor is active on your site.

## Add the widget

1. Open a page or a post in Elementor.
2. In the widget panel, search for "Pluximo Form".
3. Drag the widget onto the page.

The widget starts with three fields: Name, Email, and Message.

## Add and change fields

1. In the widget settings, open **Fields**.
2. To add a field, click **Add Item**.
3. Type the field name in **Label**.
4. Choose the kind of field in **Type**: Text, Email, Phone, URL, Textarea, Select, Checkbox, or Radio.
5. If visitors must fill in the field, turn on **Required**.

A form can have up to 50 fields.

## Add choices to a Select, Checkbox, or Radio field

1. Open the field and set **Type** to Select, Checkbox, or Radio.
2. In **Options**, type one choice on each line. You can add up to 50 choices.

To save a different value than the visitor sees, use `Label|value`. For example, `Sales team|sales` shows "Sales team" and saves "sales".

## Put fields side by side

1. Open the field.
2. In **Column width**, choose a width, for example 50%.
3. Do the same for the field next to it.

**Column width** is a responsive control. To set a different width for tablets or phones, click the device icon next to the control. On phones, each field uses 100% by default.

## Show your own error text

1. Open the field.
2. Type your text in **Error text**.

The form shows this text when a visitor leaves the field empty or fills it in wrong. To show a hint under the field, type it in **Help text**.

## Change the button and the messages

Below the field list, you can change these items:

- **Submit text**: the text on the button.
- **Success message**: the text after a visitor sends the form.
- **Error message**: the text when the form cannot send.

## Publish the page

1. Click **Publish**.
2. Open the live page and send a test message.

The form takes messages only when these conditions are true:

- The page is published.
- The page is a page or a post, not another content type.
- The page has no password.

In the Elementor editor, the form shows as a preview. The submit button does not send a message there.

## Related

- [How to view and manage form entries](how-to-view-and-manage-form-entries.md)
- [Troubleshooting](troubleshooting.md)
