# git-homework-demo

Practice repository for the **Git homework (HW_L4_01), part 8**: connecting a local repository to
GitHub, cloning it, pulling a teammate's change and resolving a merge conflict.

The full homework (all 8 parts, explanations and command logs) is submitted separately; this
repository is the remote used in part 8.

## What is inside

| File | Purpose |
|------|---------|
| `README.md` | This file. Also the file where the merge conflict happened. |
| `app.js` | A one-line JavaScript program that prints `Hello`. |
| `local.txt` | A file committed from the second clone ("my" side). |

## Getting started

Requirements: Git 2.23+ and (optional) Node.js 18+.

```bash
git clone https://github.com/osint2030/git-homework-demo.git
cd git-homework-demo
node app.js        # prints: Hello
```

## The collaboration scenario

Two local copies of this repository played two developers:

1. **Teammate** pushed a description line to `README.md`.
2. **Me**, in my own clone, committed `local.txt` and a different line at the same place in
   `README.md`.
3. My `git pull origin main` stopped with *"Need to specify how to reconcile divergent branches"*.
   After `git config pull.rebase false` (merge) the pull ran and reported a conflict in `README.md`.
4. I kept both lines, removed the conflict markers, committed `Merge remote changes` and pushed.
5. The teammate pulled it as a fast-forward.

See it in the history:

```bash
git log --oneline --graph --all
```

```
*   1dc922b Merge remote changes
|\
| * 6d23a2e Describe the project in README      <- teammate
* | b82c1d3 Add local README description         <- me
* | 3ab94b4 Add local file                       <- me
|/
* 1a3b7a6 Initial commit
```

## Contributing

1. Create a branch: `git switch -c feature/my-change`
2. Make small, atomic commits with clear messages.
3. Get the latest `main` and resolve conflicts: `git pull origin main`
4. Push and open a pull request: `git push -u origin feature/my-change`

Do not force-push to `main`; undo pushed commits with `git revert`.

## Author

Alireza Asaadi — DevOps course homework.
