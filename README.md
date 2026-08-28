# Notes & Commands

A scratchpad for mid-stream notes and a quick reference for the chat commands
your bot answers, side by side in one window.

Standalone Tauri v2 + React app — also vendored into
[StreamerSuite](https://github.com/BearddOddity/StreamerSuite) as one of its
launcher tools (see StreamerSuite's `VENDORING.md`).

## What it does

- **Stream Notes** — a running list you can add to without leaving the stream.
  Type and hit Enter; each note is timestamped, and hovering one reveals a
  delete button. Meant for the things you'd otherwise forget: "check audio
  levels", "thank the raid from earlier", "the new overlay needs testing".
- **Chat Commands** — a reference card for your command list (`!socials`,
  `!discord`, `!specs`, `!schedule`, `!donate`, and whatever else you add),
  each showing its trigger and the response it sends, with an on/off toggle so
  you can see at a glance which are currently live.

## Requirements

- [Node.js](https://nodejs.org) 20 or newer and the
  [Rust toolchain](https://rustup.rs), plus your platform's
  [Tauri v2 system dependencies](https://v2.tauri.app/start/prerequisites/).

Developed and tested on Windows 10/11. macOS and Linux builds should work —
Tauri supports both — but aren't regularly exercised.

## Running it

```sh
npm install
npm run tauri dev
```

`npm run tauri build` produces a release build.

## Project layout

| Path | What's in it |
|---|---|
| `src/App.tsx` | The whole app — both tabs, their state, and the seed data |
| `src/design-system/` | Shared UI kit, vendored from StreamerSuite (see below) |
| `src-tauri/` | Tauri shell. This app has no Rust logic of its own |

## Branches

**Hard rule: `main` is the standalone product and the only branch anyone builds or ships from — the StreamerSuite integration must never be merged into or otherwise land on `main`.**

- `main` — the standalone app. Build and run it independently, as above.
- `streamersuite-integration` — the StreamerSuite-adapted version (shared
  theme/settings). Not independently buildable; it's the staging copy for what's
  vendored into StreamerSuite's `src/apps/notes-commands/`.

`src/design-system/` is vendored from StreamerSuite's own
`src/design-system/` (the shared UI kit used by StreamerSuite's
launcher-native tools). Keep it in sync manually when StreamerSuite's design
system changes.

## Status and limitations

This is the least finished of the StreamerSuite tools, and it's worth being
plain about what it currently is:

- **Nothing persists.** Notes and command toggles live in React state only —
  closing the window loses them. Both lists start from the same hardcoded
  example content every launch.
- **The command list is a reference, not a bot.** It doesn't connect to Twitch,
  Kick, Joystick.tv, or Streamer.bot, and toggling a command on or off doesn't
  change what any chat bot actually does. It's a place to keep track of what
  your commands are, not the thing that runs them.
- Commands can't be added or edited in the app yet — only toggled.

Executing commands is StreamerSuite's separate Chatbot app, which is itself
still a preview.
