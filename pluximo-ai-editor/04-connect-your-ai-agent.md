# How to connect an AI agent to your WordPress site

This guide shows how to connect an AI agent, such as Claude Code, Codex, or Cursor, to WordPress. It takes about 5 minutes. You do it once for each project folder.

## Step 1. Open your AI agent in your project folder

Open your AI agent, such as Claude Code, Codex, or Cursor, in the folder you want to use for this site. Keep it open.

## Step 2. Get the setup message

1. In WordPress, go to **Pluximo > AI Editor**.
2. Click **Connect AI agent**.
3. Click **Copy**.

The setup message works once and expires after 10 minutes. If it expires, click **Connect AI agent** again to get a new one.

Do not share the setup message with anyone. Anyone who uses it first can connect to your site.

## Step 3. Paste the message into your AI agent

Paste the full message into your AI agent and send it. The agent then:

1. Downloads the helper files from your site.
2. Checks that each file matches the file your site sent. If any file does not match, the agent stops.
3. Installs the helper tool in your project folder.
4. Connects to your site and saves a private connection key in your project folder.

Your agent may ask you to allow some commands or web requests. Allow the ones for your site's address.

## Step 4. Approve your computer

When the connection is ready, your agent stops and asks you to run one command in your own Terminal. Follow [Approve your computer](05-approve-your-computer.md).

This step is required. Your agent cannot do it for you.

## Step 5. Finish setup

After you approve, tell your agent you are done. The agent tests the connection, finishes the setup, and tells you your WordPress display name.

When you see your name, setup is complete. You can now [ask for changes](07-what-you-can-ask.md).

## Files added to your project folder

The agent creates a hidden folder named `.agents` in your project folder. It holds the helper tool and your connection key. If your project uses Git, the agent tells Git to ignore the key. Do not delete, share, or upload the `.agents` folder.

If you use Claude Code, the agent also copies the instructions into a hidden `.claude` folder so Claude Code can find them.
