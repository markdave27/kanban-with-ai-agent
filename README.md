# Kanban with AI Agent

A Claude Code plugin that gives each project a kanban board. The board is a private claude.ai
artifact where you drag cards between Backlog, To do, Ongoing, On hold, Pending, Done and
Cancelled. Claude seeds it with real tasks and reconciles it with what each session actually did.

## Install

In Claude Code:

```
/plugin marketplace add markdave27/kanban-with-ai-agent
/plugin install kanban-with-ai-agent@kanban-with-ai-agent
```

Then, in any project, ask Claude for "a kanban board for this project" or run
`/kanban-with-ai-agent:kanban-with-ai-agent`.

You can also add a word after the command:

```
/kanban-with-ai-agent:kanban-with-ai-agent add Fix the login button
/kanban-with-ai-agent:kanban-with-ai-agent sync
/kanban-with-ai-agent:kanban-with-ai-agent open
```

### Installed it as kanban-with-claude?

Version 2.0.0 renamed the plugin and its GitHub repo (the old URL redirects). Your boards, their
links and tasks aren't affected, and Claude moves your board list to `~/.claude/kanban-with-ai-agent/`
the first time it needs it. Switch over once:

```
/plugin uninstall kanban-with-claude@kanban-with-claude
/plugin marketplace remove kanban-with-claude
/plugin marketplace add markdave27/kanban-with-ai-agent
/plugin install kanban-with-ai-agent@kanban-with-ai-agent
```

## Cards

Every card is a user story: Title, As a, I want to, So that. Three more fields are optional:
The Guardrails (what must not be touched or exposed), Done If (the checks that mean the task is
finished) and URL. Only the title is required.

**Generate Prompt** in the task window turns a card into a prompt you can paste into any AI
tool. It needs Title, As a, I want to, So that, The Guardrails and Done If, and tells you which
ones are still empty. Copy puts the prompt on your clipboard.

**Images.** Add screenshots to a card with Add images, by pasting, or by dropping them in. Each
image gets a tag like `[img1]` that you can mention in any field, and the generated prompt lists
the images by tag. Each image's Copy button puts it on your clipboard so you can paste it into an AI chat
next to the prompt. Claude Code can fetch the images from the board itself.

**Nothing typed is lost.** The task window saves a draft in your browser as you type. If it
closes by accident, reopen the card (or New task) and choose Restore. Cancel or Esc asks before
throwing away unsaved changes.

## Works best with Nate Herk's session handoff

The board gets synced at the end of each session. That fits well with the session handoff in
Nate Herk's [Cache Keeper](https://github.com/nateherkai/claude-code-mods) mod, which writes a
summary of the session so a fresh chat can carry on.

Install it:

```
/plugin marketplace add nateherkai/claude-code-mods
/plugin install cache-keeper@nateherk-mods
```

Then open a new chat, since mods load when a chat starts. Cache Keeper needs Claude Code 2.1.287
or later and mods turned on for your account. Anthropic is turning mods on gradually; run
`claude plugin test` in a terminal to check ("no hooks module to load" means they're on).

At the end of a session:

1. Type "session handoff".
2. Claude writes the handoff summary and syncs the board. The summary includes a QA board section
   listing the cards you need to move.
3. Copy the whole summary.
4. Type `/clear`.
5. Paste the summary as your first message.
6. Claude picks up where the last session stopped and checks the board again.

With Cache Keeper, the handoff button or `/handoff` writes the summary, clears the chat and pastes
the summary in for you.

## Nice to have: Nate's Token Dashboard

[Token Dashboard](https://github.com/nateherkai/token-dashboard) reads the session files Claude
Code saves on your computer and shows where your tokens go: cost per prompt, the tools and files
that use the most, and how projects compare. It runs locally and needs Python 3.8 or newer. To set
it up, follow the install steps in its
[README](https://github.com/nateherkai/token-dashboard#readme).

## Get updates

```
/plugin marketplace update kanban-with-ai-agent
```

To update automatically, open `/plugin`, go to **Marketplaces**, select `kanban-with-ai-agent` and
turn on auto-update. Your boards and their tasks aren't touched by an update. Claude offers to
upgrade existing boards when the board template changes.

A new release arrives only when the plugin's version number goes up, so you won't receive
unfinished work. See [Releases](https://github.com/markdave27/kanban-with-ai-agent/releases) for what changed.

## Where things live

- `.claude/kanban.json` in each project: that project's board link. Commit it.
- `~/.claude/kanban-with-ai-agent/boards.json`: your list of boards, kept outside the plugin so
  updates don't touch it.

## What it runs, stores and sends

- **Runs:** no scripts. Claude fills in the board template and writes the first tasks with its own
  file tools, and reads the clock with the system `date` command for timestamps.
- **Stores locally:** `.claude/kanban.json` in each project, the board list in
  `~/.claude/kanban-with-ai-agent/boards.json`, and unsaved task drafts in your browser's local storage.
- **Stores on claude.ai:** each board is a private claude.ai artifact in your own account. Its
  tasks live in the artifact's database and its images in the artifact's file storage. Nothing is
  shared unless you share the board yourself.
- **Sends:** the board page loads its two fonts from Google Fonts (fonts.googleapis.com). There is
  no analytics or tracking, no other outside service, and the plugin never reads or sends credentials.

## Support

Report a problem or ask a question in
[GitHub Issues](https://github.com/markdave27/kanban-with-ai-agent/issues). Include the plugin
version from `/plugin` and what you asked Claude to do.

## Requirements

A claude.ai account with artifacts.
