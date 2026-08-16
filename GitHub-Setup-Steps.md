# GitHub Setup Steps

This document explains how to set up a local folder, initialize Git, connect it to GitHub, and push files.

## 1. Install Git

Download and install Git from:

https://git-scm.com/downloads

After installation, verify it works:

```bash
git --version
```

## 2. Open a terminal in the project folder

On Windows PowerShell:

```powershell
cd C:\path\to\your\folder
```

## 3. Initialize the folder as a Git repository

```bash
git init
```

## 4. Set your Git identity

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 5. Add files to Git

```bash
git add .
```

Or add one file:

```bash
git add newfile.txt
```

## 6. Commit the files

```bash
git commit -m "Initial commit"
```

## 7. Create or open a GitHub repository

Create a repo in GitHub, for example:

https://github.com/YOUR_USERNAME/YOUR_REPO

## 8. Connect the local repo to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
```

If the repo already exists and you want to rename the default branch to main:

```bash
git branch -M main
```

## 9. Push to GitHub

```bash
git push -u origin main
```

## 10. Push additional files later

```bash
git add .
git commit -m "Add updated file"
git push origin main
```

## Notes

- If a repo is not yet created, create it on GitHub first.
- If git is not recognized, close and reopen the terminal after installing Git.
- If GitHub asks for authentication, sign in with your GitHub account.

## Example used in this project

```bash
git init
git config --global user.name "Yonas"
git config --global user.email "yonas@example.com"
git add newfile.txt
git commit -m "Add new file"
git branch -M main
git remote add origin https://github.com/YonasM2023/Ymichael.git
git push -u origin main
```

This was the exact pattern used to push the repository to GitHub.
