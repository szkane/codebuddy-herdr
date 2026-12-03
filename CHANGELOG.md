# Changelog

All notable changes to this project are documented here.

## [0.3.0] - 2026-12-03

### Added

- App-side native resume through OSC 7577: on `SessionStart`, when herdr-core 0.1.23+ provides `OSC7577_TOKEN`, report the signed resume command so a kept terminal comes back as CodeBuddy after a core stop or reboot.
- Windows OSC reporting through `CONOUT$`, because Windows has no `/dev/tty`. This is implemented but has not been verified on a real Windows host.
- `HERDR_NOTIFY_AGENT_PID` as an advanced/test override for the OSC 7577 PID.

### Changed

- Verified with CodeBuddy 2.188.1, herdr-core 0.1.23, herdr-app 0.1.18 and herdr 0.9.5.
- Documented the Git for Windows requirement for CodeBuddy command hooks, and the POSIX-only limit for app-side resume.
- The app no longer needs a session-reporting API for resume; the remaining upstream gaps are the built-in + menu entry and the TUI integration target.

### Fixed

- Windows reports now target `CONOUT$` instead of the non-existent `/dev/tty`; confirmation on a real Windows host is still pending.
- `notify.sh` converts drive-letter paths with `cygpath` so Git Bash on Windows finds `index.js`.

## [0.2.2] - 2026-11-23

### Changed

- A failed turn (`StopFailure`) now reports OSC `error` to the Herdr app, which treats it as needing attention. The TUI still receives `blocked`, because `pane report-agent` has no error word.
- `error` now survives a late `idle_prompt`, like `done`.

### Docs

- Documented the project goals: weekly Herdr upstream sync, CodeBuddy CLI tracking, and parity with the Claude Code experience.
- Refreshed verified versions: CodeBuddy 2.185.0, herdr-core 0.1.22, herdr-app 0.1.16 and herdr 0.9.5; TUI native resume needs herdr 0.9.2 or newer.
- Recorded the latest upstream parity check and the still-missing built-in CodeBuddy entry.

## [0.2.1] - 2026-11-12

### Security

- Status messages no longer include prompt or MCP text; only tool names and file paths are copied.
- OSC output is restricted to `/dev/tty` or a file under the system temp directory; symlinks and FIFOs are refused and `O_NOFOLLOW` is used.
- State now lives in a user-owned 0700 directory with 0600 atomic writes, `O_NOFOLLOW`, and a per-session lock.
- Hook stdin is capped at 1 MiB; oversized input recovers only event, session and tool name.
- `HERDR_NOTIFY_TTY` and `HERDR_NOTIFY_DEBUG` writes are hardened; `notify.sh` validates the Node path and always exits 0.

### Fixed

- `/clear` now clears the TUI resume command instead of keeping the old session.
- Session state keys are hashed, removing collisions between similar session ids.
- `seq` is monotonic across parallel hooks.
- Unexpected exceptions can no longer produce a nonzero hook exit.

### Changed

- Status messages are terse: `working` replaces prompt text, `waiting for input` replaces MCP text.
- Plugin and marketplace versions are now 0.2.1.

## [0.2.0] - 2026-11-12

### Added

- CodeBuddy marketplace manifest (`.codebuddy-plugin/marketplace.json`), so the plugin installs with `/plugin marketplace add szkane/codebuddy-herdr` and `/plugin install herdr-notify@codebuddy-herdr`.
- TUI native resume: every `pane report-agent` call carries `--agent-session-id <id> -- codebuddy --resume <id>`.
- Optional Herdr Core template at `examples/herdr-core-templates/codebuddy.md` for `hc run codebuddy "task"`.

### Changed

- `StopFailure` now reports `blocked` with `turn failed` instead of OSC `error`, because the Herdr app only renders working/blocked/done/idle.
- Plugin and package versions are now 0.2.0.

## [0.1.0] - 2026-11-12

### Added

- Initial release: OSC 7501 state reporting for the Herdr app, `pane report-agent` for the Herdr TUI, blocked recovery, and monotonic sequence numbers.