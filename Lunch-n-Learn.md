Two important concepts:
  - Changesets
  - Order of commits

Need to discuss staging vs committing?

Now: A word about rewriting history. (Spoiler: it's dangerous)
  - Maybe we can [prevent force-pushing](https://gist.github.com/pixelhandler/5718585) to origin/master?

1. Rebasing
  - From remote: `$: git pull --rebase [remote] [branch]`
  - From local:  `$: git rebase [branch]`
  - Fixing conflicts
  - git reset --hard

- Squashing
  - `$: git rebase -i HEAD~[number of commits to go back]`
  - Can't delete all lines (won't work)
  - `$: git commit --amend --no-edit`

- Chaining branches

- Long-running branches (e.g. ruby upgrade)
  - Keep an eye on everything merged into master.
  - Continually rebase.
  - Ensure everyone knows to review PRs with long-running branch in mind.