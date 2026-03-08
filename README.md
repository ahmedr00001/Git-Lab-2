# Git Lab 2 - ITI System Administration

This repository contains the practical application of Git branching, merging, tagging, and stashing strategies as required for Lab 2.

---

## 1. Branching and Merging
In this section, we practiced creating features in isolated branches and merging them back into the main production line.

### Steps Taken:
* **Created Branches:** Created two local branches named `dev` and `test`.
* **Feature Development:** Created `dev-file.txt` on the `dev` branch and `test-file.txt` on the `test` branch.
* **Remote Synchronization:** Pushed both local branches to the remote repository.
* **Merging:**  
  * Merged `dev` into `main` (Fast-forward).  
  * Merged `test` into `main` (Recursive strategy).
* **Cleanup:** Deleted both `dev` and `test` branches locally and remotely after a successful merge.

### Commands Used:
```bash
# Create and switch branches
git checkout -b dev
git checkout -b test

# Merging to main
git checkout main
git merge dev
git merge test

# Delete branches locally
git branch -d dev
git branch -d test

# Delete branches remotely
git push origin --delete dev
git push origin --delete test
```

---

## 2. Working with Tags
Tags are used to mark specific points in a repository's history as being important, typically for releases.

### Steps Taken:
* **Create Annotated Tag:** Created a tag named `v1.7` with a descriptive message.
* **Push Tag:** Pushed the specific tag to the remote repository.
* **List Tags:** Used `git tag` to view all available tags.
* **Delete Tag:**
  * Locally: `git tag -d v1.7`
  * Remotely: `git push origin --delete v1.7`

### Commands Used:
```bash
# Create annotated tag
git tag -a v1.7 -m "version 1.7"

# Push to remote
git push origin v1.7

# List all tags
git tag

# Delete local and remote tag
git tag -d v1.7
git push origin --delete v1.7
```

---

## 3. Git Stashing
To switch branches without committing unfinished work, we used the stash command.

### Steps Taken:
* **Stash Changes:** Use `git stash` to temporarily shelf changes.
* **Apply Changes:** Use `git stash pop` to bring the changes back to the working directory.

### Commands Used:
```bash
# How to checkout another branch without committing (using stash)
git stash
git checkout <other-branch>

# To return and apply changes later
git checkout <original-branch>
git stash pop
```

---

## 4. README Media
To add an image to this README.md file, use the following syntax:

```markdown
![Alt Text](/screen/wallpaper.jpg)
```
![Lab Screenshot](screen/wallpaper.jpg)

