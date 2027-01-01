# gitpp

[日本語](README.ja.md)

[![CI](https://github.com/kako-jun/gitpp/actions/workflows/ci.yml/badge.svg)](https://github.com/kako-jun/gitpp/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/gitpp.svg)](https://crates.io/crates/gitpp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<p>
  <a href="https://nostalgic.llll-ll.com"><img src="https://api.nostalgic.llll-ll.com/visit?action=increment&id=github-a3e288e5&format=image&theme=github" alt="Visitors" align="middle"></a>
  <a href="https://nostalgic.llll-ll.com/yokoso"><img src="https://api.nostalgic.llll-ll.com/yokoso?action=get&id=github-a3e288e5&format=image" alt="Welcome" align="middle"></a>
</p>

<p>
  <a href="https://idle-agent-hub.llll-ll.com/"><img src="https://idle-agent-hub.llll-ll.com/badge/navy.webp" width="160" alt="Spare tokens? (idle-agent-hub)"></a>
</p>

Git Personal Parallel Manager — manage 100+ Git repos with one command.

## Why gitpp?

When you maintain 100+ repos across multiple machines, the session start ritual gets old fast:

```bash
# Without gitpp — repeated for every repo
cd ~/repos/private/project-a && git pull
cd ~/repos/private/project-b && git pull
cd ~/repos/2025/tool-x       && git pull
# ... 97 more times
```

With gitpp — one command, all repos in parallel, with a live TUI:

```bash
gitpp pull
```

That covers the basic case. gitpp also solves a subtler problem: **commit author identity**.

If you have personal OSS repos, work repos, and hobby side-projects on the same machine,
setting `user.name`/`user.email` in `~/.gitconfig` means one identity wins and the others
get wrong attribution. gitpp takes the opposite approach — it sets `git config --local`
on each repo based on the YAML file in that directory tree, so identity follows location,
not a global config file.

## Features

- **Parallel clone/pull/push** with configurable concurrency (`jobs`, default 20)
- **7 subcommands beyond clone/pull/push** — status, diff, fetch, branch, switch, stash list, gc
- **Full-screen TUI** (ratatui) with 7-state icons (Waiting/Running/Updated/Unchanged/Blocked/Failed/Untracked)
- **Readable pane layout** — the repository list and detail pane keep one cell of
  inner padding around their content; the header and footer retain their compact layout
- **Completion bloom** — finished repository names briefly fade to their status color;
  the animation is repeatable and handles Unicode names without breaking terminal alignment
- **Per-directory git config** — `user.name`, `pull.rebase`, and any other git config key,
  applied locally to every repo in the group
- **Push opt-in** — push is disabled unless `comments.default` is explicitly set; clone/pull
  work without it
- **Explicit blocked-pull recovery** — `--stash-local` safely stashes and restores local
  changes, while `--discard-local <repo...>` is limited to named repositories and requires
  an interactive confirmation. Use `group/repo` when a basename is ambiguous.
- **AI-friendly summary** — plain-text output after completion, paste directly to your AI
  assistant for diagnosis
- **Clean terminal teardown** — exits without enabling terminal mouse capture, avoiding stray mouse-report bytes in the shell prompt
- **Interactive REPL** mode with tab completion and history
- **Quiet mode** for scripts and CI (no TUI, summary to stdout)
- **Pre-commit hook auto-retry** — retries once on hook failure
- Single binary, zero runtime dependencies

## What it does

Put a `gitpp.yaml` in your repos directory, then:

```bash
gitpp clone        # Clone all repos in parallel
gitpp pull         # Pull all repos in parallel
gitpp pull --stash-local  # Stash local changes, fast-forward, then restore them
gitpp pull --discard-local repo-a repo-b  # Confirm, discard local changes only in these repos
gitpp push         # Add, commit, push all repos in parallel
gitpp status       # Show uncommitted changes across all repos
gitpp diff         # Show staged+unstaged diff stats
gitpp fetch        # Fetch from remotes
gitpp branch       # Show current branch (highlights non-default)
gitpp switch       # Switch to default branch (Git 2.23+)
gitpp stash list   # Detect forgotten stashes
gitpp gc           # Garbage collection (-j recommended)
```

A full-screen TUI shows real-time progress for every repository:

**List mode (default):**

```
┌──────────────────────────────────────────────────────────────┐
│ gitpp  j/k:move  Enter:detail  h/l:scroll  n/N:issue  q:quit │
│        g/G:top/bottom  y:copy  Esc:close pane                │
└──────────────────────────────────────────────────────────────┘
┌─ Repositories [1-20/101] ────────────────────────────────────┐
│▸✓ freeza                           Done                     │
│  [████████████████████████████████████████] 100%             │
│ ▶ sss                              Pulling...               │
│  [████████████████████░░░░░░░░░░░░░░░░░░░░]  50%            │
│ ⏸ noun-gender                       Waiting...              │
│  [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]   0%           │
└──────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────┐
│ Total: 103 | Done: 52 (Updated: 48 / Unchanged: 0 / Blocked: 0 / Failed: 2 / Untracked: 2) │
└──────────────────────────────────────────────────────────────┘
```

Repositories that exist under `base_dir` but are not listed in `gitpp.yaml` appear as
**Untracked** (`?` icon, magenta). This helps you notice manually cloned repos or repos
you forgot to add to the config.

The detail pane is shown by default. Press Enter to toggle it off/on:

**Detail mode (default):**

```
┌──────────────────────────────────────────────────────────────┐
│ gitpp  j/k:move  Enter:detail  h/l:scroll  n/N:issue  q:quit │
│        g/G:top/bottom  y:copy  Esc:close pane                │
└──────────────────────────────────────────────────────────────┘
┌─ Repositories [1-20/101] ──────┬─ sss ───────────────────────┐
│   ✓ freeza         Done  100% │ remote: Enumerating objects:  │
│▸▶ sss           Pull..   50% │   12, done.                  │
│   ⏸ noun-gender   Wait..   0% │ Receiving objects:  60%      │
│                                │   (7/12) 1.2 MiB            │
└────────────────────────────────┴──────────────────────────────┘
┌──────────────────────────────────────────────────────────────┐
│ Total: 103 | Done: 52 (Updated: 48 / Unchanged: 0 / Blocked: 0 / Failed: 2 / Untracked: 2) │
└──────────────────────────────────────────────────────────────┘
```

After all repos finish, a plain-text summary is printed to stdout — paste it directly to
your AI assistant for diagnosis:

```
gitpp pull: 98/101 succeeded, 3 failed

--- project-a (/Users/you/repos/private/project-a) ---
  error: Your local changes to the following files would be overwritten by merge:
    src/main.rs

--- sss (/Users/you/repos/2025/sss) ---
  fatal: refusing to merge unrelated histories
```

## Install

```bash
cargo install gitpp
```

Prebuilt binaries for tagged releases are available on the
[GitHub Releases page](https://github.com/kako-jun/gitpp/releases). Linux ARM64 users can
choose either `gitpp-linux-aarch64` (GNU libc) or `gitpp-linux-aarch64-musl` (static musl).
The other release assets are available for x86_64 Linux (GNU libc and musl), x86_64 and
ARM64 macOS, and x86_64 Windows.

Or build from source:

```bash
git clone https://github.com/kako-jun/gitpp.git
cd gitpp
cargo install --path .
```

## Configuration

Create `gitpp.yaml` in the root of your repos directory:

```yaml
config:
  user.name: your-name
  user.email: your-email@example.com
  pull.rebase: "true"
comments:
  default: sync.
jobs: 20
repos:
  - enabled: true
    remote: git@github.com:user/repo-a.git
    branch: main
    group: "projects"
  - enabled: true
    remote: git@github.com:user/repo-b.git
    branch: main
    group: "projects"
  - enabled: false           # skip this repo
    remote: git@github.com:user/archived.git
    branch: main
    group: "archive"
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `config` | map | no | `git config --local` key-value pairs applied to every repo before and after each operation. Supports any valid git config key (`user.name`, `pull.rebase`, `core.autocrlf`, …). Removing a key from the YAML does **not** unset it from existing repos' `.git/config` — it only overwrites. |
| `comments.default` | string | no* | Commit message used by `push`. **Push is disabled unless this is set to a non-empty string.** Omit the `comments` section entirely if you only use clone/pull. |
| `jobs` | number | no | Max concurrent operations. Default: 20. Overridable with `-j N` on the CLI. |
| `repos[].enabled` | bool | yes | Set `false` to skip a repo without removing it from the file. |
| `repos[].remote` | string | yes | SSH or HTTPS remote URL. Repository name is extracted from the URL automatically (`.git` suffix stripped). |
| `repos[].branch` | string | yes | Branch passed to `git clone -b`. |
| `repos[].group` | string | yes | Subdirectory under the repo root where this repo is cloned (e.g., `group: "2025"` → `./2025/repo-name`). |

### Multiple identities on one machine

Create separate YAML files in separate directories, each with its own `config:` block:

```
~/repos/
  personal/
    gitpp.yaml   # user.email: me@personal.dev
  work/
    gitpp.yaml   # user.email: me@company.com
  hobby/
    gitpp.yaml   # user.email: me@hobbyaccount.io
```

No global `~/.gitconfig` user needed — missing global config is a feature, not a bug.
A repo without local config will refuse to commit, which is the correct fail-safe.

## Usage

```bash
# One-shot mode
gitpp pull              # Pull all enabled repos
gitpp pull --stash-local  # Stash local changes, fast-forward, then restore them
gitpp pull --discard-local repo-a repo-b  # Confirm, discard local changes only in these repos
gitpp push -j 10        # Push with max 10 parallel jobs
gitpp clone             # Clone (skips already-cloned repos)

# Inspection subcommands (short aliases available)
gitpp status            # or: gitpp st
gitpp diff              # or: gitpp di
gitpp fetch             # or: gitpp fe
gitpp branch            # or: gitpp br
gitpp switch            # or: gitpp sw  (Git 2.23+ required)
gitpp stash list        # or: gitpp sl
gitpp gc -j 4           # I/O heavy — limit parallelism

# Use a config file from another location
gitpp pull --config ~/shared/gitpp.yaml

# Specify both config and repo root
gitpp clone -c /mnt/ssd/gitpp.yaml -r /mnt/ssd/repos

# Quiet mode (no TUI — summary to stdout, progress to stderr)
gitpp pull -q

# Help / Version
gitpp --help            # or: gitpp -h
gitpp --version         # or: gitpp -V

# Interactive mode with tab completion
gitpp
gitpp> pull
gitpp> exit
```

### Recovering blocked pulls

Plain `gitpp pull` is always safe: a diverged branch or dirty working tree is reported as
`Blocked`, and no local work is changed. Recovery is opt-in:

- `gitpp pull --stash-local` includes untracked files in a temporary stash, retries the
  fast-forward, and pops the stash afterward. If the pop conflicts, gitpp reports `Failed`,
  keeps the stash, and tells you to resolve the conflict before retrying. If Git cannot create a
  stash (for example, a dirty submodule), existing stash entries and local changes are left alone.
- `gitpp pull --discard-local <repo...>` requires one or more enabled repository names. A
  basename must be unique; if multiple groups contain the same basename, use the unambiguous
  `group/repo` identifier. It asks you to type `discard`, then runs `git reset --hard HEAD` and
  `git clean -fd` only for those named repositories before retrying the fast-forward. Other
  repositories use the normal safe pull path. Local commits are never discarded by this option.

The discard confirmation is required in quiet mode too; pipe the exact word `discard` from a
trusted interactive workflow if automation is intentional.

### TUI Controls

| Key | Action |
|-----|--------|
| `j` / `k` / `↑` / `↓` | Navigate repos |
| `g` / `G` | Jump to top / bottom |
| `n` / `N` | Jump to next / previous problem repo (Failed or Blocked) |
| `Enter` | Toggle detail pane (shown by default) |
| `h` / `l` / `←` / `→` | Scroll detail pane (3 lines at a time) |
| `y` | Copy selected repo's output to clipboard |
| `Esc` | Close detail pane first; press again to exit |
| `q` | Quit immediately |

When all repos finish, gitpp waits 3 seconds (footer shows a hint). Press any key to
enter browse mode and inspect results; or do nothing and it exits automatically.

### Clone duplicate detection

If the target directory already contains a `.git`:

| Situation | Result |
|-----------|--------|
| No `.git` | Clone normally |
| `.git` present, remote matches | "Already cloned" (Success) — config still applied |
| `.git` present, remote mismatch | "Remote mismatch" (Failed) — shows expected vs actual URL |

## Documentation

- [Overview](docs/overview.md)
- [Specification](docs/spec.md)
- [Roadmap](docs/roadmap.md)

## Contributing

Issues and pull requests are welcome. Contributions are under the MIT License.

## Author

kako-jun

- <https://llll-ll.com>
- <https://github.com/kako-jun>

## License

MIT License. See [LICENSE](LICENSE).

Third-party materials (code, fonts, images, data) remain under their own licenses.
