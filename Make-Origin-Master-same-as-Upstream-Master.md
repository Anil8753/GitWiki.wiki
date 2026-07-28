<img width="1794" height="440" alt="image" src="https://github.com/user-attachments/assets/06799421-544e-4ff1-9280-59a088046b1f" />

From your screenshot:

Your fork (origin/master) is 5 commits ahead of upstream/master.
It is also 1 commit behind upstream/master.

If you want your origin/master to become exactly the same as upstream/master, discarding your 5 extra commits, do this:

```
# Fetch the latest changes from upstream
git fetch upstream

# Switch to master
git checkout master

# Make your local master exactly match upstream/master
git reset --hard upstream/master

# Force-push it to your fork (origin)
git push --force origin master
```

After this:
* master locally == upstream/master
* origin/master == upstream/master
* The "5 commits ahead / 1 commit behind" message will disappear.
If you want to keep the 5 commits

If those 5 commits are important, don't reset. Instead create a backup branch first:
```
git checkout master
git branch backup-master
git fetch upstream
git reset --hard upstream/master
git push --force origin master
```



