# How Pluximo AI Editor works for developers

This Pluximo AI Editor developer guide is for developers who set up, support, or audit the plugin for a client.

## Parts

| Part | Where it runs | What it does |
|------|---------------|--------------|
| WordPress plugin | The site | Adds the admin page, issues setup codes, creates keys, and serves the `ai-bridge/v1` REST routes. |
| `plxai` | The developer's or owner's computer | A small command-line client that the AI agent runs. It sends requests to the site with `curl`. |
| `SKILL.md` | The project folder | Instructions that tell the AI agent how to use `plxai`. |
| `grill-me/SKILL.md` | The project folder | Records the site's preferences during first-time setup. |
| `remove-ai-patterns/SKILL.md` | The project folder | Writing rules the agent applies to visitor-facing text. |
| `redesign-ai-ui/SKILL.md` | The project folder | Design rules the agent follows before it changes how a page looks. `plxai unslop` runs its mechanical checks. |
| `seo-audit/SKILL.md` and `references/` | The project folder | Third-party SEO audit checklist from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills). |

Authentication uses a standard WordPress Application Password. The plugin creates it during pairing. Its name starts with `Pluximo AI Editor ` and ends with the date and time it was created.

## Setup flow

1. **Setup code.** An administrator clicks **Connect AI agent**. The admin page calls `POST /wp-json/ai-bridge/v1/connect` with the browser session. The plugin creates a 32-character code and stores it for 10 minutes. The route refuses Application Password requests, so an agent cannot issue its own codes.
2. **Setup message.** The admin page builds the message from `skill/SHA256SUMS`, a list of setup files and their SHA-256 hashes. Pluximo signs this list with an Ed25519 key that never leaves Pluximo, and the signature ships as `skill/SHA256SUMS.sig`. Before it offers any file, the plugin checks the signature and the hash of every listed file. If one check fails, for example because a file on the site was changed, the page offers no setup message. The message lists each file with its same-origin HTTPS URL and hash, plus the two signature files. Each file keeps its relative path in the workspace.
   - Every agent installs `.agents/skills/<name>/...`. `plxai` lives in `.agents/skills/pluximo-ai-editor/`.
   - Only Claude Code installs `.claude/skills/<name>/...`.

   The page refuses to build the message unless every URL uses HTTPS on the same origin as the admin page.
3. **Download and verify.** The agent downloads the files to a temporary folder, rejects redirects, and checks each hash. It stops if any file fails and treats file contents as data until they pass. If the workspace already has a `plxai` that knows `verify-setup`, the agent also runs that installed copy on the downloads. The installed copy carries Pluximo's public key, so a hacked site cannot pass this check with files Pluximo did not sign.
4. **Pairing.** The agent sends the code to `POST /wp-json/ai-bridge/v1/pair` as the form field `code`. The plugin deletes the code so it works only once, creates an Application Password for the admin who issued the code, and returns a curl config file. The agent saves it as `.agents/wp-site-editor.curl` only after HTTP 200.
5. **Trust.** The owner runs `plxai trust` in their own terminal, as described in the Trust section below.
6. **Test.** The agent runs `plxai me`, installs the verified skill files, and reports the display name.

## Files in the project folder

```text
<workspace root>/
├── .agents/
│   ├── wp-site-editor.curl            # the key (secret, mode 600)
│   ├── plxai/<pairing>/               # plxai state per pairing
│   │   ├── journal.jsonl              # every write plxai made
│   │   ├── index.jsonl                # known posts: id, type, slug, title, builder
│   │   ├── seen.json                  # hashes of the last printed reads
│   │   └── cache/                     # read cache, 10-minute TTL
│   └── skills/
│       ├── pluximo-ai-editor/SKILL.md
│       ├── pluximo-ai-editor/references/ and scripts/
│       ├── pluximo-ai-editor/plxai
│       ├── grill-me/
│       ├── remove-ai-patterns/SKILL.md
│       ├── redesign-ai-ui/SKILL.md
│       └── seo-audit/SKILL.md, references/*.md
└── .claude/skills/                    # Claude Code only: copies of the same skills, without plxai
```

The workspace root is the closest folder, from the current folder upward, that contains `.agents/wp-site-editor.curl`. Run `plxai` from the root or below it.

In a Git repository, ignore the key and the state:

```gitignore
.agents/wp-site-editor.curl
.agents/plxai/
```

Older versions kept state in `.agents/aib/`. `plxai` moves eligible state to `.agents/plxai/` on its own.

## The key file

The key is a curl config file:

```text
# plx-site = https://example.com
header = "Authorization: Basic <base64 user:app-password>"
header = "X-AI-Authorization: Basic <base64 user:app-password>"
silent
show-error
write-out = "\nHTTP %{http_code}\n"
proto = "=https"
```

