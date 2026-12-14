# Git cheat sheet for AI builders

Git is a save system. A **commit** is a save point. A **branch** is a side quest. **main** is your real save. A **pull request** asks to bring a side quest into main.

## Setup (once)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
gh auth login
```

## Start a project

```bash
git init
gh repo create my-project --private --source=. --push
```

Make a `.gitignore` with `.env`, keys and `node_modules/` **before** your first commit.

## Daily loop

```bash
git pull                     # get the latest
git status                   # what changed?
git add .                    # pick everything
git commit -m "What changed" # save point
git push                     # upload
```

## Branch and pull request

```bash
git switch -c fix-login        # new side quest
git push -u origin fix-login   # upload it
gh pr create --fill            # ask to merge
gh pr merge --merge --delete-branch
git switch main && git pull    # back to main, updated
```

## Undo

| Problem | Fix |
|---|---|
| Messed up a file, not saved | `git restore file` |
| Added a file by mistake | `git restore --staged file` |
| Last save was wrong, not pushed | `git reset --soft HEAD~1` |
| Pushed save broke things | `git revert abc1234` |
| Lost something | `git reflog` |

## Working with AI agents

1. **Commit before** the agent starts
2. **One branch** per agent job
3. **Agent opens the PR,** you read the diff
4. **You merge.** Never the agent
5. **Never commit secrets.** Leaked a key? Rotate it first

Paste into your `AGENTS.md` or `CLAUDE.md`:

```markdown
## Git rules
- Never work on main. New branch for every task.
- Commit before you start and after each working step.
- Never commit secrets. Keys live in .env.
- Push the branch and open a PR with a summary when done.
- Never merge your own PR. Never force push.
```

## Common errors

- **not a git repository:** wrong folder, `cd` into your project
- **rejected / fetch first:** `git pull`, then `git push`
- **merge conflict:** keep the right code, delete the `<<<` `===` `>>>` lines, `git add`, `git commit`
- **Authentication failed:** `gh auth login`

Want the full step by step course, the agent workflow and 7 helper prompts? Get **Git for AI Builders** from Muise.

Made by Muise.

---

**Want the whole thing?** [Git for AI Builders](https://whop.com/muise/git-for-ai-builders-never-let-ai-wreck-your-project-again) takes you from setup to undoing anything, with a rules block for AGENTS.md or CLAUDE.md and 7 helper prompts.

Made by [Muise](https://github.com/builtbymuise). Free to use and share. Printable PDF: [git-cheat-sheet-for-ai-builders.pdf](git-cheat-sheet-for-ai-builders.pdf)
