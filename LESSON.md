# Lesson 2 — contribute by pull request

Same work as lesson 1, but you do not merge it yourself. You push the branch
and *ask*: a pull request is a request that somebody merge your branch for you,
with a place to discuss it first.

This is the flow for anything where a second pair of eyes matters — which is
most things, once more than one person is involved.

## Before your first commit anywhere

Git will not guess who you are, and if it does guess it guesses from the
machine — which is how commits end up authored by `ec2-user@ip-10-0-1-106`.
Once per machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use the address on your GitHub account, or the `@users.noreply.github.com` one
GitHub gives you, otherwise your commits will not be linked to your profile.

## Route A — you have push access

```bash
git clone https://github.com/gopanair/git-lesson-pull-request.git
cd git-lesson-pull-request

git switch main
git pull
git switch -c add-portuguese

# do the work: greetings.json + CONTRIBUTORS.md
python3 test_greet.py

git add greetings.json CONTRIBUTORS.md
git commit -m "Add Portuguese greeting"

# push the BRANCH, not main. -u remembers where it goes.
git push -u origin add-portuguese
```

Then open the pull request. From the terminal:

```bash
gh pr create --base main --head add-portuguese \
  --title "Add Portuguese greeting" \
  --body "Adds pt to greetings.json. Tests pass."
```

Or from the browser: GitHub shows a "Compare & pull request" button on the
repository page for a minute or so after you push a branch.

## Route B — you do not have push access (fork first)

You cannot push a branch to a repository you do not have rights to, so you
take your own copy of the whole repository on GitHub — a **fork** — and open
the pull request from there.

```bash
gh repo fork gopanair/git-lesson-pull-request --clone
cd git-lesson-pull-request
```

That leaves you with two remotes: `origin` is your fork, `upstream` is the
original. Check with `git remote -v`.

```bash
git switch -c add-portuguese
# do the work, test it
git commit -am "Add Portuguese greeting"
git push -u origin add-portuguese

gh pr create --repo gopanair/git-lesson-pull-request \
  --title "Add Portuguese greeting" --body "Tests pass."
```

Everything after the fork is identical. The only difference is that your branch
lives in your copy and the pull request points across.

## What happens next

```bash
gh pr view --web       # see it
gh pr checks           # did CI pass
gh pr diff             # exactly what you are asking for
```

A reviewer comments. You do **not** open a new pull request to answer them —
you commit to the same branch and push again, and the pull request updates
itself:

```bash
# fix what they asked about
git commit -am "Use the accented form"
git push
```

When it is approved, someone merges it:

```bash
gh pr merge --squash --delete-branch
```

Then, back on your machine:

```bash
git switch main
git pull                       # main now contains your work
git branch -d add-portuguese   # the branch has done its job
```

## Squash, merge, rebase — the choice on the merge button

- **Squash** — your branch's commits become one commit on `main`. Good default:
  `main` reads as one line per change.
- **Merge commit** — keeps every commit plus a commit recording the merge.
- **Rebase** — replays your commits onto `main` with no merge commit.

Pick one per repository and stick to it. This one uses squash.

## The exercise

Land a language by pull request. Then try it once *badly*: push a branch with a
broken `greetings.json`, watch the test fail, and fix it with a second commit on
the same branch. Notice that the pull request updated rather than needing to be
reopened.
