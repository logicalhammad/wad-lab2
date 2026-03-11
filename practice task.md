# Lab 2 Practice Task (Group Assignment, Marked)

Follow this link for a guide on how to use git and github as discussed in lab.

link: [https://github.com/logicalhammad/wad-lab2](https://github.com/logicalhammad/wad-lab2)

## GitHub Collaboration + CSS Practice

### Objective

This task will help you practice:

* Using **Git**
* Collaborating using **GitHub**
* Building layouts using **HTML and CSS**

You must complete this task in **groups of two students**.

---

## Part 1 - Repository Setup

### Student 1 (Repository Owner)

#### 1. Create a repository on **GitHub** named

```txt
chessboard
```

#### 2. Add **Student 2 as a collaborator**

#### 3. Create a project folder on your computer

```txt
chessboard
```

#### 4. Initialize Git inside the folder

```txt
git init
```

#### 5. Create the following files

```txt
index.html
style.css
README.md
```

#### 6. Add and commit the files

```bash
git add .
git commit -m "Initial project setup"
```

#### 7. Connect the local repository to GitHub and push the code

---

## Part 2 - Clone Repository

### Student 2

Accept the Collaboration Request by Student 1.

Clone the repository created by Student 1.

```bash
git clone <repository-url>
```

After cloning, both students should now have the project on their computers.

---

## Part 3 - Build the Chessboard Webpage

You must create a webpage that displays an **8 × 8 chessboard**.

Requirements:

* The chessboard must contain **64 squares**.
* Squares must alternate between **black and white** (or any other two colors of your choice).
* The chessboard must be **centered on the screen**.
* All squares must have **equal width and height**.

You may use **Flexbox or Grid** for layout.

---

## Part 4 - Responsibilities

To ensure collaboration, the work must be divided as follows.

---

### Student 1 Responsibilities

Student 1 must:

1. Create the **HTML structure** for the chessboard.
2. Add the **first four rows** of the chessboard (32 squares).
3. Implement the **basic page layout**:

   * Center the chessboard on the screen
   * Add a page title

Example responsibility:

```txt
Rows 1–4 of the chessboard
```

Student 1 must commit their work:

```bash
git add .
git commit -m "Added first half of chessboard"
git push
```

---

### Student 2 Responsibilities

Student 2 must:

#### 1. Pull the latest changes from the repository

```bash
git pull
```

#### 2. Add the **remaining four rows** of the chessboard

```txt
Rows 5–8 of the chessboard
```

#### 3. Implement the **CSS styling for the squares**

* black squares
* white squares
* square sizing

Student 2 must commit their work:

```bash
git add .
git commit -m "Added second half of chessboard and styling"
git push
```

---

## Part 5 - Final Improvements (Both Students)

Both students must collaborate to complete the following:

* Improve CSS styling
* Ensure the chessboard is perfectly centered
* Clean up the code

Each student must make **at least one additional commit**.

Total commits required in the repository:

```txt
Minimum 4 commits
```

---

## Part 6 - Verifying Contributions

Your repository must show:

* **Both students as contributors**
* Separate commits from each student
* Meaningful commit messages

You can verify this in the **commit history** on **GitHub**.

Note:
> If only one student appears in the commit history, the group will receive **zero marks for collaboration**.

---

## Submission

Submit the following:

1. GitHub repository link
2. Names of both students

---

## Grading Criteria

| Component                                 | Marks |
| ----------------------------------------- | ----- |
| Chessboard layout (8×8 grid)              | 3     |
| CSS styling and centering                 | 2     |
| Git commits                               | 3     |
| Collaboration (both students contributed) | 2     |

Total: **100 marks**

---
