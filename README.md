**English** · [Español](README.es.md)

# Vcity Desk

**Your Vcity stores on your desktop.** A native app for [Vcity](https://vcity.io) store
administrators, by [Otherwise Technologies LLC](https://otherwisetech.com).

Every store's conversations, today's orders and the agenda in one window, with desktop
notifications, a Dock badge and a menu-bar item that keeps watching when the window is closed.

> **This repository only holds builds and documentation.** Vcity Desk is proprietary, closed-source
> software; its source code is not here. This is where you'll find the downloads, the notes for
> each version and the place to report problems.

> **Beta.** This is the first public version. It needs a Vcity account with access to at least
> one store.

## What it does

- **Home**: the store dashboard (visits, top products, what needs attention) with the assistant
  card, like vcity.io.
- **Inbox**: every store's customer conversations, live, with quick replies shared with the web
  inbox; a notification when a new message arrives (click it to open the conversation).
- **Orders** and **Calendar**: today's orders; meetings, bookings and events by month, week or day;
  approve, reschedule or cancel bookings.
- **Projects**: the store's kanban boards with drag and drop, card details, checklists, comments
  and @mentions.
- **Team**: the team chat (channels, direct messages, threads, reactions).
- **CRM**: customers, tags, notes, deals pipeline, follow-ups and audiences.
- **Knowledge Vault**: the store's wiki with `[[wikilinks]]`, search, a graph view and optional
  two-way sync with a folder on your computer (Obsidian can open it).
- **AI panel** (⌘J): Vcity AI, the same assistant as on vcity.io.
- ⌘K searches screens, stores and pages. In English, Spanish, German, Greek, French, Italian,
  Portuguese, Russian and Chinese.

## Download and install

Requirements: **macOS 11 or later on an Apple silicon Mac** (M1 or later). Versions for Intel Macs,
Windows and Linux are **coming soon**.

1. Download **[vcity-desk-macos-arm64.zip](https://github.com/owsas/vcity-desk-releases/releases/latest/download/vcity-desk-macos-arm64.zip)**
   (or pick a version under [Releases](https://github.com/owsas/vcity-desk-releases/releases)).
2. Open the `.zip` and drag **Vcity Desk** into your **Applications** folder.
3. **The first time**, right-click (or Control-click) **Vcity Desk** → **Open** → **Open**.
   The app is signed *ad hoc* and isn't notarized by Apple yet, which is why macOS asks. If macOS
   only offers "Done" or "Move to Trash" (macOS 15 or later), go to **System Settings → Privacy &
   Security** and click **Open Anyway**. After that it opens normally.
4. Click **Sign in**: your browser opens vcity.io to approve the device, the same way as the
   `vcity` command-line tool.

You can also install it and keep it up to date with **Otherwise Hub**, the free installer for
Otherwise apps ([otherwisetech.com](https://otherwisetech.com)).

To verify the download, each release includes a `.sha256` file:

```
shasum -a 256 -c vcity-desk-macos-arm64.zip.sha256
```

## Privacy

- Vcity Desk talks only to vcity.io (its public API and realtime server), with your own account.
  Your sign-in is stored in the macOS keychain; signing out revokes the session.
- To open instantly and read offline, it keeps a cache of the last screens you opened in your
  user's cache folder, readable only by you. It's safe to delete.
- There is no tracking or analytics in the app. It checks vcity.io for a newer version at start
  and every few hours; nothing is downloaded or installed automatically.

## Report a problem or request a feature

Open an [issue](https://github.com/owsas/vcity-desk-releases/issues/new/choose) using the bug or
feature form. **Issues are public: never include personal or customer data** (names, emails,
phone numbers, messages, orders, store data, paths on your computer). Cover that data in
screenshots. We will never ask for your password or your customers' data.

For a security vulnerability, don't open an issue: read [SECURITY.md](SECURITY.md).

## License

Proprietary software. © 2026 Otherwise Technologies LLC, Wyoming, USA. All rights reserved. See
[LICENSE](LICENSE). Use of the Vcity service is governed by the
[Vcity terms](https://vcity.io/terms-and-conditions). Third-party components keep their own licenses:
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Changes by version:
[CHANGELOG.md](CHANGELOG.md).
