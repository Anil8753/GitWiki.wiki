If you want to **update your `origin/my-FT-x64` branch with the latest changes from `upstream/FT-x64`**, use:

```bash
git fetch upstream
git checkout my-FT-x64
git merge upstream/FT-x64
git push origin my-FT-x64
```

### What each command does

* `git fetch upstream` → gets the latest `upstream/FT-x64`
* `git checkout my-FT-x64` → switches to your local branch
* `git merge upstream/FT-x64` → merges upstream changes into your branch
* `git push origin my-FT-x64` → updates your remote `origin/my-FT-x64`

### If you want a cleaner linear history

Instead of merge:

```bash
git fetch upstream
git checkout my-FT-x64
git rebase upstream/FT-x64
git push origin my-FT-x64
```

If your branch was already pushed and the rebase changes its history, you'll need:

```bash
git push --force-with-lease origin my-FT-x64
```

**I'd recommend `merge` if this is a shared branch.** Use `rebase` if `my-FT-x64` is your personal branch and you want a clean history.
