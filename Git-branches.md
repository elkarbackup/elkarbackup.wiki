We create a branch
```bash
$git checkout -b v1.1.0
```

What branches do we have?

```bash
$git branch
* master
  v1.1.0
```

But `master` branch goes ahead and we need to apply same patches in v1.1.0, what it's still not merged with master...

```
$git status
On branch v1.1.0
Your branch is ahead of 'origin/v1.1.0' by 2 commits.
  (use "git push" to publish your local commits)
```

No problem, if we rebase with the `master` branch again it will apply last commits:

```
$git rebase master
On branch v1.1.0
Your branch is ahead of 'origin/v1.1.0' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working directory clean

$git push
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:elkarbackup/elkarbackup.git
   bd36ff4..93bc81c  v1.1.0 -> v1.1.0
```