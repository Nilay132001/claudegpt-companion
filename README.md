# ClaudeGPT Companion

[![Tests](https://github.com/Nilay132001/claudegpt-companion/actions/workflows/tests.yml/badge.svg)](https://github.com/Nilay132001/claudegpt-companion/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A native macOS sidebar that sits to the left of Claude Code Desktop and explains, in plain language, what the
focused Claude session is doing. It answers with your existing ChatGPT subscription through OpenAI's official
Codex app-server, so there are no API keys. Claude Code stays unchanged and remains the coding agent; the
companion only reads the session transcript and the same repository, and never writes to either.

<p>
  <img src="docs/screenshots/m8/chat-light.png" alt="Companion chat panel with a question, the context items sent, and a Markdown answer with a code block" width="420">
  <img src="docs/screenshots/m8/context-dark.png" alt="The context items sent with a question, opened, in dark mode" width="420">
</p>

Screenshots use synthetic demo data only ([details](docs/screenshots/m8/README.md)).

## Features

- Explains code, Claude's last message, test failures and Jira tickets in plain language.
- Follows the selected Claude session (pinned, or the focused one) and reads its exact worktree, including
  uncommitted changes.
- Sends only the transcript delta since the last question, capped at 12 KB, with a preview you can trim. Sharing
  mode is Off, Ask each time (default) or Automatic.
- "View what was sent" on every message shows the exact context block.
- Read-only Jira lookups (get issue, search, comments) through the companion's own proxy.
- Local chat history (can be turned off or cleared in Settings › Privacy), copy on every message.
- Rich answers: tables, task lists, scrolling code blocks and charts from validated data.
- Microphone dictation and Read Aloud with on-device macOS speech.
- Optional "follow Claude window" mode using the public Accessibility API (opt-in) and a global hotkey.

## How it works

The SwiftUI app handles windows, speech and settings. All other logic lives in `companiond`, a Node/TypeScript
daemon the app runs as a child process and talks to over JSON lines on stdio (no network port). `companiond`
reads Claude's session records and JSONL transcripts, builds a redacted context block, and drives one Codex
app-server per approved repository. Codex reaches the repository only through `companion-readonly`, a small MCP
server jailed with macOS Seatbelt to one root, reached through a relay socket that checks a one-time token per
thread.

```mermaid
flowchart LR
    claude["Claude Code Desktop<br/>(unchanged)"] -- "session records and<br/>JSONL transcripts (read-only)" --> daemon
    app["SwiftUI app<br/>panel, chat, settings, speech"] <-- "JSON lines over stdio" --> daemon["companiond<br/>(Node/TypeScript)"]
    daemon -- "redacted context +<br/>question" --> codex["Codex app-server<br/>(one per approved root,<br/>ChatGPT sign-in)"]
    codex -- "MCP via relay socket<br/>(one-time token)" --> ro["companion-readonly<br/>Seatbelt jail, one root"]
    codex -- "MCP via relay socket" --> jira["companion-jira<br/>3 read tools, HTTPS only"]
    ro -- "list, read, search,<br/>git status, git diff" --> repo[("Repository / worktree")]
    daemon --> db[("companion.db<br/>SQLite")]
```

Full details: [design document](docs/superpowers/specs/2026-11-03-claudegpt-companion-design.md) and
[Phase 1 findings](docs/findings/2026-11-03-phase1-poc.md).

## Security and privacy

- Read-only. The repository tools are `list_dir`, `read_file`, `search`, `git_status` and `git_diff`, run under a
  Seatbelt jail limited to one approved root. Git runs only through a guarded wrapper (SafeGit). Codex itself runs
  under its own Seatbelt profile, and the thread's working directory is an empty companion folder.
- Repository access is off until you approve a repo. Approving `$HOME`, `/`, a folder containing `$HOME` or a
  non-Git folder is refused. Approvals can be revoked in Settings.
- Never writes under `~/.claude`, Claude's Application Support or any project, and installs nothing into Claude.
- Raw transcripts are never sent. Transcript, file and Jira text is wrapped as untrusted data.
- Secrets redaction masks common shapes (PEM blocks, JWTs, common provider tokens, `password=`-style pairs, URLs
  with credentials, long high-entropy strings) in context and tool output before it reaches Codex, and in stored
  history. Redaction reduces risk; it does not guarantee every secret is removed. The preview is the real control.
- Storage: `~/Library/Application Support/ClaudeGPTCompanion/` (folder 0700, `companion.db` 0600). The ChatGPT
  login uses a separate Codex home with its token in the macOS Keychain; the companion never reads or logs it.
  The Jira credential is stored in the app's Keychain entry.
- The daemon starts with a minimal environment, so API keys in the app's environment never reach it. Logs carry
  no message bodies or tokens.

## Requirements

- A Mac with Apple silicon, macOS 26 or newer.
- Xcode command-line tools (`xcode-select --install`).
- A ChatGPT plan that includes Codex.
- To build: full Xcode (Swift 6.2) and Node 24 or newer. The app bundles its own pinned Node.

## Install

There is no download; you build the app from this repository and install it from a DMG. See the
[install guide](docs/install.md) and the [signing notes](docs/signing.md).

## Development

```bash
(cd companiond && npm ci && npm test && npm run typecheck)
(cd app && swift test)
bash scripts/build-app.sh && bash scripts/smoke-bundle.sh
bash scripts/package-app.sh && bash scripts/test-packaging.sh
bash scripts/check-repo.sh
```

`npm run itest` in `companiond` runs the integration tests against a real Codex. CI
([tests.yml](.github/workflows/tests.yml)) runs the Node tests on Ubuntu and macOS (where the Seatbelt tests run),
and the Swift tests, bundle build, smoke test and packaging on macOS 26.
[repo-hygiene.yml](.github/workflows/repo-hygiene.yml) runs gitleaks over the full history and
`scripts/check-repo.sh`.

The original Phase 1 proof of concept is kept in `poc/codex` (Node 22+):

```bash
cd poc/codex && npm install
node poc.mjs login
node poc.mjs chat /path/to/repo
node poc.mjs attack /path/to/repo   # checks that shell, writes and secret reads are blocked
```

## Project status

Milestones M1 to M9 are implemented (current version 0.9.0). The owner checklists in
[docs/manual](docs/manual/m9-checklist.md) are still pending. Release notes: [CHANGELOG.md](CHANGELOG.md).

This is an independent personal project, not affiliated with Anthropic or OpenAI.

## License

[MIT](LICENSE)
