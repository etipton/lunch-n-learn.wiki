Two important concepts:
  - Changesets
  - Order of commits

Need to discuss staging vs committing?

Now: A word about rewriting history. (Spoiler: it's dangerous)
  - Maybe we can [prevent force-pushing](https://gist.github.com/pixelhandler/5718585) to origin/master?

1. Rebasing
  - `$: git pull --rebase [remote] [branch]`

2. Squashing
  - `$: git rebase -i HEAD~[number of commits to go back]`
  - Can't delete all lines (won't work)
  - `$: git commit --amend --no-edit`

3. Chaining branches