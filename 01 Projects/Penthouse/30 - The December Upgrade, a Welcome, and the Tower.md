---
tags: [penthouse, upgrade, testing, design, handoff]
created: 2027-01-01
updated: 2027-01-01
publish: true
visibility: private
project: Penthouse
summary: "Late December 2026: every dependency brought up to date, a proper welcome for new members, Offline and Do not disturb that last, a robot tester that roams the app, and an approved design for the tower. Three pull requests are open and nothing here is live yet."
---

# The December Upgrade, a Welcome, and the Tower

## In plain words

After a break, work on The Penthouse picked up again on a Mac away from home. The app was in better shape than feared. The weak spot was what a new person sees in their first minute.

Three pull requests came out of it, plus one design. **None of it is merged or live as of 1 January 2027.**

| Pull request | What it does | State on 2027-01-01 |
|---|---|---|
| #117 | Updates the dependencies and makes the app properly installable | CI green, waiting for Aim to merge |
| #118 | A welcome for new members | CI green, merges after #117 |
| #119 | Offline and Do not disturb last until you change them | CI green on 31 December's code; running again after a docs-only push |

## The upgrade (#117)

- SvelteKit 3, Vite 8, TypeScript 6 and zod 4.
- Known vulnerabilities in packages fell from 31 to 4. The 4 are in a tool only developers use.
- **The install fix.** No page linked to the app's manifest, so phones saved a plain bookmark. Chrome now offers to install the app.
- **The trap the tests caught.** With zod 4, any profile edit would have reset people's privacy settings. Fixed before it shipped.
- Opening a chat takes about the same time on the old and new production builds.
- Held back on purpose: web-push 4, TypeScript 7, Drizzle 1.0, altcha 3 and cropperjs 2. They break things or need rewrites.

## The welcome (#118)

New members used to get release notes for an app they'd never used, then an empty screen. Now they see "You have the keys", a one-press Join General button, and links to find people and groups. The install, notification and themes prompts wait until they have a chat. It doesn't say who invited them yet, because that needs a server change.

## Offline that lasts (#119)

Choosing Offline didn't stick. Reopening the app told everyone you were Available, "last online" kept moving while you were hidden, and editing your status message could un-hide you. The server used one field for both "chose Offline" and "lost connection", so it couldn't tell them apart.

- A choice now has its own field, and only Settings can change it.
- Do not disturb lasts the same way. Busy clears when you reopen the app.
- Needs migrations 059 and 060. Both only add a column.
- Anyone who wants to stay Offline must choose it once more after the deploy, because the old data can't show who chose it.
- The admin Members page still shows the real last-seen time, since it's used to spot abandoned accounts.

## Testing beyond Playwright

Bombadil now roams the app by itself while a fake housemate keeps chatting (`npm run test:explore` in `apps/web`). It found a real bug: leaving a page mid-sync raised a hidden error. The first set of rules missed 4 of 8 bugs planted on purpose. The rewritten set catches all 8.

AI testers find bugs. They're poor at predicting what people enjoy, so two or three real friends still matter.

**One slip, for the record:** a test page briefly tried to reach the live API. The browser blocked its requests and the login was fake. The server logs haven't been checked. The Bombadil runner now refuses anything but a local API.

## The tower (approved 31 December, not built)

The empty space on the Messages screen becomes your building at night. A lit window is a friend who's home.

- 16 rooms, for the people you've chatted with directly most recently. Anyone you pin keeps theirs.
- When you drift apart, the window quietly goes to someone else. Nobody is told.
- Scaffolding goes up when you ask someone to chat, until they accept or a week passes. Two at most.
- A crane stands while your newest group is under a week old and has fewer than three members. That group gets the top floor.
- A declined, blocked or unanswered request looks the same to the person who sent it.
- One building, recoloured for all seven worlds. No phones yet.

The spec is `docs/superpowers/specs/2026-12-31-tower-design.md` on the local branch `next-tower`. The mockup is [a private page](https://claude.ai/artifact/1Dt7pRqyfiHtjZEjiKHhb4).

## Decisions by Aim

- The tower goes ahead, with construction, in the Messages screen's empty space.
- "While you were out" is dropped. It feels like work, and this isn't a work app.
- End-to-end encryption comes later.
- Do not disturb lasts, Busy resets.
- No monetization for now.
- Few local branches, with clear titles.

## Housekeeping on 1 January

- Aim merged #120, a README update from a branch named `117`, while meaning to merge #117. It's harmless and stays.
- Local branches went from 39 to 5, and 29 old worktrees were removed. Everything deleted was already in `main`, except two review snapshots.
- Those snapshots and the old phase notes are in `.superpowers/archive-2027-01-01/` in the project folder, which git ignores.
- Firefox crashed on launch three times on the CI runner, then recovered. The cause is unknown.

## Known and not fixed

- Two GIF tests fail in WebKit. They fail on `main` too.
- One line on the What's new page is hard to read in the tea house world at one tablet width.

## Links

- Previous: [[29 - 5.0.0-alpha.2 and alpha.3 Live, Phases 7 to 12]]
- Front door: [[00 - Knowledge Hub]]
- Where we are now: [[99 - Current Handoff]]
