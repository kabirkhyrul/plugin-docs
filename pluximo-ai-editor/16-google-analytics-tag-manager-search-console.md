# Set up Google Analytics with AI in WordPress

You can set up Google Analytics with AI in one request. Your agent creates your Analytics property, sets up Tag Manager, proves to Search Console that you own the site, and adds the tracking to your WordPress site. You only click **I accept** on Google's terms once.

## What can the agent do?

- **Set everything up in one step:** Google Analytics, Tag Manager, Search Console, and the tracking on your site. Anything that already exists is reused, not copied.
- **Google Analytics:** list your accounts, create a property and a website data stream, keep your data for 14 months, read visitor reports, and delete an old account or property.
- **Google Tag Manager:** list your containers, create a container, add tags, triggers, and variables, publish changes, and delete an old container.
- **Google Search Console:** list your sites, prove you own your site, add a site, read search reports, submit a sitemap, check whether Google indexed a page, and remove a site from your account.

## Example requests

- "Set up Google Analytics, Tag Manager, and Search Console for example.com."
- "Show me how many visitors the site had in the last 28 days."
- "Which search terms bring people to the site?"
- "Did Google index my About page?"
- "Show me what tracks visits to my site. Wait for my approval before changing anything."

## How do I set up Google Analytics with AI in one step?

Before you start:

