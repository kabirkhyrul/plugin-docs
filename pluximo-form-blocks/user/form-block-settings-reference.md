---
title: Form block settings
category: Pluximo Form Blocks
type: reference
audience: site owners
---

# Form block settings

This page lists the settings of each form block in the block editor. To see the settings of a block, click the block and open the block settings sidebar.

All field blocks must be inside a Form Wrapper block. Each block also has the standard WordPress style controls, such as color, typography, spacing, and border.

## Form Wrapper

The Form Wrapper holds all the blocks of one form.

| Panel | Setting | What it does | Default |
| --- | --- | --- | --- |
| Form Settings | Form ID | A name for the form. Each entry saves it, and the email alert shows it. Use lowercase letters and numbers. | Empty |
| Form Messages | Success Message | The text after a visitor sends the form. | "Form submitted successfully." |
| Form Messages | Error Message | The text when the form cannot send. | "We couldn't submit your form. Please try again or contact support." |

If a page has more than one form, give each form a different Form ID.

![The Form Settings and Form Messages panels of the Form Wrapper](../images/editor-form-messages.png)

New forms put all fields in one column. To use more columns, change the layout of the Form Wrapper in the block settings sidebar.

## Text Input

A one-line field for names, email addresses, phone numbers, and links.

![The Field Settings and Validation panels of a Text Input block](../images/editor-text-input-settings.png)

| Panel | Setting | What it does | Default |
| --- | --- | --- | --- |
| Field Settings | Placeholder | Light text inside the empty field. | Empty |
| Field Settings | Input Type | Text, Email, Password, URL, or Tel. Email, URL, and Tel fields check the format of the value. | Text |
| Field Settings | Help Text | A hint for the visitor. | Empty |
| Field Settings | Required | The visitor must fill in the field. | Off |
| Field Settings | Field ID | The name of the field in entries and email alerts. Each field in a form needs a different ID. | Made from the label |
| Validation | Minimum Length | The smallest number of characters. Range 0 to 255. | 0 |
| Validation | Maximum Length | The largest number of characters. Range 1 to 1000. | 255 |
| Validation | Pattern (RegEx) | A regular expression (a text pattern) that the value must match. | Empty |
| Validation | Invalid Message | The error text when the value is wrong. | Empty |

## Textarea

A field for long messages. It has the same settings as Text Input, without Input Type, and these changes:

| Panel | Setting | What it does | Default |
| --- | --- | --- | --- |
| Field Settings | Rows | The height of the field in lines. Range 2 to 20. | 4 |
| Validation | Minimum Length | Range 0 to 500. | 0 |
| Validation | Maximum Length | Range 1 to 5000. | 1000 |

## Select Field

A dropdown list.

| Setting | What it does | Default |
| --- | --- | --- |
| Placeholder (single select only) | The first line of the list before the visitor picks. | "Choose..." |
| Options (one per line) | The choices. Type one choice on each line. | Option 1, Option 2, Option 3 |
| Allow multiple selections | The visitor can pick more than one choice. | Off |
| Required | The visitor must pick a choice. | Off |
| Help Text | A hint for the visitor. | Empty |
| Field ID | The name of the field in entries. | Made from the label |

## Checkbox Group and Radio Group

A Checkbox Group lets the visitor pick one or more choices. A Radio Group lets the visitor pick one choice.

| Setting | What it does | Default |
| --- | --- | --- |
| Options (one per line) | The choices. Type one choice on each line. | Three sample choices |
| Layout | Vertical (Stacked) or Inline (Horizontal). | Vertical (Stacked) |
| Required | The visitor must pick a choice. | Off |
| Help Text | A hint for the visitor. | Empty |
| Field ID | The name of the field in entries. | Made from the label |

## Form Label

| Setting | What it does |
| --- | --- |
| Target Field ID (for) | The Field ID of the field that this label belongs to. |
| Required Mark | Shows a mark next to the label for a required field. |

## Help Text

| Setting | What it does |
| --- | --- |
| Target Field ID | The Field ID of the field that this hint belongs to. |

## Validation Error

The Validation Error block shows the error for one field. It is hidden until the field has an error.

| Setting | What it does |
| --- | --- |
| Target Field ID | The Field ID of the field that this error belongs to. |

## Submit Button

Type the button text on the button itself. In the sidebar, you can choose the Fill or Outline style, the width, the alignment, and the colors.

## Related

- [Build your first contact form](quickstart-build-your-first-form.md)
- [Troubleshooting](troubleshooting.md)
