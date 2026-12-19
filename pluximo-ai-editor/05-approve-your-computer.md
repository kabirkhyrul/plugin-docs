# Approve your computer with plxai trust

During setup, your AI agent asks you to approve the connection with the `plxai trust` command. You run it once per project folder in your own Terminal.

## Why you do this yourself

This step proves that you, not the AI agent, chose to connect this folder to your site. A project you download from somewhere else could hide a connection to another site. This step stops your agent from using that connection without your approval.

For this reason, the command only works when a person types the answer. It does not work when your AI agent runs it.

## Steps on a Mac

1. Open **Terminal**. Press **Command + Space**, type `Terminal`, and press **Return**.
2. Go to your project folder. Type `cd ` with a space after it, drag your project folder from Finder into the Terminal window, and press **Return**.
3. Copy the command from your agent's message and paste it into Terminal. It looks like this:

   ```
   .agents/skills/pluximo-ai-editor/plxai trust
   ```

4. Press **Return**. Terminal shows a question like this:

   ```
   Allow plxai in /Users/you/sites/my-shop to send your key to https://my-shop.com? Type yes:
   ```

5. Check two things:
   - The folder is the project folder you use for this site.
   - The site address is your site.
6. If both are correct, type `yes` and press **Return**. If either is wrong, press **Return** without typing `yes`, and contact your developer or support.
7. Terminal shows:

   ```
   OK trusted /Users/you/sites/my-shop -> https://my-shop.com
   ```

8. Go back to your AI agent and tell it you approved.

## Do I need to do this again?

You only need to run this command again in three cases:

- You connect a new project folder.
- You move or rename your project folder.
- You connect the same folder to a different site. Approving a folder for a new site replaces its old site.

You do not need to approve again when you reconnect the same folder to the same site.
