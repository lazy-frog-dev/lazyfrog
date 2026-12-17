# LazyFrog

**Your AI builds the app. LazyFrog gives it a home.**

You can already ask Claude or ChatGPT to make a website or an app. The hard part comes after:
where does it run, where is its data kept, and how do other people use it? LazyFrog answers that
without you leaving the chat.

## How it works

1. **Connect LazyFrog to your AI once.** Claude, ChatGPT, Claude Code or Codex: one sign-in, no
   keys to copy.
2. **Say what you want.** "Make a booking page for my yoga studio." Your AI builds it on LazyFrog,
   with a real database, and gives you a preview link to open on your phone while you talk.
3. **Say "publish it".** It goes live at its own address, or on your own domain. Ask for changes
   any time; every change can be undone.

No servers, no hosting dashboard, no config files. If you're a developer, it's all real
underneath: any language or framework your AI can write (Node, Python, PHP, Go, Ruby, Java and
more), a real database, git, and a full export whenever you want it.

**Free to try.** Building and previewing are free; going live starts at $9 a month.
[See what people build →](https://lazyfrog.dev/blueprints)

## What this plugin adds

The LazyFrog connector, plus six skills that guide your AI through the common jobs:

| Skill | When it helps |
|---|---|
| make-it-real | You made a prototype in the chat and want it to become a real app with its own address and kept data. |
| deploy-from-here | You work on the code in a checkout and want `git push` to update the preview. |
| check-my-site | You want to know how the site is doing: status, logs, screenshots, form entries, live data. Changes nothing. |
| go-live | You are ready to publish, or want to connect your own domain. |
| fix-it | Something is broken or looks wrong, and you want it fixed without a redesign. |
| enter-lf-games | You built a game and want to enter it in LF Games, LazyFrog's yearly game jam. |

## Install

In Claude Code:

```
/plugin marketplace add lazy-frog-dev/lazyfrog
/plugin install lazyfrog@lazyfrog
```

Or in a terminal: `claude plugin marketplace add lazy-frog-dev/lazyfrog`, then
`claude plugin install lazyfrog@lazyfrog`. For Claude, Claude Desktop, ChatGPT and Codex, connect
LazyFrog as a connector instead: [lazyfrog.dev/connect](https://lazyfrog.dev/connect).

## Use it

1. Install the plugin, then connect LazyFrog when your AI app asks (or from the plugin's
   connectors). You sign in to your LazyFrog account and choose what your AI may do; you can
   disconnect it at any time in your account under Connected AIs.
2. Ask in your own words: "Make this a real app", "Is my site up?", "Publish it", "Connect my
   domain", "The menu is broken on phones". The matching skill guides your AI through the steps,
   and LazyFrog's own guide (a tool of the connector) has the detail.
3. For something new, your AI shows you a short plan and asks what only you know, then waits:
   only you approve a plan (or say "just build it"). Things that cannot be undone, publishing and
   anything involving money wait for your yes too. Your AI never pays for anything and never
   enters an event for you.

Works with Claude, Claude Desktop, Claude Code, ChatGPT and Codex. More:
[lazyfrog.dev/docs](https://lazyfrog.dev/docs). Is LazyFrog itself up:
[lazyfrog.dev/status](https://lazyfrog.dev/status).

## What the connector's tools can do

The skills only guide your AI. The LazyFrog connector (`https://mcp.lazyfrog.dev/mcp`) has the
tools, and some of them act on things outside the chat. In plain words, here is everything they
can send, publish, delete, pay for or change access to. Every tool is labelled read-only or not,
and every tool that changes something also has a read-only twin, so your AI can look without
changing anything.

**Send**
- `support` sends a support request or a reply to the LazyFrog team by email, only when you asked
  for it and saw the text.
- `email` sends one test email to you, from your app's own email provider.
- `message` drafts an email to one of your app's customers. LazyFrog sends it from your project's
  address only after you approve it (and can edit it) in your LazyFrog account. The AI itself
  sends nothing.
- `project` (transfer) emails the person you are giving a project to, so they can accept it.
- `exec` and `http_request` run commands and requests in your project, and your app's own code can
  send mail or call other services.

**Publish**
- `deploy` publishes your project to its public live address, puts an earlier version back live,
  or schedules a publish. It replaces the live site. Your AI publishes only when you ask it to in
  the conversation, and a publish that would delete live data also needs your approval in your
  LazyFrog account.
- `domain` connects your own domain to the live site, changes which address is the main one, and
  disconnects a domain.
- `project` (archive) takes a live site offline; unarchive brings it back.

**Delete or replace**
- `project` deletes a project (you approve it in your account; it stays in the Trash for 7 days)
  and deletes export files.
- `db` and `db_query` change the project's database and can delete or overwrite data. A snapshot
  is taken first, and changes to the live database need confirmation.
- `fs_write`, `fs_edit`, `routing`, `look`, `service`, `exec` and `git` change, replace or remove
  files and settings in your project. `git` can push to a git host you connect.
- `secrets` stores, replaces and deletes your project's secret values; the values are never shown
  to your AI.
- `forms` deletes form entries or marks them as spam.
- `ai` stores and removes the keys your app uses for an AI provider.
- `snapshot` puts the project back to an earlier state; the state it replaces is kept.

**Pay**
- Nothing in the connector pays for anything or takes money. Plans are chosen and paid for only in
  your LazyFrog account, never in the chat.
- `payments` connects your own Stripe account to your app, so your app can take payments from its
  customers. It starts no payment and charges nobody.
- `images` creates images with your own image provider's key, so that provider may bill you for
  them, as it would anywhere else.

**Change access**
- `project` (transfer) gives a project to another LazyFrog account once they accept, and
  `project` (settings) changes who can see a project's preview (its password and visibility).
- `domain` changes which addresses serve your site.
- Your AI can't invite collaborators to your account or change their roles; you do that in your
  account. You connect and disconnect AIs
  yourself, in your account under Connected AIs.

## Plans

Free is for building and trying: one project with a database, snapshots and a preview at its own
address that anyone with the link can open while the month's preview hours last. Free has no
live site: publishing, at `name.lazyfrog.app` or your own domain, starts with Hobby ($9 a month);
Pro ($29) and Business ($79) are for more and bigger sites (prices a month, before tax). You
choose and change your plan in your LazyFrog account, never in the chat. Details:
[lazyfrog.dev/pricing](https://lazyfrog.dev/pricing).

## What data it sends

The skills are text only: they run no code and send nothing themselves. Everything goes through
the **LazyFrog connector** at `https://mcp.lazyfrog.dev/mcp`, signed in as you: what you ask your
AI to build or check (code, files, database queries and their answers, settings) travels between
your AI app and **your LazyFrog account**, and stays in your account and your projects. LazyFrog
never sees your conversation with your AI, only the tool calls it makes, and doesn't sell or share
personal data for advertising. Secret values (keys, passwords) are never shown to your AI.
Details: [privacy policy](https://lazyfrog.dev/legal/privacy) ·
[terms](https://lazyfrog.dev/legal/terms) ·
[acceptable use](https://lazyfrog.dev/legal/acceptable-use) · support:
[support@lazyfrog.dev](mailto:support@lazyfrog.dev) or
[lazyfrog.dev/contact](https://lazyfrog.dev/contact).

## License

MIT. See [LICENSE](LICENSE).
