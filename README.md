# Paradox

**Undo for the time between commits.** Paradox is a Git companion written in Rust. It keeps a local history of every save of a file, so you can go back to how the file was ten minutes ago, even if you never committed it.

It works next to Git, not instead of it. Git stays the source of truth, and every Git operation runs your installed Git.

> **In development.** The command line and the browser UI work and are tested on Windows, macOS and Linux. There is no release yet, so please don't use it as your only safety net.

## What it does

- **Remembers every save.** Your editor or AI agent saves a file, and Paradox keeps that version locally, inside `.git`.
- **Compares and goes back.** See what changed between two saves, and rewind one file or all of them to a point in time. A rewind can itself be undone.
- **Stays out of the way.** Any other command, like `paradox status`, goes straight to Git with the same arguments and exit code.
- **Shows Git in the browser.** Branches, merges, rebases, stashes, blame and conflicts, with a confirmation before anything destructive.
- **Keeps secrets out.** Files on the secrets list, binary files and very large files are never stored.

```text
paradox init                             set it up for your editor and AI agent
paradox loops src/app.ts                 every saved version of a file
paradox compare src/app.ts 10m working   what changed in the last 10 minutes
paradox rewind src/app.ts 12             go back to version 12
paradox rewind src/app.ts undo           undo that
paradox rewind --at 14:30                every tracked file as it was at 14:30
```

## How fast it is

Medians from the [last full test run](docs/milestones/M7.md), on GitHub's machines:

| | Linux | macOS | Windows |
|---|---:|---:|---:|
| Saving one version | 6 ms | 18 ms | 74 ms |
| Scanning 50,000 files | 0.2 s | 0.2 s | 0.6 s |
| Memory of the watcher after 10 idle minutes | 11 MB | 15 MB | 9 MB |

## Build it

You need Git, Rust (stable) and Node.js. Windows also needs the Visual Studio C++ Build Tools.

```text
cd frontend
npm ci
npm run build
cd ..
cargo build --release
```

The program is then `target/release/paradox`. On Windows, build with `--target x86_64-pc-windows-msvc`.

## What's next

- Per-file history shown in the browser
- Final hardening and a first release

## Read more

- [Full reference](docs/REFERENCE.md): every command, the rules for storage and what is tested
- [Project brief](docs/PROJECT_BRIEF.md) and [milestone reports](docs/milestones)

[License](LICENSE)
