Two important concepts:
  - Changesets
  - Order of commits

1. Rebasing
  - `$: git pull --rebase [remote] [branch]`

2. Squashing
  - `$: git rebase -i HEAD~[number of commits to go back]`
  - Can't delete all lines (won't work)
  - `$: git commit --amend --no-edit`

3. Chaining branches