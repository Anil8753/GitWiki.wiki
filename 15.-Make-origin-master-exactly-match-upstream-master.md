1. Fetch latest from upstream
`git fetch upstream`

2. Checkout your local master branch
`git checkout master`

3. Reset local master to upstream/master
`git reset --hard upstream/master`

This makes your local master identical to upstream/master (no history preserved).

4. Force push to your origin
`git push origin master --force`

⚠️ Important notes
* This overwrites history on your fork (origin).
* Any commits that were only on your fork will be lost.
* If others use your fork, this can disrupt them.