- Install and activate **Pluximo Site Kit** on your site. It adds the tracking and the Search Console tag to your pages.
- Your site address must start with `https://`.
- Connect Google to your agent once. See [How do I connect Google to my AI agent?](#how-do-i-connect-google-to-my-ai-agent)

Then:

1. Ask your agent: "Set up Google for example.com." Use your own site address.
2. The agent shows you which Google account it uses. Check that it belongs to your business.
3. If you have no Analytics account yet, a browser tab opens on Google's terms. Your account name is already filled in. Click **I accept**. Google requires a person for this one click.
4. If the tab shows no terms, open the link your agent gives you. Use the browser where you are signed in with the same Google account.
5. If you have no Tag Manager account yet, a second tab opens. Create the account there and name the container after your site. Google offers no other way to do this.
6. Wait. The agent creates your Analytics property, keeps your data for 14 months, publishes Tag Manager, adds the tracking to your site, proves you own the site in Search Console, and submits your sitemap.
7. Read the agent's summary. If it warns that visits count twice, see [Why would visits count twice?](#why-would-visits-count-twice)

If something stops the setup, fix it and ask again. The agent skips everything that already exists and continues where it stopped.

## How do I check that tracking works?

1. Open your site in a private browser window.
2. Click **Allow** on the cookie notice.
3. In Google Analytics, open **Reports**, then **Realtime**. Your visit shows within a minute or two.

Google Analytics only counts visitors who click **Allow**. It also skips you while you are logged in to WordPress. A Realtime count of zero right after setup is normal.

## Why would visits count twice?

Pluximo Site Kit already sends each visit to Google Analytics. If another plugin, your theme, or a Google tag inside Tag Manager sends visits too, each visit counts twice. The agent warns you when it finds other tracking on your home page or a Google tag in Tag Manager.

To fix it, remove the other tracking code, or pause the Google tag in Tag Manager. Ask your agent to help: "Show me what tracks visits to my site. Wait for my approval before changing anything."

## How does the agent prove I own my site?

Pluximo Site Kit adds a small, invisible Google verification tag to your home page. The agent asks Google to read it. You do not need to change any domain settings.

If the agent says the home page does not show the tag yet:

1. Update Pluximo Site Kit and check that it is active.
2. Clear your page cache, if your site uses one.
3. Ask the agent to set up Google again.

Keep Pluximo Site Kit active after setup. Google checks the tag again from time to time.

## How do I connect Google to my AI agent?

Ask your agent to check which Google commands your installed version of Pluximo AI Editor supports. Older versions may show reports but lack one-step setup or the options to delete resources.

If you already connected Google on this computer, ask your agent to check the saved permissions first. The same Google login is available across workspaces under your computer's user account.

1. Open [Google Cloud Console](https://console.cloud.google.com/) and sign in.
2. Choose an existing project or create one. A Cloud project holds your sign-in settings.
3. Turn on these five APIs in the project: **Google Analytics Admin API**, **Google Analytics Data API**, **Tag Manager API**, **Google Search Console API**, and **Site Verification API**. The agent needs the last one to prove you own your site.
4. Set up the consent screen. If you choose **External** and leave the app in **Testing**, add the Google address you will use as a test user.
5. Create an **OAuth client ID** and choose **Desktop app** as the type.
6. Download the client file. Save it on your computer, outside any folder you share or upload.
7. Tell the agent where you saved the file. For example, "Connect Google using the client file in Downloads." Keep the file contents private. If you only want reports, ask for **read-only access** now.
8. In the browser, choose the Google account that has access to the services you want to use. Review the permissions and click **Allow** if they match your request.
9. When the browser says "Google connected", return to your agent. Ask it to confirm that sign-in finished and list the accounts and sites it can see. Check that they belong to the right business.

For an external app in **Testing**, [Google's sign-in rules](https://developers.google.com/identity/protocols/oauth2#expiration) require you to sign in again after seven days for these permissions.

If you connected Google before one-step setup was available, sign in again before you run it. The agent tells you when this is needed.

## What should I know before I delete?

- **Google Analytics.** Removing an account moves all its properties and streams to Trash. If you want to keep the account, remove only the old property. You have [35 days to restore an account or property](https://support.google.com/analytics/answer/9305176?hl=en). After that, Google permanently deletes it.
- **Tag Manager.** Removing a container takes its tags, triggers, variables, and versions with it. You have [30 days to restore the container](https://support.google.com/tagmanager/answer/7106144?hl=en). Republish it after restoring. The empty account is reusable. Only the Tag Manager website lets you delete the account.
- **Search Console.** Removing a property from your list leaves historical search data in place. **If you are the last verified owner, everyone loses access.** Check the [ownership rules](https://support.google.com/webmasters/answer/9357768?hl=en) before removing it. You may need to verify ownership again when you add it back.
- **WordPress.** A reset can interrupt tracking. Removing resources in Google leaves the old tracking on your site. Plan when to replace it.

## How do I start fresh?

Start with a preview. You can keep any account, property, or container that still serves another site. Replace example.com with your site in this request.

> List my Analytics accounts, properties and streams, Tag Manager containers, and Search Console properties. Preview what a reset would remove for example.com. Show me the names, IDs, and exact site addresses. Wait for my approval.

1. **Review the preview.** Check each name, ID, and address. A preview leaves everything in place.
2. **Approve specific items.** For example, "Remove only Analytics property 456. Keep the account and all other properties." Use the ID from your preview.
3. **Check permissions.** The standard connection can already delete Analytics accounts and properties and remove Search Console properties if your Google role allows it. Deleting a Tag Manager container needs one extra permission. If prompted, sign in with the same Google account and review that permission. Have the agent check the targets again.
4. **For a full reset**, ask the agent to remove the approved Search Console properties for individual paths, such as `/docs/`, before the main site. Then remove the approved Tag Manager container and Analytics account. Skip any items you want to keep.
5. **Verify the result.** Ask for a fresh list from each service. Check that the approved items are gone and the ones you kept are still there. An empty Tag Manager account is expected if you removed its last container.

Afterward, you can ask the agent to reconnect without requesting the extra Tag Manager permission. Ask it to check the saved permissions after sign-in. To review or revoke access directly, open [your Google Account connections](https://myaccount.google.com/connections).

## How do I rebuild tracking?

1. After the reset, ask your agent: "Set up Google for example.com."
2. If the agent says your site still holds an old tracking ID, approve replacing it with the new one.
3. Check that tracking works. See [How do I check that tracking works?](#how-do-i-check-that-tracking-works)

## How do I disconnect Google?

Ask your agent to disconnect Google. It requests that Google revoke access and removes the saved login for your computer's user account. The local confirmation only tells you the login is gone from the computer. Check [your Google Account connections](https://myaccount.google.com/connections) and remove the app there if it still has access.

## Related pages

- [What you can ask your AI agent](07-what-you-can-ask.md)
- [AI agent WordPress permissions and safety](08-safety-and-permissions.md)
- [Troubleshooting](10-troubleshooting.md)
