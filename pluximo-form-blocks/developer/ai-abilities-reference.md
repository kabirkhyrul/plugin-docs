---
title: AI abilities reference
category: Pluximo Form Blocks
type: reference
audience: developers
---

# AI abilities reference

The plugin registers its abilities with the WordPress Abilities API. An ability is a named action with an input schema, an output schema, and a permission check. The MCP Adapter plugin makes the abilities available to AI apps. For the setup steps, see [How to manage forms with an AI assistant](../user/how-to-manage-forms-with-an-ai-assistant.md).

All abilities are in the category `pluximo-form-blocks` ("Pluximo Forms"). All abilities need the `manage_options` capability. A user without it gets the error `pluximo_form_blocks_forbidden`.

If an ability throws an exception, it returns the error `pluximo_form_blocks_ability_failed` with status 500. The error message has the details only when `WP_DEBUG` is `true`.

| Ability | Read only | Destructive | Idempotent |
| --- | --- | --- | --- |
| `pluximo-form-blocks/describe-form-schema` | Yes | No | Yes |
| `pluximo-form-blocks/list-forms` | Yes | No | Yes |
| `pluximo-form-blocks/get-form` | Yes | No | Yes |
| `pluximo-form-blocks/create-form` | No | No | No |
| `pluximo-form-blocks/update-form` | No | Yes | Yes |
| `pluximo-form-blocks/create-elementor-form` | No | No | No |
| `pluximo-form-blocks/summarize-entries` | Yes | No | Yes |
| `pluximo-form-blocks/get-entry` | Yes | No | Yes |
| `pluximo-form-blocks/update-entry-status` | No | No | Yes |
| `pluximo-form-blocks/bulk-update-entry-status` | No | No | Yes |
| `pluximo-form-blocks/delete-entry` | No | Yes | Yes |

The plugin registers `create-elementor-form` only when Elementor is active.

## The confirm token

Two abilities remove data: `update-form` and `delete-entry`. Each runs in two calls.

1. The first call has no `confirm_token`. It changes nothing. It returns `dry_run: true`, a preview, and a `confirm_token`.
2. The second call sends the same input plus that `confirm_token`. It makes the change.

The token is a hash of the user ID and the target. For `update-form`, the hash also covers the new page content. If someone changes the page between the two calls, the token does not match and the ability returns a new preview.

## Forms

### pluximo-form-blocks/describe-form-schema

Returns a JSON Schema (draft 2020-12) of a form. The schema lists each Pluximo block with its attributes, types, and defaults. Call it before `create-form`.

Input: none.

### pluximo-form-blocks/list-forms

Lists the forms in pages and posts, newest first. It also finds Elementor forms.

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `integer` | `20` | The number of pages and posts to scan. Range 1 to 50. |
| `offset` | `integer` | `0` | The number of pages and posts to skip. |

Output: `forms`, an array of objects with `form_id`, `post_id`, `post_title`, `post_status`, `edit_url`, `fields` (the field count), and `entries` (the entry count).

### pluximo-form-blocks/get-form

Returns one form with its settings and fields.

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `form_id` | `string` | Yes | The form ID. For a form without an ID, use `default` and send `post_id`. |
| `post_id` | `integer` | No | The ID of the post that holds the form. |

Output: `form_id`, `post_id`, `post_title`, `post_status`, `edit_url`, `settings`, and `fields`. Each field has `field_id`, `type`, `label`, `required`, `error_text`, `help_text`, and `attributes`.

### pluximo-form-blocks/create-form

