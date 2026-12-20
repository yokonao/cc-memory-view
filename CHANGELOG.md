# Changelog

## v0.0.10 - 2026-12-20

### Security

- Built with Go 1.27.5, which includes security fixes to the `encoding/json`, `encoding/json/v2`, `mime`, `mime/multipart`, and `net/http` packages.

### Changed

- Memory files are rendered with goldmark v2.2.0 instead of v1.

## v0.0.9 - 2026-11-17

### Fixed

- A memory file that can't be read, such as a dangling symlink or one without read permission, is skipped and reported on stderr instead of hiding its project or every project.
- Memory files that aren't regular files, such as named pipes, are skipped instead of hanging.

## v0.0.8 - 2026-11-13

### Fixed

- Paths under home whose first name starts with `..`, such as `~/..foo`, are shown as `~/...`.
- Memory files under the projects directory whose path starts with `..`, such as `..notes.md`, are no longer treated as outside it.

## v0.0.7 - 2026-10-23

### Security

- Built with Go 1.27.3, whose `crypto/x509` distrusts the compromised eMudhra intermediate CAs.

## v0.0.6 - 2026-10-16

### Removed

- Auditing memory with Claude Code from the web UI, and the `audit` commands it used.
- `check` and the issues the web UI showed; its rules rarely found anything Claude Code doesn't already keep in order. `serve` no longer takes `--stale-days`.

## v0.0.5 - 2026-10-15

### Added

- `check` reports `index_too_large` when `MEMORY.md` is over the 200 lines or 25KB Claude Code loads.
- `check` reports `hidden_chars` for invisible characters and tags imitating Claude Code's markup, such as `<system-reminder>`, which Claude Code neutralizes when it loads memory.

### Changed

- Memory is read from the directory `autoMemoryDirectory` chooses in managed, project, local or user settings.

## v0.0.4 - 2026-10-02

### Changed

- The CLI is built with Cobra: every command has `--help`, and `audit update` and `audit watch` report missing arguments.

## v0.0.3 - 2026-09-29

### Changed

- Audit sessions run in auto mode instead of `acceptEdits`, so a command outside the allowlist no longer waits for a permission prompt nobody sees.
- The home page lists projects with their latest audit, and audits of different projects run in parallel. The header's audit button is gone: start an audit from the project list.

## v0.0.2 - 2026-09-29

### Changed

- **Audit with Claude Code** audits one project at a time, in the project's directory, and suggests moving memory to a better home: the repository's docs or code, issues, pull requests, `CLAUDE.md` or a skill.
- Audit replies approve or comment on a suggestion; accept and reject are gone.
- The audit session updates the web UI with `audit update`, which merges suggestions by ID, in place of `audit post`.

### Removed

- `setup`: the audit session runs in the project's directory, which is already trusted.
- `audit rm`: the audit session deletes memory with `rm`.
- `check` no longer reports `missing_path`; path detection in code spans was too noisy to be useful.

## v0.0.1 - 2026-09-28

### Added

- `serve` browses memory across projects in the browser, styled after Claude.
- `check` lists audit candidates, as text or JSON.
- `serve --addr unix:///path.sock` listens on a Unix socket.
- **Audit with Claude Code** in the web UI starts a background `claude --bg` session that audits memory with you: its suggestions show in the web UI, where you accept, reject or comment on them and reply.
- `setup` prepares the workspace the audit session runs in.
