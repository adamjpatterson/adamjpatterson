# Repository instructions

## Committing and pushing

This profile repository does not need to retain commit history. When asked to
commit and push, replace `main` with a single root commit using the workflow
below. The commit message is the current date. This intentionally rewrites remote
history and expires and prunes local history.

Run from the repository root after reviewing and verifying all changes. The
workflow stages all changes, so check that everything present belongs in the
commit. Confirm that the current branch is `main` and that no branch named `_`
exists before running it.

Before using this command, run `pwd`, `git rev-parse --show-toplevel`, and
`git remote get-url --push origin`. Verify that the working directory is this
profile repository's root and that the push remote identifies exactly
`adamjpatterson/adamjpatterson` on GitHub (allowing HTTPS, SSH, or the configured
`github.com_adamjpatterson` SSH alias). If either check fails or the repository
identity is uncertain, stop without running the command. Never infer the
repository identity from the current branch name alone.

```bash
git symbolic-ref HEAD refs/heads/_ && rm .git/index && git add . && git commit -m "$(date)" && git branch -D main && git branch -M _ main && git reflog expire --expire=now --all && git gc --prune=all --aggressive && git push --force --set-upstream origin main
```

Use this workflow for this repository instead of accumulating commits. Do not
apply it to other repositories.