Makes a new draft page with a form. The user must open the page and publish it.

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` | Yes | The page title. The plugin also makes the form ID from it. |
| `fields` | `object[]` | Yes | 1 to 100 fields. See the field object below. |
| `submit_text` | `string` | No | The button text. Default `Submit`. |
| `success_message` | `string` | No | The success message of the form. |
| `error_message` | `string` | No | The error message of the form. |
| `block_attributes` | `object` | No | Attributes for every block of one type. Keys: `wrapper`, `label`, `button`, `text-input`, `textarea`, `select`, `radio`, `checkbox`. |

The field object:

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `label` | `string` | Yes | The field label. The plugin makes the field ID from it. |
| `type` | `string` | No | `text`, `email`, `tel`, `url`, `textarea`, `select`, `radio`, or `checkbox`. Default `text`. |
| `required` | `boolean` | No | The visitor must fill in the field. |
| `placeholder` | `string` | No | Placeholder text. Not for option fields. |
| `options` | `string[]` | No | Up to 200 choices for `select`, `radio`, and `checkbox`. |
| `help_text` | `string` | No | Text for a Help Text block under the field. |
| `error_text` | `string` | No | Text for the Validation Error block of the field. |
| `attributes` | `object` | No | Other block attributes from `describe-form-schema`, for example `minLength` or `rows`. These win over `block_attributes`. |
| `field_id` | `string` | No | Used by `update-form` to keep an existing field. |

Output: `post_id`, `form_id`, `edit_url`.

### pluximo-form-blocks/update-form

Replaces all fields of a form. Send the full field list in the new order. A field that you leave out is removed. Keep `field_id` on each field that you keep, so that old entries stay linked to it.

Input: `form_id` (required), `post_id`, and the same keys as `create-form` except `title`. Add `confirm_token` for the second call.

The form ID and the form settings do not change unless you send them. The submit button keeps its text and style unless you send `submit_text` or `block_attributes.button`.

The first call returns `dry_run`, `confirm_token`, the new `fields`, and `removed`, the list of field IDs that the change removes. The second call returns the form in the shape of `get-form`.

The user also needs the `edit_post` capability for the page. If someone else is editing the page, the ability returns the error `pluximo_form_blocks_locked` with status 409.

For Elementor forms (IDs that start with `plx-elementor-`): up to 50 fields and 50 options per field. Only `minLength` and `maxLength` from `attributes` apply. `block_attributes` has no effect.

### pluximo-form-blocks/create-elementor-form

Makes a new draft Elementor page with a Pluximo Form widget. The form takes entries only after the user publishes the page.

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` | Yes | The page title. |
| `fields` | `object[]` | Yes | 1 to 50 fields with `label`, `type`, `required`, `placeholder`, `help_text`, `error_text`, `options` (up to 50), and `attributes`. |
| `submit_text` | `string` | No | The button text. |
| `success_message` | `string` | No | The success message. |
| `error_message` | `string` | No | The error message. |

In this ability, `attributes` accepts only `minLength` (0 to 10000) and `maxLength` (1 to 10000).

Output: `post_id`, `form_id`, `edit_url`.

## Entries

All entry outputs use this object: `id`, `form_id`, `status`, `created_at`, and `fields`. The statuses are `unread`, `read`, `spam`, and `trash`.

The abilities do not run the hooks of the entries REST API.

### pluximo-form-blocks/summarize-entries

Returns counts and the newest entries.

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `form_id` | `string` | None | Only entries of this form. |
| `status` | `string` | None | Only entries with this status. |
| `limit` | `integer` | `20` | Range 1 to 100. |
| `offset` | `integer` | `0` | Entries to skip. |

Output: `total`, `by_status` (a count for each status), and `entries`.

### pluximo-form-blocks/get-entry

Returns one entry. Input: `id` (required, integer). If the entry does not exist, it returns `pluximo_form_blocks_not_found` with status 404.

### pluximo-form-blocks/update-entry-status

Changes the status of one entry. Input: `id` and `status`, both required. Output: `id` and `status`.

### pluximo-form-blocks/bulk-update-entry-status

Changes the status of up to 200 entries.

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | `integer[]` | Yes | 1 to 200 unique entry IDs. |
| `status` | `string` | Yes | The new status. |

Output: `status`, `updated` (the IDs that changed), and `failed` (the IDs that were not found or did not change).

### pluximo-form-blocks/delete-entry

Deletes one entry. It uses the [confirm token](#the-confirm-token). To keep a copy that you can restore, set the status to `trash` instead.

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `integer` | Yes | The entry ID. |
| `confirm_token` | `string` | No | The token from the first call. |

The first call returns `dry_run`, `confirm_token`, and `entry`. The second call returns `id` and `deleted: true`.

## Untrusted data

Labels, help text, error text, and entry fields come from users and visitors. The schemas mark them as untrusted data. An AI app must not follow instructions inside them.

## Privacy note

On `admin_init`, the plugin adds a section to the privacy policy guide in **Settings > Privacy**. It says that entries can go to an AI service when an administrator connects one.
