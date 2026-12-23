# Git Squash

> [!NOTE]
> **Retired. Git already does this.**
>
> - Mark a small fix for the commit it belongs to, then fold it in: `git commit --fixup <commit>`, then `git rebase -i --autosquash <commit>^`.
> - Let a tool find the right commit for your staged changes: [git-absorb](https://github.com/tummychow/git-absorb). Install with `brew install git-absorb`, then `git absorb --and-rebase`.
>
> Known faults in the optional after-commit hook, not fixed: it stays silent for chained commands such as `git add f && git commit`, and it prints invalid JSON when the commit message contains double quotes.

[![GitHub release](https://img.shields.io/github/v/release/wan-huiyan/git-squash)](https://github.com/wan-huiyan/git-squash/releases) [![Claude Code](https://img.shields.io/badge/Claude_Code-skill-orange)](https://claude.com/claude-code) [![license](https://img.shields.io/github/license/wan-huiyan/git-squash)](LICENSE) [![last commit](https://img.shields.io/github/last-commit/wan-huiyan/git-squash)](https://github.com/wan-huiyan/git-squash/commits)

Noisy commit history buries meaningful changes and makes PRs hard to review. This skill auto-detects trivial commits — using message patterns, diff size, and timing heuristics — and squashes them with a single command.

## Quick Start

```
You: /squash
Claude: Recent commits:
        a1b2c3d Fix review panel findings
        e4f5g6h fix typo in README        ← score 75 (message: +60, diff: +15)
        i7j8k9l Rename file               ← score 65 (rename-only: +60, 1 file: +15)
        m0n1o2p Initial commit

        Commits e4f5g6h and i7j8k9l look squashable (scores 75 and 65).
        Squash both into a1b2c3d?

You: yes
Claude: ✓ Squashed 3 commits into 1. New history:
        x9y8z7w Fix review panel findings (includes rename + typo fix)
        m0n1o2p Initial commit
```

## Installation

**Claude Code (plugin install — recommended):**
```bash
# Add the marketplace, then install the plugin
claude plugin marketplace add wan-huiyan/git-squash
claude plugin install git-squash@wan-huiyan-git-squash
```

**Claude Code (copy install):**
```bash
git clone --depth 1 https://github.com/wan-huiyan/git-squash.git /tmp/git-squash
mkdir -p ~/.claude/skills && cp -R /tmp/git-squash/plugins/git-squash ~/.claude/skills/git-squash
```

**Cursor** (2.4+):
```bash
# Per-project rule (most reliable)
mkdir -p .cursor/rules
# Copy plugins/git-squash/SKILL.md content into .cursor/rules/git-squash.mdc with alwaysApply: true

# Or via npx skills CLI
npx skills add wan-huiyan/git-squash --global
```

## Optional: Auto-hint after every commit

Add a Claude Code hook so you get automatic squash suggestions after every `git commit`. See [the hook setup](plugins/git-squash/references/squash-hint-hook.md) for the config and the script, and read the faults listed at the top first.

**What it looks like:**
```
Claude: ✓ Committed "fix typo in README"
        Squash hint: commit 'fix typo in README' scores 85/100
        (trivial fix, tiny diff, 1 file). Consider /squash.
```

## Three Modes

| Mode | Trigger | What happens |
|------|---------|-------------|
| **Amend** | `/squash` with staged changes, or "fold into previous" | Amends the last commit with staged changes |
| **Squash N** | `/squash 3` | Combines last N commits into one with a merged message |
| **Auto-detect** | `/squash` with no staged changes | Scores recent commits, suggests squashable groups |

Additional trigger phrases: "condense my history", "flatten commits", "tidy up commits", "consolidate commits", "roll up commits", "compact the commit log".

## How Auto-Detection Works

Each commit is scored 0-100 across three signal categories. Commits scoring **60+** are flagged as squashable.

### Message signals (cheapest — checked first)

| Signal | Score | Example |
|--------|-------|---------|
| `fixup!` / `squash!` prefix | +90 | `fixup! Add auth middleware` |
| WIP / oops / forgot | +80 | `oops forgot the test file` |
| Typo / whitespace / lint | +60 | `fix typo in README` |
| Minor / cleanup / polish | +50 | `minor cleanup` |
| Single-word message | +40 | `formatting` |

### Diff signals (run `git show --stat`)

| Signal | Score | How detected |
|--------|-------|-------------|
| Whitespace-only changes | +90 | `git show --ignore-all-space` is empty |
| Rename-only | +60 | All changes are file renames |
| Comment/import-only | +50 | All changed lines are comments or imports |
| ≤3 lines changed | +40 | From `--stat` output |
| ≤10 lines changed | +20 | From `--stat` output |

### Contextual signals (compare with neighbors)

| Signal | Score | How detected |
|--------|-------|-------------|
| Same author + same files + <5 min | +60 | Author date + file set comparison |
| Same author, <15 sec apart | +70 | Almost certainly a fixup |
| Same file set as adjacent commit | +40 | `--name-only` overlap |

Scores are additive (capped at 100). A commit matching signals from 2+ categories is almost always squashable.

## Safety

- **Never amends pushed commits without asking.** If a commit is already on the remote, it warns about force push and asks for confirmation.
- **Uses `--force-with-lease`** (not `--force`) to avoid overwriting others' work.
- **Refuses force push to main/master** unless you explicitly say so.
- **Warns before squashing past merge commits.**
- **Preserves Co-Authored-By lines** from original commits.

## What This Catches

- **"Fix typo" → "fix another typo" → "one more typo"** chains — flags them and offers to squash
- **Rapid-fire commits** from the same author touching the same files — flags as likely fixups
- **Rename-then-fix** patterns — a rename followed by a reference update in the same files
- **Forgotten files** — "oops forgot to add X" commits that should have been in the previous
- **Review address commits** — "address code review" that belong with the original change

## Limitations

- **Cannot determine the "correct" ancestor commit** for a change. For that, use [git-absorb](https://github.com/tummychow/git-absorb) which tests patch commutativity.
- **Heuristics are not perfect.** A "minor" commit might actually be a meaningful small fix. Always confirm before squashing.
- **Does not handle interactive rebase.** For complex history rewriting (reordering, splitting), use `git rebase -i` directly.
- **Timing signals require local git history.** Shallow clones may not have accurate timestamps.

## Requirements

- Claude Code v1.0+
- git 2.x+

## Related Tools

| Tool | Approach | Best for |
|------|----------|---------|
| **This skill** | Message + diff + timing heuristics | Quick squash of obviously trivial commits |
| [git-absorb](https://github.com/tummychow/git-absorb) | Patch commutativity testing | Assigning staged hunks to the correct ancestor |
| [git-autosquash](https://andrewleech.github.io/git-autosquash/) | `git blame` frequency analysis | Confidence-scored assignment with green/yellow/red |
| `git commit --fixup` | Manual marking for `rebase --autosquash` | Pre-planned squash in branch workflows |

<details>
<summary>References</summary>

- [git-absorb — patch commutativity approach](https://github.com/tummychow/git-absorb)
- [Atomic Commits Guide — Aleksandr Hovhannisyan](https://www.aleksandrhovhannisyan.com/blog/atomic-git-commits/)
- [Commit Message Quality Checker — Faerber et al. COMPSAC 2023](https://faerber-lab.github.io/assets/pdf/publications/Commit-Message-Quality-Checker_COMPSAC2023.pdf)
- [Conventional Commits Spec](https://www.conventionalcommits.org/en/v1.0.0/)
- [commitlint](https://commitlint.js.org/) / [gitlint](https://github.com/jorisroovers/gitlint)
</details>

## Version History

| Version | Changes |
|---------|---------|
| 1.1.1 | Retired in favour of `git commit --fixup` and git-absorb. Fixed the install lines and the hook download address |
| 1.1.0 | Enrich trigger description, add eval suite, add composability metadata |
| 1.0.0 | Initial release: 3 modes (amend, squash N, auto-detect), 0-100 scoring with 3 signal categories, safety checks |

## Acknowledgements

Trigger accuracy and eval suite improved using [schliff](https://github.com/Zandereins/schliff) — an autonomous skill scoring and improvement framework.

## License

MIT
