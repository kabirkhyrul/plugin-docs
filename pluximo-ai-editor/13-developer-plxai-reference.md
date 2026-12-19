# plxai command reference

This page lists all `plxai` commands. `plxai` is the command-line client the AI agent uses with Pluximo AI Editor. You can also run it yourself to check or fix things.

From the workspace root, run the installed client with its relative path.

```
.agents/skills/pluximo-ai-editor/plxai <command> [options]
```

The examples below shorten this to `plxai`.

## General rules

- Errors start with `ERR`. Some include a `hint:` line with a suggested next step.
- Any value can be `@file` to read from a file, or `@-` to read from stdin. Put JSON in a file under `.agents/` and pass `@.agents/file.json` to avoid shell quoting problems. `plxai` refuses to read the key file this way.
- **Repeated WordPress writes.** `plxai` skips a write identical to one it already ran and prints `SKIPPED`. Add `--force` to send it again.
- **WordPress read cache.** `plxai` caches reads for 10 minutes. A write clears the cache. Add `--force` to fetch fresh data.
- **Destinations.** WordPress requests go to the paired site or a [subsite it lists](#multisite). [Google commands](#google-analytics-tag-manager-and-search-console) contact Google directly and bypass the WordPress cache and duplicate-write checks. If a Google write times out, check the current state before retrying.
- `plxai` needs `curl`, or `curl.exe` on Windows. Each request has a 90-second timeout.

## Setup and status

| Command | What it does |
|---------|--------------|
| `plxai trust` | Lets the owner approve this workspace for its site. Run this in your own terminal. See [How it works](12-developer-how-it-works.md#trust). |
| `plxai verify-setup <folder>` | Checks downloaded setup files: `SHA256SUMS` must be signed by Pluximo, every listed file must match its hash, and the folder may hold no other files or symlinks. Prints `OK` or an `ERR` line. Needs no site or key. |
| `plxai me` | Tests the connection and prints the user. On multisite, it also prints the network's site URLs to use with `--site`. |
| `plxai log [N]` | Lists the last N writes `plxai` made, defaulting to 15. Each line shows the `@file` the write sent. |
| `plxai log --id 12` | Lists only the writes to post 12. Use it to check whether a saved draft already went live. |
| `plxai --help` | Lists all commands. |
| `plxai read --help` | Shows the options for one command. Works after any command. |

## Find and read

```
plxai find home                           # pages matching "home"
plxai find spring sale --type posts       # posts
plxai find about --force                  # search the site, not the local index
plxai find --url https://example.com/services/   # the post at a web address
plxai read 12                             # stored content of post 12
plxai read 12 --plain                     # only the words a visitor sees
plxai read 12 --outline                   # headings, links, buttons, and form fields
plxai read 12 --grep "Hello" --around 120 # only snippets around the match
```

- `find` searches the local index of titles and slugs first. Add `--force` to search site content.
- Each `find` line shows the ID, the post type, the status, the title, the link, and the editor type as `builder=elementor`, `blocks`, `classic`, or `empty`.
- `find --url` finds a page, post, or product from its address, whatever its type. If the site returns a different post, `plxai` stops with an `ERR` line instead of guessing. That happens when the address is not a permalink, or when the site runs an older plugin version.
- `read` remembers the type that `find` showed, so `read 12` works for a post without `--type posts`.
- `read` detects Elementor pages and prints their visible text.
- `--plain` drops tags, styles, and scripts. `--outline` lists the page's structure for a quick review. `--grep` searches the text that `read` prints.

## Edit existing content

```
plxai edit 12 --old "Hello there" --new "Welcome"
plxai edit 12 --field title --old "Old" --new "New"
plxai edit 12 --field excerpt --old "Old" --new "New"
plxai edit 12 --meta _elementor_data --old "Old heading" --new "New heading"
plxai edit --option blogdescription --old "Just another site" --new "Fresh bread daily"
plxai edit 12 --old "red" --new "blue" --all
```

- `--old` must match once. With several matches, add more surrounding text or use `--all`.
- Visible text matches inside block attributes and Elementor JSON.
- The plugin refuses an edit that breaks block markup with `broken_blocks`, or breaks JSON with `broken_json`.

## Create and update

```
plxai create --title Services --blocks @.agents/blocks.json
plxai create --type post --title "Spring news" --terms '{"category":["News"]}' --featured https://example.com/a.jpg --blocks @.agents/blocks.json
plxai create --spec @.agents/page.json
plxai update 12 --title "New title" --status publish
plxai update 12 --blocks @.agents/blocks.json
plxai bulk --items @.agents/posts.json    # up to 50 specs
```

Options for `create` and `update` are `--title`, `--type`, `--blocks`, `--content`, `--status`, `--slug`, `--parent`, `--template`, `--excerpt`, `--terms`, `--meta`, `--featured`, `--css`, and `--spec`.

- New items are drafts by default.
- `update` only changes the fields you send. Passing `--blocks` or `--content` replaces the whole body.
- `create` and `bulk` skip any item with the same title and type that `plxai` already created.

See the block spec format in [REST API reference](14-developer-rest-api.md#block-spec).

## Styles

```
plxai style global presets                       # theme color, font size, and spacing slugs
plxai style global read
plxai style global patch --json '{"styles":{"color":{"background":"var(--wp--preset--color--base)"}}}'
plxai style css read
plxai style css append --css 'h1{letter-spacing:-.02em}'
plxai style css edit --old "red" --new "blue"
plxai style css replace --css @.agents/site.css
plxai style css read --post 12                   # one page's CSS
```

- `style css` without `--post` changes the site's Additional CSS.
- `style global` works on block themes only. The plugin merges the patch, and `null` removes a key.

## Database

```
plxai db tables
plxai db describe posts
plxai db select posts --where '{"post_type":"page","post_status":"publish"}' --cols ID,post_title --order ID --desc --limit 20
plxai db count posts --where '{"post_type":"product"}'
plxai db insert options --data '{"option_name":"my_flag","option_value":"1","autoload":"off"}'
plxai db update postmeta --where '{"meta_key":"_price","post_id":42}' --data '{"meta_value":"19.99"}' --dry-run
plxai db delete postmeta --where '{"meta_key":"old_key"}' --dry-run
```

- Short table names such as `posts` map to `wp_posts`. The plugin only allows tables with the site's prefix.
- In `--where`, a scalar value means `=`, a list means `IN`, and `null` means `IS NULL`. Use `{"op":">","value":10}` for `!=`, `<`, `<=`, `>`, `>=`, `LIKE`, `NOT LIKE`, `IN`, `NOT IN`, `IS NULL`, and `IS NOT NULL`.
- Secrets show as `[redacted]`. Order and customer tables and rows stay hidden until **Orders and customers** is on.
- Run `update` and `delete` with `--dry-run` first. The plugin refuses updates or deletes matching more than 100 rows unless you pass `--max N`, up to 1000.
- Prefer `create`, `update`, `edit`, and `style` when they cover the change. They keep blocks valid and clear caches.

## Design check

| Command | What it does |
|---------|--------------|
| `plxai unslop <id> [--type posts]` | Reads the page, its page CSS, and the site CSS, then lists AI-looking design signs with a fix for each, including off-grid spacing, gradients, glows, purple colors, heavy weights, uppercase labels, emoji, `!`, hype words, and looping motion. Layout and visuals still need a human look. |
| `plxai unslop --text @file.html` | Runs the same check on a local file. This does not require pairing. |

## Theme files

```
plxai theme read style.css --grep ".site-header"
plxai theme edit style.css --old "color: red" --new "color: blue"
plxai theme write parts/note.html --content @.agents/note.html
```

- Paths are relative to the active theme, or the child theme if one is active.
- Allowed extensions are `php`, `css`, `js`, `json`, `html`, `txt`, and `svg`.
- The plugin syntax-checks PHP before saving. After saving, it loads the home page and restores the old file on HTTP 500 or higher. A `WARNING` that the change was not verified means the home page check failed to run.

## Raw bridge calls

```
plxai call POST ai-bridge/v1/builder/save --json @.agents/elementor.json
plxai call POST ai-bridge/v1/content/find --json '{"search":"home","type":"pages"}' --raw
```

`call` sends a request to any `ai-bridge/v1` route with the same key. Passing `--raw` prints the response as-is. The key cannot reach other REST namespaces such as `wp/v2`, which return `pluximo_agent_route` with HTTP 403. See [REST API reference](14-developer-rest-api.md).

## Google Analytics, Tag Manager, and Search Console

These commands use the Google login saved for your computer's user account across workspaces. They work without a paired site or `plxai trust`, except [`google setup`](#one-command-setup), which saves IDs to the paired site. Check the account, property, container, or site before making changes.

**Check your installed build.** Run `plxai google --help`, `plxai ga4 --help`, `plxai gtm --help`, and `plxai gsc --help`. Older builds can list resources but lack `--allow-delete`, `setup`, `delete-account`, `delete-property`, `create-container`, `delete-container`, `add-site`, and `remove-site`. If a command is missing, update the installed client from a verified Pluximo release that includes it before continuing.

Sign-in opens `accounts.google.com` in the browser. Token exchange, refresh, and revocation use `oauth2.googleapis.com`. Product requests go to `analyticsadmin.googleapis.com`, `analyticsdata.googleapis.com`, `tagmanager.googleapis.com`, `searchconsole.googleapis.com`, `www.googleapis.com/siteVerification/v1/`, and `www.googleapis.com/oauth2/v3/userinfo` only. `google setup` also opens Google's Terms of Service page on `analytics.google.com` (and, with no Tag Manager account, `tagmanager.google.com`) in the browser, and reads the site's homepage and `robots.txt` over HTTPS without the key.

### Google login

Choose one sign-in command. For read-only access on the first sign-in, add `--readonly` to the command with `--credentials`. Replace the example path with your downloaded file.

```
plxai google auth --credentials ~/Downloads/client_secret.json
plxai google auth                                    # reuse saved client credentials
plxai google auth --readonly                         # read-only permissions
plxai google auth --allow-delete                     # adds permission to delete GTM containers
plxai google status                                  # token state and granted permissions
plxai google logout                                  # request revocation and remove the local login
```

- `--credentials` takes the JSON file of a **Desktop app** OAuth client from Google Cloud Console. You can also set `PLXAI_GOOGLE_CLIENT_SECRETS`, or `PLXAI_GOOGLE_CLIENT_ID` and `PLXAI_GOOGLE_CLIENT_SECRET`. A later `auth` reuses the saved client.
- Enable the Google Analytics Admin API, Google Analytics Data API, Tag Manager API, Google Search Console API, and Site Verification API in the same Google Cloud project. `google setup` needs the Site Verification API.
- Login uses PKCE on a `127.0.0.1` callback and waits up to 180 seconds. Wait for `OK google connected` in the terminal. The browser shows success before the token exchange finishes.
- The client saves credentials and tokens in `~/.config/plxai/google-oauth.json` with mode `0600` on macOS. `@file` refuses to read it. The client refreshes access automatically when it has a valid refresh token. For external OAuth apps in **Testing**, [Google expires refresh tokens after seven days](https://developers.google.com/identity/protocols/oauth2#expiration) for these scopes. Sign in again if refresh fails.
- By default, `auth` asks for edit permissions for GA4, Tag Manager (containers, versions, publish), and Search Console, plus `siteverification.verify_only` for the Search Console meta-tag verification and `userinfo.email` so `google setup` can show which Google account it uses. `--readonly` asks for read permissions only, without either.
- A login saved by an older build lacks `userinfo.email` and may lack `siteverification.verify_only`. `google setup` then stops with `ERR this Google login lacks <scopes>` before any change. Run `plxai google auth` again and check `plxai google status`.
- `--allow-delete` requests `tagmanager.delete.containers` and cannot be combined with `--readonly`. To request the default scopes again, run `plxai google auth` without the flag. Check `plxai google status` for the scopes saved after sign-in. Omitting a scope from a request does not prove that Google revoked earlier access.
- GA4 account and property deletes and Search Console removal use the default edit permissions. Your Google account must also have permission to make the change.
- `logout` requests revocation and removes the saved login. It does not check Google's HTTP response to the revocation request. To confirm or remove access, check [your Google Account connections](https://myaccount.google.com/connections).

### One-command setup

```
plxai google setup https://example.com
plxai google setup https://example.com --account 123 --region GB --timezone Europe/London --currency GBP
plxai google setup https://example.com/support --site https://example.com/support
```

`google setup` connects GA4, Tag Manager, Search Console, and Pluximo Site Kit for the paired site in one run. Unlike the other Google commands, it needs the paired site and `plxai trust`, because it saves the IDs to WordPress. Every step skips what already exists, so a rerun continues where the last run stopped.

- `<site_url>` must be the paired site, or the `--site` subsite, and start with `https://`. Anything else stops with `ERR <url> is not the paired site <site>` or `ERR Google setup needs an https:// site` before a request is sent.
- Pluximo Site Kit must be active on the site. It prints the GA4 and GTM IDs for logged-out visitors when the WordPress environment type is `production`, and it prints the Search Console verification meta tag for every visitor.
- Each step prints a numbered line, then `OK`, `skip`, or `WARN` lines. A finished run ends with `OK google setup done for <site>: GA4 <G-ID> (property #<id>), GTM <GTM-ID>, Search Console <site>/`.

| Step | What it does |
|---|---|
| 1 Login | Checks that the saved login has `analytics.edit`, `tagmanager.edit.containers`, `tagmanager.edit.containerversions`, `tagmanager.publish`, `webmasters`, `siteverification.verify_only`, and `userinfo.email`, then prints the signed-in email. A missing scope stops with `ERR this Google login lacks <scopes>` before any change. |
| 2 GA4 account | Uses your existing accounts. With none, it asks Google for an account ticket (display name = the site's host, `--region` defaults to `US`, redirect `http://127.0.0.1:<port>/`) and opens the Terms of Service page with `authuser=<email>`. It also prints the link. If Google refuses the ticket, it opens the normal Analytics sign-up page instead. It checks every 10 seconds for up to 15 minutes, then stops with `ERR no GA4 account after 15 minutes`. |
| 3 GA4 property | Reuses the property whose web stream points at the site's host (`www.` ignored), else a property named after the host. Otherwise it creates a property named after the host in `--account` or the first account (`--timezone` defaults to `UTC`, `--currency` to `USD`) and adds a web stream. It sets event data retention to 14 months unless it already is. |
| 4 Tag Manager | With no Tag Manager account, it opens the account creation page and waits; Google has no API for this. It reuses a container whose name or domain matches the host, else creates a `web` container named after the host. It publishes the first workspace only when no version is live. If the live version has a Google tag (`googtag` or `gaawc`), it prints a `WARN` because Site Kit already loads GA4 and visits would count twice. |
| 5 Site Kit | Saves `plx_kit_ga_id` and `plx_kit_gtm_id` through `ai-bridge/v1/content/edit`. It skips a value that already matches. A different value stays as it is, and `WARN` prints the `plxai edit --option <name> --overwrite --new <value>` command to replace it. |
| 6 Search Console | Skips verification when `gsc sites` lists `<site>/` with a permission other than `siteUnverifiedUser`. Otherwise it gets a `META` token, saves it to `plx_kit_gsc_verification`, checks that the homepage shows the tag, and asks Google to verify. Then it adds `<site>/` if missing and submits the sitemap if not yet listed: the first `Sitemap:` line in `robots.txt` on the site, else `<site>/wp-sitemap.xml`. |
| 7 Live check | Fetches the homepage with a cache-busting query. Each ID found once prints `OK`; missing or repeated IDs print `WARN`. Other `G-`, `GTM-`, or `UA-` IDs on the page print `WARN` about double counting. Then it prints GA4 realtime `activeUsers` for the last 30 minutes. |

- If the homepage lacks the verification tag, step 6 stops with `ERR the homepage does not show the verification meta tag yet.` Update and activate Pluximo Site Kit, clear any page cache, and run setup again.
- The WordPress writes appear in `plxai log` as `google setup: saved option <name>=<value>`. Unlike other writes, setup reads the current option values first instead of skipping repeats through the journal.
- Realtime counts only visitors who click **Allow** on Site Kit's cookie notice. Test in a private window.

### GA4

```
plxai ga4 accounts                                   # accounts and their properties
plxai ga4 properties --account 123
plxai ga4 create-property --account 123 --name "My shop" --timezone Europe/London --currency GBP
plxai ga4 streams 456
plxai ga4 create-stream 456 --url https://example.com --name "Website"
plxai ga4 report 456 --metrics activeUsers,sessions --dimensions date --start 28daysAgo --end today --limit 25
plxai ga4 realtime 456
plxai ga4 delete-property 456                        # dry run
plxai ga4 delete-account 123                         # dry run for the entire account
```

- To start a new account or set data retention, use [`google setup`](#one-command-setup). It opens Google's Terms of Service page for a new account and sets event data retention to 14 months.
- `create-property` requires an existing Analytics account and defaults to time zone `UTC` and currency `USD`.
- `report` and `realtime` accept `--json` for a full Data API request body.
- Deleting an account includes all its properties and their streams. To keep the account, target only the property. [GA4 Trash](https://support.google.com/analytics/answer/9305176?hl=en) allows recovery for 35 days.

### Tag Manager

```
plxai gtm accounts
plxai gtm containers 111
plxai gtm create-container 111 --name "example.com" --context web
plxai gtm workspaces 111 222
plxai gtm list tags 111 222 --workspace 3
plxai gtm create tag 111 222 --json @.agents/tag.json --workspace 3
plxai gtm publish 111 222 --name "v2" --notes "Add GA4 tag"
plxai gtm delete-container 111 222                   # dry run
```

- `--context` is `web` by default. Google also accepts `server`, `android`, `ios`, and `amp`.
- Use `list` with `tags`, `triggers`, or `variables` and `create` with `tag`, `trigger`, or `variable`. Without `--workspace`, `list`, `create`, and `publish` use the container's first workspace.
- `publish` creates a version from the workspace and publishes it. It stops if Google reports a compiler error.
- A preview only needs read access. For a confirmed deletion, sign in with `plxai google auth --allow-delete` and check `plxai google status` for `tagmanager.delete.containers`.
- The account remains available after container deletion. To delete an account, use the Tag Manager website. You can [restore a container from Trash](https://support.google.com/tagmanager/answer/7106144?hl=en) for 30 days. Republish it after restoring.

### Search Console

```
plxai gsc sites
plxai gsc add-site https://example.com/
plxai gsc add-site sc-domain:example.com
plxai gsc report https://example.com/ --dimensions query,page --start 28daysAgo --limit 25
plxai gsc sitemaps https://example.com/
plxai gsc submit-sitemap https://example.com/ https://example.com/sitemap.xml
plxai gsc inspect https://example.com/ https://example.com/about/
plxai gsc remove-site https://example.com/           # dry run
```

- `<site>` is a URL-prefix property such as `https://example.com/` or a domain property such as `sc-domain:example.com`, written as `gsc sites` lists it.
- To verify ownership, use [`google setup`](#one-command-setup). It verifies the URL-prefix property `https://example.com/` with a meta tag that Pluximo Site Kit prints. plxai has no DNS verification, so a Domain property (`sc-domain:`) must be verified in Search Console.
- `add-site` adds a property to your list without verifying it. Check ownership in Search Console and complete verification if prompted.
- `remove-site` removes the property from your list without erasing historical search data. **If you are the last verified owner, all users lose access.** [Google explains how to regain access](https://support.google.com/webmasters/answer/9357768?hl=en). You may need to verify ownership again.

### How do Google deletes stay safe?

The four commands below accept a matching `--confirm` on the first call. The CLI does not require a previous preview or prompt for approval. **For a preview, omit `--confirm` entirely.** Adding `--dry-run` does not override a matching `--confirm`. When working with an agent, review the preview together and approve the exact targets before the agent supplies `--confirm`.

1. **Dry run by default.** Without `--confirm`, the command prints the resource and what is inside it, then `DRY RUN nothing deleted`. GA4 accounts list their properties, GA4 properties list their data streams, GTM containers list their workspaces, and Search Console sites list their sitemaps.
2. **Confirm with the exact ID.** `--confirm` must repeat the same account ID, property ID, container ID, or site. A different value stops with `ERR --confirm ... does not match` and deletes nothing.
3. **Check after delete.** After Google accepts the delete, plxai lists the resources again. If Google still lists the deleted one, plxai prints an `ERR` line instead of `OK`.

These are **separate alternatives** for approved deletions. Use only the command for the target you reviewed. The GTM confirmation takes the numeric container ID, and the Search Console confirmation includes the exact URL or domain property.

| Target | Example after approval |
|---|---|
| GA4 property | `plxai ga4 delete-property 456 --confirm 456` |
| Entire GA4 account | `plxai ga4 delete-account 123 --confirm 123` |
| GTM container | `plxai gtm delete-container 111 222 --confirm 222` |
| Search Console property | `plxai gsc remove-site https://example.com/ --confirm https://example.com/` |

After a [full reset](16-google-analytics-tag-manager-search-console.md#how-do-i-start-fresh), run `plxai ga4 accounts`, `plxai gtm accounts`, `plxai gtm containers 111` (use your account ID), and `plxai gsc sites` again. Check that only the approved targets are gone. These commands leave WordPress tracking code in place.

The list, create, report, inspect, and publish commands accept `--raw` to print Google's JSON response. `google setup`, `add-site`, and `submit-sitemap` do not.

## Multisite

```
plxai me                                         # lists the network's site URLs
plxai find support --site https://example.com/support
plxai read 123 --outline --site https://example.com/support
```

- Pair the network's main site once. Add `--site <url>` after any site command to work on another site in the network. Before the command, it fails with `unknown command --site`.
- The URL must be the paired site or a path below it with plain characters, and it must exactly match a URL that `plxai me` lists. Each `--site` call asks the paired site for that list first. Do not pair or trust a subsite separately.
- Requests go to the subsite's own `/wp-json/ai-bridge/v1/` routes with the same key, so the subsite's own license and permission checks apply.
- Each subsite keeps its own cache, local index, and write journal, because subsites reuse post IDs.
- A subsite needs its own license, or a paid, active Agency plan on the main site. Otherwise the call returns `pluximo_license_required`.
- If `me` lists no sites, the site runs a plugin version older than `--site`.

## Firewall retry

If a host firewall blocks a write with HTTP 403 or 406 and a non-JSON reply, first check with a read that the site did not save the change. Then run the same command again with `--armor`. `plxai` retries blocked reads this way on its own.
