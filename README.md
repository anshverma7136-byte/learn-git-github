# 🚀 Learn Git & GitHub

> Learning Git and GitHub from scratch with **Harry (CodeWithHarry)**.  
> This repository contains my notes, commands, practical examples, and daily learning progress.

---

## 📌 About This Repository

Welcome to my **Learn Git & GitHub** repository!

I created this repository to document my journey of learning Git and GitHub. I am following Harry's tutorials to understand version control, Git commands, GitHub repositories, branching, merging, and collaboration.

My goal is to build a strong foundation in version control and learn how developers manage their projects professionally.

---

## 🎯 Learning Objectives

- Understand the fundamentals of Git.
- Learn how Git works internally.
- Understand the difference between Git and GitHub.
- Learn basic and advanced Git commands.
- Create and manage GitHub repositories.
- Push local projects to GitHub.
- Understand branches and merging.
- Learn how to resolve merge conflicts.
- Collaborate with other developers.
- Maintain projects using version control.

---

## 📚 Topics I Am Learning

### 1. Introduction to Git & GitHub

- What is Git?
- What is GitHub?
- Why do developers use Git?
- Difference between Git and GitHub.
- What is Version Control System (VCS)?
- Centralized vs Distributed Version Control.

### 2. Git Installation & Setup

- Installing Git on macOS.
- Checking Git version.
- Configuring Git username.
- Configuring Git email.
- Understanding Git Bash and Terminal.

**Commands:**

```bash
git --version

git config --global user.name "Your Name"

git config --global user.email "your@email.com"

git config --list
```

### 3. Git Repository

- What is a repository?
- Creating a local repository.
- Initializing Git.
- Understanding the `.git` folder.

```bash
git init

git status

git log
```

### 4. Git Workflow

Understanding the three important areas of Git:

1. Working Directory
2. Staging Area
3. Repository

**Basic workflow:**

```bash
git status

git add .

git commit -m "Initial commit"

git log
```

### 5. GitHub Repository

- Creating a GitHub account.
- Creating a new repository.
- Connecting local and remote repositories.
- Pushing code to GitHub.
- Cloning repositories.

```bash
git remote add origin <repository-url>

git remote -v

git branch -M main

git push -u origin main

git clone <repository-url>
```

### 6. Git Branching

- What is a branch?
- Creating branches.
- Switching branches.
- Renaming branches.
- Deleting branches.

```bash
git branch

git branch feature

git checkout feature

git switch main

git branch -d feature
```

### 7. Git Merging

- What is merging?
- Merging one branch into another.
- Understanding fast-forward merge.
- Understanding three-way merge.
- Resolving merge conflicts.

```bash
git switch main

git merge feature
```

### 8. Important Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a repository |
| `git status` | Check repository status |
| `git add .` | Stage all changes |
| `git commit -m` | Save changes |
| `git log` | View commit history |
| `git push` | Upload commits |
| `git pull` | Fetch and integrate changes |
| `git clone` | Clone a repository |
| `git fetch` | Download remote updates |
| `git diff` | Compare changes |
| `git reset` | Move HEAD or unstage changes |
| `git stash` | Temporarily save changes |
| `git branch` | Manage branches |
| `git merge` | Merge branches |

---

## 🔄 My Git Learning Workflow

```text
Write Code
    |
    v
git status
    |
    v
git add .
    |
    v
git commit -m "message"
    |
    v
git push
    |
    v
Changes Uploaded to GitHub
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Git | Version Control |
| GitHub | Cloud Repository Hosting |
| VS Code | Code Editor |
| Terminal | Running Git Commands |
| macOS | Development Environment |

---

## 📖 Learning Resource

**Instructor:** Harry (CodeWithHarry)

**Platform:** YouTube

- [CodeWithHarry YouTube Channel](https://www.youtube.com/@CodeWithHarry)
- [Official Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)

---

## 📈 My Learning Progress

- [x] Git introduction
- [x] Git installation
- [x] Git configuration
- [x] Creating repositories
- [x] Basic Git commands
- [ ] Git staging and commits
- [ ] Connecting Git with GitHub
- [ ] Push and Pull
- [ ] Branching
- [ ] Merging
- [ ] Merge Conflict Resolution
- [ ] GitHub Collaboration
- [ ] Advanced Git Commands

---

## 💡 Why Am I Learning Git & GitHub?

As a computer science student and aspiring developer, I believe Git and GitHub are essential skills for software development.

Learning these tools will help me:

- Track changes in my code.
- Maintain project history.
- Work on multiple features using branches.
- Collaborate with other developers.
- Showcase my projects to the world.
- Build a professional developer portfolio.

---

## 🌱 My Learning Philosophy

> "Consistency is the key to learning. Every command, every mistake, and every project is a step towards becoming a better developer."

This repository represents my learning journey. I will keep updating it as I explore more Git and GitHub concepts.

---

## ⭐ Support

If you find this repository useful, feel free to explore it and learn along with me.

**Keep Learning. Keep Building. Keep Growing!** 🚀

---

**Made with ❤️ while learning Git & GitHub.**
