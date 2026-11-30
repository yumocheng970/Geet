<div align="center">
# 🌱 Geet
 
**A simplified version control system, written from scratch in Java.**
 
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Course Project](https://img.shields.io/badge/Course%20Project-Nov%202022-4c8bf5?style=for-the-badge)
 
</div>
---
 
## 📖 About
 
Geet is a course project from November 2022 that rebuilds the core ideas of Git in Java: tracking files, staging changes, saving snapshots as commits, moving between versions, and syncing with a remote. The goal was to understand how a version control system works on the inside by building one.
 
## ✨ Features
 
| Command | What it does |
|---|---|
| `init` | Create a new, empty Geet repository in the current folder |
| `add <file>` / `add .` | Stage one file, or every changed file, for the next commit |
| `commit` | Save the staged changes as a new snapshot |
| `rm` | Remove a file from tracking |
| `reset` | Move back to an earlier commit, with three modes (below) |
| `log` | Show the commit history |
| `push` | Upload local commits to the remote repository |
| `pull` | Download new commits from the remote repository |
 
### 🔁 Reset modes
 
<!-- TODO: check that these match how Geet actually behaves -->
 
| Mode | Commit history | Staging area | Working files |
|---|---|---|---|
| `--soft` | moved back | kept | kept |
| default | moved back | reset | kept |
| `--hard` | moved back | reset | reset |
