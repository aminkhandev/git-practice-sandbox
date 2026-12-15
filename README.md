<div align="center">

# 🚀 Git Practice Sandbox

### Learn Git and GitHub by practising in a shared, beginner-friendly repository.

[![Git](https://img.shields.io/badge/Git-Practice-F05032?logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-Collaboration-181717?logo=github&logoColor=white)](https://github.com/)
[![Beginner Friendly](https://img.shields.io/badge/Level-Beginner%20Friendly-2ea44f)](#-who-is-this-for)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-2ea44f)](#-how-to-contribute)

**A safe practice space for learning Git commands, branches, commits, pull requests, merge conflicts, and real-world collaboration.**

[Get Started](#-getting-started) · [Practice Challenges](#-practice-challenges) · [Contribute](#-how-to-contribute) · [Reset Policy](#-important-periodic-reset-policy)

</div>

---

## 🌱 Welcome!

Welcome to **Git Practice Sandbox**! This is an open practice repository for anyone who wants to learn Git and GitHub through hands-on experience.

You do not need to be an expert. Whether you are making your first commit or practising advanced branching workflows, you are welcome here.

Use this repository to practise things such as:

- Creating, switching, renaming, and deleting branches.
- Making commits and writing meaningful commit messages.
- Pushing and pulling changes.
- Forking repositories and working with remotes.
- Opening, reviewing, updating, and merging pull requests.
- Creating and resolving merge conflicts.
- Using `.gitignore`, `git log`, `git diff`, `git stash`, `git reset`, and more.
- Collaborating with other learners in a shared project.

> [!TIP]
> **The best way to learn Git is to use it.**
> Try commands, inspect what happened, make mistakes,
> and learn how to recover. This repository is intended for practice.

## 🎯 Who Is This For?

- Complete beginners learning Git for the first time.
- Students practising GitHub collaboration.
- Developers who want to refresh their Git knowledge.
- Anyone who wants a place to practise pull requests and merge conflicts.

## 🧰 What Can You Practice?

| Topic               | Practice ideas                                  |
| ------------------- | ----------------------------------------------- |
| Repository basics   | `init`, `clone`, `status`, `remote`             |
| Staging and commits | `add`, `commit`, `diff`, `log`                  |
| Branching           | `branch`, `switch`, `checkout`, `merge`         |
| Remote workflow     | `fetch`, `pull`, `push`                         |
| Collaboration       | Forks, remotes, pull requests, reviews          |
| Conflict resolution | Create, inspect, resolve, and commit a conflict |
| Undo and recovery   | `restore`, `revert`, `reset`, `stash`           |
| Project hygiene     | `.gitignore`, README updates, clean commits     |

You can practise with the existing files and folders in the repository, or add your own clearly named practice files on a separate branch.

---

## 🚀 Getting Started

### 1. Create your fork

1. Open the [Git Practice Sandbox repository](https://github.com/aminkhandev/git-practice-sandbox).
2. Click **Fork** near the top-right of the repository page.
3. Select your GitHub account as the owner.
4. Create the fork.

A fork is your own copy of this repository on GitHub. You can experiment in your fork without directly changing the original repository.

### 2. Clone your fork

Open a terminal and run the following commands. Replace `YOUR-USERNAME` with your GitHub username:

```bash
git clone https://github.com/YOUR-USERNAME/git-practice-sandbox.git
cd git-practice-sandbox
```

### 3. Connect the original repository as `upstream`

This makes it possible to fetch updates from the original sandbox:

```bash
git remote add upstream https://github.com/aminkhandev/git-practice-sandbox.git
git remote -v
```

You should see your fork as `origin` and the original repository as `upstream`.

### 4. Create a practice branch

Do not do your practice work directly on `main`. Create a separate branch:

```bash
git switch -c practice/your-topic
```

For example:

```bash
git switch -c practice/first-commit
```

### 5. Make a change and commit it

Create or edit a practice file, then run:

```bash
git status
git add .
git commit -m "Add my first Git practice"
```

### 6. Push your branch to your fork

```bash
git push -u origin practice/your-topic
```

Use the actual branch name you created.

### 7. Open a Pull Request

1. Open your fork on GitHub.
2. Select your recently pushed branch. GitHub may show a **Compare & pull request** button.
3. Click it.
4. Check the base repository is `aminkhandev/git-practice-sandbox` and the base branch is `main`.
5. Check that your head repository is your fork and your practice branch is selected.
6. Add a clear title and explain what you practised.
7. Click **Create pull request**.

> [!IMPORTANT]
> Before submitting, double-check the PR destination. Your pull request should target the original repository's `main` branch only when you intentionally want to contribute something useful to the shared sandbox. For private experiments, keep the work in your own fork.

---

## 🤝 How to Contribute

Contributions are welcome! You can help make this a more useful learning space by adding beginner-friendly practice examples, improving instructions, fixing typos, or suggesting new Git challenges.

### Contribution workflow

```bash
# 1. Clone your fork (skip if you already cloned it)
git clone https://github.com/YOUR-USERNAME/git-practice-sandbox.git
cd git-practice-sandbox

# 2. Add the original repository as upstream (skip if already added)
git remote add upstream https://github.com/aminkhandev/git-practice-sandbox.git

# 3. Get the latest changes from the original repository
git fetch upstream
git switch main
git merge upstream/main

# 4. Create a new branch for your contribution
git switch -c docs/add-git-challenge

# 5. Make your changes, then stage and commit them
git add .
git commit -m "Add a new Git practice challenge"

# 6. Push your branch to your fork
git push -u origin docs/add-git-challenge
```

Then open a pull request from your fork's branch into `aminkhandev/git-practice-sandbox:main`.

### What makes a good contribution?

- Keep examples simple, clear, and useful to learners.
- Use descriptive file names.
- Explain what a practice task teaches.
- Keep unrelated changes in separate commits or pull requests.
- Do not include passwords, API keys, access tokens, private information, or other secrets.
- Do not delete or overwrite another learner's work intentionally.
- Be respectful when reviewing or discussing someone else's contribution.

### Suggested contribution ideas

- Add a new file explaining a useful Git command.
- Add a small branching or merging exercise.
- Add a pull-request checklist.
- Improve this README.
- Add a clearly labelled merge-conflict practice exercise.
- Share a common Git mistake and explain how to understand it.

> [!TIP]
> If your contribution is only an experiment, you can keep it in your fork. You do not need to open a pull request for every practice session.

---

## 🧪 Practice Challenges

Try these in your own fork or on a separate branch. They are suggestions—you can practise in any order.

### 🟢 Beginner

- [ ] Clone the repository.
- [ ] Run `git status` and understand its output.
- [ ] Create a new file.
- [ ] Stage it with `git add`.
- [ ] Make your first commit.
- [ ] View your commits with `git log --oneline`.
- [ ] Create and switch to a new branch.
- [ ] Push your branch to your fork.

### 🟡 Intermediate

- [ ] Make two or more commits on one branch.
- [ ] Create a second branch and make a different change.
- [ ] Merge one branch into another.
- [ ] Open a pull request from your fork.
- [ ] Update a pull request after receiving feedback.
- [ ] Use `git fetch` and compare remote changes.
- [ ] Practise `git stash` and restore your saved work.
- [ ] Add a `.gitignore` file and test it.

### 🔴 Advanced

- [ ] Create a merge conflict in your own fork using two branches.
- [ ] Inspect the conflict markers and resolve the conflict.
- [ ] Complete the merge and verify the final file.
- [ ] Practise `git revert` and understand how it differs from `git reset`.
- [ ] Practise an interactive rebase in a disposable practice branch.
- [ ] Compare merge and rebase workflows.
- [ ] Review another learner's pull request politely and constructively.

> [!WARNING]
> Keep potentially destructive experiments—especially history rewriting commands such as `reset` and `rebase`—inside your own fork or a disposable practice branch. Never experiment with them on a shared branch.

---

## ⚔️ Merge Conflict Practice

A merge conflict happens when Git cannot automatically combine changes—for example, when two branches change the same part of a file.

You can learn to resolve one safely:

1. Create a practice branch in your fork.
2. Make a change to a line in a practice file and commit it.
3. Create another branch from the earlier starting point.
4. Change that same line differently and commit it.
5. Merge the branches in your fork.
6. When Git reports a conflict, open the affected file and inspect the conflict markers.
7. Choose the correct final content and remove the conflict markers.
8. Stage the resolved file and complete the merge commit.
9. Run `git status` and inspect the final file.

**Important:** Do this in your own fork or a disposable branch—not directly on the shared `main` branch.

---

## 🔄 Keeping Your Fork Updated

The original repository may change over time. To bring those changes into your local `main` branch:

```bash
git fetch upstream
git switch main
git merge upstream/main
```

If you also want to update your fork on GitHub:

```bash
git push origin main
```

Only run the final command if your local `main` contains the updates you intend to publish to your fork.

---

## 📅 Important: Periodic Reset Policy

> [!IMPORTANT]
> **This is a temporary practice sandbox, not a permanent archive of learner submissions.**

To keep the repository clean, organised, and ready for new learners, the maintainer intends to refresh/reset the sandbox periodically—approximately **weekly or monthly**.

A reset may include:

- Clearing old practice files and folders.
- Returning the repository content to a fresh starting state.
- Replacing the repository's remote commit history with a fresh history.
- Using a **force push** to update the remote branch when a history reset is required.

### What does this mean for you?

- **Do not treat this repository as permanent storage.** Keep your own copy of anything you want to save.
- Your fork is separate, but it will not automatically receive every change or reset from the original repository.
- Open pull requests and branches based on an older history may need to be recreated or updated after a reset.
- A force push can rewrite the original repository's branch history. Old commits may no longer appear in the branch's current history.
- The exact reset date and frequency may vary. Check the repository before starting a long practice session.

> [!CAUTION]
> **Never rely on this sandbox as the only copy of your work.** Save important exercises in your own repository or on your computer. The maintainer may reset the shared repository without preserving every practice contribution.

The purpose of this reset policy is to give new learners a clean place to practise—not to provide permanent hosting for projects.

---

## 💡 Useful Git Commands Cheat Sheet

| Command                   | What it does                                      |
| ------------------------- | ------------------------------------------------- |
| `git init`                | Initialises a local Git repository                |
| `git clone <url>`         | Copies a remote repository                        |
| `git status`              | Shows the current working-tree state              |
| `git add <file>`          | Stages a file                                     |
| `git add .`               | Stages changes in the current directory           |
| `git commit -m "message"` | Creates a commit                                  |
| `git log --oneline`       | Shows a compact commit history                    |
| `git diff`                | Shows unstaged changes                            |
| `git branch`              | Lists local branches                              |
| `git switch <branch>`     | Switches branches                                 |
| `git switch -c <branch>`  | Creates and switches to a branch                  |
| `git merge <branch>`      | Merges a branch into the current branch           |
| `git remote -v`           | Lists remote repositories                         |
| `git fetch`               | Downloads remote updates without merging          |
| `git pull`                | Fetches and integrates remote changes             |
| `git push`                | Uploads local commits to a remote                 |
| `git stash`               | Temporarily shelves working changes               |
| `git revert <commit>`     | Creates a new commit that reverses another commit |
| `git restore <file>`      | Restores a file in the working tree               |

---

## 📚 Helpful Learning Resources

- [Official Git website](https://git-scm.com/)
- [Pro Git book — free online book](https://git-scm.com/book/en/v2)
- [GitHub Skills](https://skills.github.com/)
- [GitHub Docs: About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs: Fork a repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)

---

## 🙌 Community Guidelines

1. Be kind, patient, and respectful.
2. Everyone is learning—beginner questions are welcome.
3. Give constructive feedback, not discouraging comments.
4. Do not upload sensitive information, credentials, or private data.
5. Do not intentionally overwrite another learner's work.
6. Keep shared contributions relevant to Git/GitHub learning.
7. Remember the periodic reset policy and keep your own backups.

## ⭐ Support the Project

If this sandbox helps you learn, consider giving the repository a **Star** on GitHub and sharing it with other people who are learning Git.

A star helps other learners discover the project.

---

<div align="center">

### Happy Practising! 💚

**Learn by doing. Make mistakes. Understand them. Improve.**

Made for the Git & GitHub learning community.

[⬆ Back to Top](#-git-practice-sandbox)

</div>