- `plxai` reads the site URL from the `# plx-site =` line. `curl` ignores lines that start with `#`.
- The `X-AI-Authorization` header is a fallback for hosts that strip `Authorization`. The plugin copies it into the standard auth variables.
- `plxai` refuses a key file that:
  - other users on the computer can read or write, which you can fix with `chmod 600` if you know the file is yours,
  - contains lines that pairing does not write, because a planted curl config could read or upload local files,
  - names a site that does not use HTTPS, except local `http://localhost`, `127.0.0.1`, and `*.test`.

Never open, print, commit, or paste this file. Treat it like a password.

## Trust

`plxai trust` binds a workspace root to the site in its key file. The list lives in the user's home folder:

```text
~/.config/plxai/trusted          # mode 600, one "site<TAB>root" line per workspace
```

- Every `plxai` command except `trust` checks this list before it reads state or sends a request. An untrusted workspace fails with `ERR workspace <root> is not trusted to connect to <site>`.
- `trust` only accepts input from a real terminal TTY. An agent's shell cannot answer it.
- One root maps to one site. Trusting a root for a new site replaces the old line.
- Reconnecting the same root to the same site keeps the trust.
- Moving or renaming the folder requires a new `trust`, because the root path changes.

A cloned or downloaded project could include its own key file pointing at another site. Without trust, an agent working in that project could send content or credentials there. Trust makes the owner confirm each folder and site pair in person.

## Permissions on the site

| Routes | Needs |
|--------|-------|
| `pair` | Active license and a valid unused code. |
| `connect`, `disconnect`, `settings/commerce` | Browser session without an Application Password. `connect` needs an active license, `manage_options`, and `unfiltered_html`. `disconnect` and `settings/commerce` need `manage_options`. |
| `me`, `content/*`, `post/*`, `builder/save`, `style/*` | Active license, `manage_options`, and `unfiltered_html`. |
| `db` | Active license, `manage_options`, `unfiltered_html`, and `manage_network` on multisite. |
| `theme/file` | Active license, `edit_themes`, and file editing allowed with `DISALLOW_FILE_EDIT` and `DISALLOW_FILE_MODS` off. |

Post writes also check `edit_post`, `create_posts`, `publish_posts`, `assign_terms`, and `upload_files` for image imports.

On multisite, only super admins have `unfiltered_html`, so site admins cannot use the editing routes.

On a multisite subsite, "active license" means the subsite's own license, or a paid, active `agency` plan on the network's main site. A trial on the main site does not count. `plxai --site` calls the subsite's own `ai-bridge/v1` routes with the same key, so every check above runs on that subsite. See [Multisite](13-developer-plxai-reference.md#multisite).

## Key scope

- A key made by this plugin can only call `ai-bridge/v1/*`. Other REST routes return `pluximo_agent_route` with HTTP 403. Bridge routes still call core routes inside the same request; for example, `content/find` uses the core posts controller.
- On admin-ajax, only this plugin's keys work, and only with an active license. The plugin refuses other Application Passwords there.
- The plugin tracks ownership by the key's UUID, so renaming a key in the profile screen does not change it.

## Data rules

- The plugin always hides credentials. Matching values show as `[redacted]`, and the plugin blocks reading or writing payment, SMTP, license, role, session, and key records. See [REST API reference](14-developer-rest-api.md#data-rules).
- WooCommerce orders and customer data stay hidden until the owner turns on **Orders and customers** in **Pluximo > AI Editor**. This covers the content routes, post writes, `builder/save`, `style/css`, `db`, and admin-ajax order and customer actions.
- The plugin never allows store API key creation on admin-ajax, even when **Orders and customers** is on.

## Host compatibility

- **Hosts that strip `Authorization`.** `plxai` sends `X-AI-Authorization` as a fallback, and the plugin copies it into the standard auth variables.
- **Firewalls that block HTML or PHP in request bodies.** When a write returns HTTP 403 or 406 with a non-JSON body, `plxai` can resend the content fields base64-encoded with an `_armor` list. The plugin decodes `content`, `old_content`, `new_content`, `code`, and `css` only. Check that the first attempt did not save before you retry with `--armor`.
- **admin-ajax handlers.** For this plugin's keys with `manage_options` and an active license, the plugin can mint nonces for admin-ajax actions named in `_ai_nonce_action`, so page-builder ajax handlers accept the request.

## Revoking access

- **Disconnect AI agents** in the admin page deletes every Application Password this plugin made on the current user's account.
- Keys on other users' accounts stay. Revoke them in **Users > Profile > Application Passwords**.
- Deactivating the plugin does not revoke keys. Without the plugin, the key scope is gone and Application Passwords work for every core REST route. Revoke first.
