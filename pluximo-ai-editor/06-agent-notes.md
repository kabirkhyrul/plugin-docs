# Use Pluximo AI Editor with Claude Code, Codex, and Cursor

You can edit WordPress with Claude Code, Codex, Cursor, or any AI coding agent that can run commands on your computer and open web addresses. These notes cover the most common agents.

## Claude Code

- Open Claude Code in your project folder before you paste the setup message. This works in the terminal and in the Code tab of the Claude desktop app.
- Claude Code looks for instructions in the `.claude/skills` folder. The setup message gives Claude Code its own copy of the Pluximo instructions for that folder. The helper tool stays in `.agents/skills/pluximo-ai-editor/`.
- Claude Code asks before it runs commands. Allow commands that start with `.agents/skills/pluximo-ai-editor/plxai`.
- To approve your computer, use a separate Terminal window. See [Approve your computer](05-approve-your-computer.md).

## Codex

- Open Codex in your project folder before you paste the setup message.
- If Codex runs commands in a sandbox, it may block web requests to your site. The error looks like `HTTP 403: Request to ... not allowed by policy`. Approve network access for your site when Codex asks.

## Cursor

- Open your project folder in Cursor and use agent mode, not plain chat.
- Allow terminal commands for the helper tool when Cursor asks.

## Other agents

Your agent needs three capabilities:

1. It can run commands in a folder on your computer.
2. It can download files and send web requests to your site.
3. It can follow project-level instructions, or you can tell it to read `.agents/skills/pluximo-ai-editor/SKILL.md` at the start of each session.

If your agent cannot do one of these things, it tells you what is missing during setup.

## New sessions

In a new session, your agent may not load the instructions on its own. If the agent does not know how to edit your site, tell it:

> Read .agents/skills/pluximo-ai-editor/SKILL.md and use it for site changes.
