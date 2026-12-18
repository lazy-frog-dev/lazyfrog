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
   any time; changes to your project can be undone from its snapshots.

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
   only you approve a plan (or say "just build it"). LazyFrog tells your AI to wait for your yes
   before publishing, before anything that can't be undone and before anything involving money,
   and some steps can only go ahead once you approve them in your LazyFrog account (see below).
   Your AI can't buy a plan or enter an event for you.

Works with Claude, Claude Desktop, Claude Code, ChatGPT and Codex. More:
[lazyfrog.dev/docs](https://lazyfrog.dev/docs). Is LazyFrog itself up:
[lazyfrog.dev/status](https://lazyfrog.dev/status).

## What the connector's tools can do

The skills only guide your AI. The LazyFrog connector (`https://mcp.lazyfrog.dev/mcp`) has the
tools, and some of them act on things outside the chat. This section lists, in plain words, every
tool that can send, publish, delete or replace, cost money, or change access. Every tool is
labelled read-only or not, and most tools that change something have a read-only twin
(`project_read`, `db_read` and so on), so your AI can look without changing anything.

**What waits for you.** LazyFrog's tools tell your AI to publish only when you ask, and to check
with you before anything that can't be undone. That is guidance to your AI. These steps are also
enforced by LazyFrog itself and only go ahead once you approve them in your LazyFrog account:
deleting a project, a publish or restore that would delete live data, and every email your AI
drafts to one of your app's customers (`message`). A support request needs your AI to confirm that you asked for it.

**Send**
- `support` sends a support request or a reply to the LazyFrog team by email, when you ask for it.
- `feedback` sends the LazyFrog team your problem report or suggestion when you ask Claude to send
  one: a tool couldn't do what was needed, the guide or an error misled it, something was missing,
  a bug, or an idea. It says the kind, what was being done and what happened instead, with the
  error text (anything that looks like a key, and your project's secret values, are removed).
  Without your ask nothing is sent: LazyFrog refuses a report Claude sends without
  `user_asked: true`. We read it together with the tool calls just before it, keep it 12 months
  and delete it with your account. It never reaches anyone but us.
- `email` sends one test email to you through your app's own email provider, and changes where
  replies to your app's emails go.
- `message` drafts an email to one of your app's customers. LazyFrog sends it from your project's
  address only after you approve it (and can edit it) in your LazyFrog account.
- `forms` sets your site's automatic reply to people who fill in its forms, which goes through
  your app's own email provider and, once switched on, sends without asking each time. It also
  chooses who on your team LazyFrog itself emails about new entries.
- `project` (transfer) emails the person you are giving a project to, so they can accept it.
- `exec` and `http_request` run commands and requests in your project, and `preview_try` clicks
  and types on your preview. Your app's own code can then send mail or call other services, as it
  would for any visitor.

**Publish**
- `deploy` publishes your project to its public live address, puts an earlier version back live,
  or schedules a publish. Each of these replaces the live site.
- `project` (settings) can turn on publishing after every push (from GitHub or to LazyFrog's own
  git server), so later pushes go live without another request. It can also change the live
  address (the old one stops working after 30 days).
- `forms` (moderate) approves visitors' comments, which shows them on your live site.
- `domain` connects your own domain to the live site, changes which address is the main one, and
  disconnects a domain.
- `project` (archive) takes a live site offline; unarchive brings it back.
- `card_restore` (Restore on an archived project's card, after you confirm there) brings an
  archived project and its earlier live site back.

**Delete or replace**
- `project` deletes a project (you approve it in your account; it stays in the Trash for 7 days)
  and deletes export files.
- `project` (about, settings) rewrites the project's name and its short description.
- `db` and `db_query` change the project's database and can delete or overwrite data. A snapshot
  is taken first, and statements on the live database need your AI to confirm them.
- `fs_write`, `fs_edit`, `routing`, `look`, `service` and `exec` change, replace or remove files
  and settings in your project.
- `git` commits, pulls and pushes your project's code; a force push replaces the branch on the git
  host you connected.
- `images` (edit, place) can replace an image file or change which photo a page shows.
- `plan` (save) replaces the project's plan with a new version; earlier versions are kept.
- `secrets` stores, replaces and deletes your project's secret values.
- `forms` deletes form entries and comments, or marks them as spam.
- `ai` stores and removes the keys your app uses for an AI provider.
- `payments` (webhook) creates the webhook in your own Stripe account, replacing the one LazyFrog
  made there before.
- `snapshot` puts the project back to an earlier state; the state it replaces is kept.
- `site` copies a public website into new files in your project; starting a copy over replaces
  what it copied before.
- `job` stops a background command your AI started.

**Money**
- No tool buys a LazyFrog plan or takes money from you. Plans are chosen and paid for only in your
  LazyFrog account.
- `payments` connects your own Stripe account to your app, so your app can take payments from its
  customers. It starts no payment and charges nobody.
- `ai` uses the AI provider your app calls with your own key, and that provider bills you as it
  would anywhere else. The connector itself makes no images, video or audio; your app can still
  use any image service with your own key (kept with `secrets`).

**Access**
- `project` (transfer) gives a project to another LazyFrog account once they accept.
- `project` (settings) changes the preview's password and address (the old preview link stops
  working) and who may remix the project (make their own copy of it): private, unlisted or
  public.
- `project` (export) makes a download of the project; anyone with its link can download it for
  7 days.
- `domain` changes which addresses serve your site.
- Your AI can't invite collaborators to your account or change their roles; you do that in your
  account. You connect and disconnect AIs yourself, in your account under Connected AIs.

The tools listed above are the only ones that send, publish, delete or replace, cost money, or
change access. The rest only read, add new things to your own project (new files, your photos,
answers to the plan's questions) without replacing anything, or change settings that send,
publish or delete nothing (such as a spending cap or whether a preview is awake).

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
never sees your conversation with your AI, only the tool calls it makes and what they carry, such
as your words when you approve a plan and the problem reports you ask it to send, and doesn't sell or share
personal data for advertising. Secret values (keys, passwords) are kept out of what the tools return to your AI.
Details: [privacy policy](https://lazyfrog.dev/legal/privacy) ·
[terms](https://lazyfrog.dev/legal/terms) ·
[acceptable use](https://lazyfrog.dev/legal/acceptable-use) · support:
[support@lazyfrog.dev](mailto:support@lazyfrog.dev) or
[lazyfrog.dev/contact](https://lazyfrog.dev/contact).

## License

MIT. See [LICENSE](LICENSE).
