# Lab - Introduction to Git & GitHub Collaboration

## Objective

By the end of this lab students will be able to:

* Initialize a Git repository
* Track changes
* Commit updates
* Push code to GitHub
* Collaborate with another student using GitHub

Students will also experience a **real collaborative workflow**.

---

## Part 1 — Setup

Install:

* **Git**
* Create an account on **GitHub**

Verify installation:

```bash
git --version
```

Configure identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## Part 2 — Create a Local Repository

Create a project folder:

```bash
mkdir git-lab
cd git-lab
```

Initialize repository:

```bash
git init
```

Create a file:

```bash
index.html
```

Example content:

```html
<h1>Hello Web Development</h1>
```

Check repository status:

```bash
git status
```

---

## Part 3 — First Commit

Add file to staging area:

```bash
git add index.html
```

Commit changes:

```bash
git commit -m "Initial commit"
```

Check history:

```bash
git log
```

---

## Part 4 — Push to GitHub

1. Go to **GitHub**
2. Create a repository named:

```bash
git-lab
```

Connect local repo to remote:

```bash
git remote add origin https://github.com/username/git-lab.git
```

Push code:

```bash
git push -u origin main
```

---

## Part 5 — Make Another Change

Edit `index.html`.

Add:

```html
<p>This page is managed using Git.</p>
```

Commit and push:

```bash
git add .
git commit -m "Added paragraph"
git push
```

---

## Part 6 — Collaboration Exercise (Interactive)

### Step 1 — Pair Students

Students form groups of **2**.

Student A creates a repository.

Student B will collaborate.

---

### Step 2 — Add Collaborator

Student A:

1. Open repository settings
2. Add Student B as collaborator.

---

### Step 3 — Clone Repository

Student B runs:

```bash
git clone https://github.com/username/git-lab.git
```

---

### Step 4 — Student B Contribution

Student B adds a new section:

```html
<h2>Contributors</h2>
<p>Student B added this section.</p>
```

Commit and push.

---

### Step 5 — Student A Pull Changes

Student A runs:

```bash
git pull
```

You should now see Student B's changes.

---

## Interactive Classroom Activity

Rules:

1. Each team creates a **class website**.
2. Each member must contribute **at least one section**.

Examples:

* About section
* Favorite programming language
* Hobbies
* Course expectations

Students push their changes.

---

## Mini-Challenge (10 minutes)

Cause a **merge conflict intentionally**.

Steps:

Both students edit the **same line**.

Both push.

Git will produce a **merge conflict**.

Students must resolve it.

This is one of the **most valuable Git experiences** you can get.

---

## Deliverables

Students must submit:

1. GitHub repository link
2. Screenshot of commit history
3. Names of collaborators

---

## Learning Outcome

Students will understand:

* version control workflow
* pushing code
* pulling updates
* basic collaboration
