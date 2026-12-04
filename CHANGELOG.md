# Changelog

Release notes moved here from the README. Earlier milestones (M1 to M7) are described in the
[design document](docs/superpowers/specs/2026-11-03-claudegpt-companion-design.md), section 14.

## 0.9.0 (M9)

Smooth long chats (lazy list, cached parsing), rich answers (tables, task lists, scrolling code, charts from
validated data), narrow-panel layouts and listenable answers.

Measurements: see section 11 of
[the M9 design](docs/superpowers/specs/2026-11-05-m9-rich-ui-performance-design.md) (perf numbers measured at
af5d7bf; the later scroll fixes are checked there with harness drivers and an interleaved A/B).

## 0.8.0 (M8)

Redesigned sidebar, copy on every message, kept chat history, better context ranking, app icon and a more natural
Read Aloud voice. Chat history is stored locally in `companion.db` (secrets redacted). You can turn it off or
clear it in Settings › Privacy.

Design: [M8 UI design](docs/superpowers/specs/2026-11-05-m8-ui-design.md). Screenshots:
[docs/screenshots/m8](docs/screenshots/m8/README.md).
