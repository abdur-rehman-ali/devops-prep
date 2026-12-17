# Git fetch vs. git pull

## What is the difference between `git fetch` and `git pull`?

- **`git fetch`** downloads new commits and updates remote-tracking branches such as `origin/main`. Your current branch and working files stay unchanged.
- **`git pull`** fetches changes and then tries to integrate them into your current branch. Depending on the commit history and your settings, Git can fast-forward, merge, or rebase.

## Side-by-side comparison

| Feature | `git fetch` | `git pull` |
| --- | --- | --- |
| Downloads remote changes | Yes | Yes |
| Updates the current branch | No | Yes, if integration succeeds and there are new commits |
| Working directory | Stays unchanged | May change during integration |
| Merge conflicts | None during fetch | Possible during a merge or rebase |
| Best use | Review incoming changes first | Update your branch in one step |

## How they work in practice

Both examples assume you’re on the local `main` branch and it tracks `origin/main`.

### 1. Review changes with `git fetch`

Download the latest changes and inspect them before updating your branch.

```bash
git fetch origin
git log --oneline main..origin/main  # List commits missing from local main
git diff main origin/main           # Compare the two branch tips
```

When you’re ready, integrate the changes into local `main`.

```bash
git merge origin/main
```

### 2. Update your branch with `git pull`

Run `git pull` to fetch and integrate changes using your Git settings. To choose how Git handles diverging branches, use one of these options.

| Command | Behavior |
| --- | --- |
| `git pull --ff-only` | Stops if the branches have diverged. |
| `git pull --no-rebase` | Merges the histories, creating a merge commit if the branches have diverged. |
| `git pull --rebase` | Replays your local commits on top of the incoming commits. |

If you have uncommitted edits, Git may stop the pull to avoid overwriting them.
