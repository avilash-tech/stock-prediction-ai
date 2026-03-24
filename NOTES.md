1. Repository (Repo)
A project folder tracked by Git.
2. Initialize Git
git init

👉 Converts a normal folder into a Git repository.

3. Check Status
git status

👉 Shows:

Modified files
Untracked files
Commit status
4. Add Files to Git
git add README.md

or

git add .

👉 Moves files to staging area.

5. Commit Changes
git commit -m "Initial commit"

👉 Saves a version of your project.

6. Connect to GitHub
git remote add origin https://github.com/username/repo-name.git

👉 Links local project to GitHub.

7. Rename Branch
git branch -M main

👉 Changes default branch from master → main.

8. Push Code to GitHub
git push -u origin main

👉 Uploads project to GitHub.

Git Branching (VERY IMPORTANT)
🔹 What is a Branch?
A branch is a separate version of your project
It allows you to work without affecting the main code

👉 Think:

main (stable code)
   │
   ├── feature-data
   ├── feature-model
   └── feature-ui
🔹 Why Developers Use Branches

Without branches:

You break your main code 😅

With branches:

Safe development
Easy testing
Professional workflow