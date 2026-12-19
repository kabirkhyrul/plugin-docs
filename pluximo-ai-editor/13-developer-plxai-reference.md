# plxai command reference

This page lists all `plxai` commands. `plxai` is the command-line client the AI agent uses with Pluximo AI Editor. You can also run it yourself to check or fix things.

Run it from the workspace root or any folder below it:

```
.agents/skills/pluximo-ai-editor/plxai <command> [options]
```

The examples below shorten this to `plxai`.

## General rules

- Output uses one line per result. Every error starts with `ERR` and ends with a `hint:` line.
- Any value can be `@file` to read from a file, or `@-` to read from stdin. Put JSON in a file under `.agents/` and pass `@.agents/file.json` to avoid shell quoting problems. `plxai` refuses to read the key file this way.
- **Repeated writes.** `plxai` skips a write identical to one it already ran and prints `SKIPPED`. Add `--force` to send it again.
- **Read cache.** `plxai` caches reads for 10 minutes. Any write clears the cache. Add `--force` to fetch fresh data.
- `plxai` only sends requests to the site in the key file, or to a subsite below it that the site lists (see [Multisite](#multisite)). It refuses full URLs to other hosts.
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
