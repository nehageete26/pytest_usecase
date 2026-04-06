# GitHub Push Guide 🚀

## Steps to Push Your Project to GitHub

### 1. Create a New Repository on GitHub
```
Go to https://github.com/new
- Do NOT initialize with README (we already have one)
- Do NOT add .gitignore (we already have one)
- Click "Create repository"
```

### 2. Add Remote Repository
Replace `YOUR_USERNAME` with your GitHub username:
```bash
git remote add origin https://github.com/YOUR_USERNAME/pytest_usecase.git
```

### 3. Verify Remote is Added
```bash
git remote -v
```
Expected output:
```
origin  https://github.com/YOUR_USERNAME/pytest_usecase.git (fetch)
origin  https://github.com/YOUR_USERNAME/pytest_usecase.git (push)
```

### 4. Push All Branches to GitHub
```bash
git push -u origin main
git push -u origin develop
git push -u origin feature/add-currency-support
```

### 5. View on GitHub
Open: `https://github.com/YOUR_USERNAME/pytest_usecase`

## Git Version Control Terminology

### 📌 **Commit**
- **What**: A snapshot of your code at a specific point in time
- **Why**: Tracks changes with a message explaining what changed and why
- **Example**: `Initial commit: Add pytest test suite with 43 tests`
- **Command**: `git add . && git commit -m "message"`

### 🌳 **Branch**
- **What**: An independent line of development
- **Why**: Work on features without affecting the main code
- **Types**:
  - `main` - Production-ready, stable code
  - `develop` - Integration branch for features
  - `feature/xxx` - Individual feature branches
- **Command**: `git branch develop` or `git checkout -b feature/name`

### 🔀 **Merge**
- **What**: Combining changes from one branch into another
- **Why**: Brings completed features into production
- **Process**: 
  1. Checkout target branch: `git checkout main`
  2. Merge source: `git merge develop`
- **Types**:
  - Fast-forward: Linear history (no merge commit)
  - 3-way merge: Creates merge commit for conflicts
- **Command**: `git merge branch_name`

### 📤 **Push**
- **What**: Upload local commits to remote repository (GitHub)
- **Why**: Share code with team, backup to cloud
- **Command**: `git push origin branch_name` or `git push -u origin branch_name`

### 📥 **Pull**
- **What**: Download and merge changes from remote repository
- **Why**: Get latest code from team members
- **Command**: `git pull origin branch_name`

### 🔄 **Workflow Summary**
```
1. Create Feature Branch
   git checkout -b feature/new-feature

2. Make Changes & Commits
   git add .
   git commit -m "Add new feature"

3. Merge to Develop
   git checkout develop
   git merge feature/new-feature

4. Merge to Main (Release)
   git checkout main
   git merge develop

5. Push to GitHub
   git push -u origin main
   git push -u origin develop
```

## Your Project Structure on GitHub

```
pytest_usecase/
├── main branch (production)
│   └── Latest stable code with currency support
├── develop branch (staging)
│   └── Integration branch for features
├── feature/add-currency-support branch
│   └── Individual feature branch (can be deleted after merge)
└── Main files
    ├── app.py (50 tests)
    ├── README.md
    ├── requirements.txt
    └── .gitignore
```

## Useful Git Commands Reference

```bash
# View branches
git branch -a

# View commit history
git log --oneline
git log --graph --all --oneline

# View current status
git status

# Undo last commit (keep changes)
git reset --soft HEAD~1

# View differences
git diff
git diff branch1 branch2

# Delete a local branch
git branch -d feature/add-currency-support

# Delete a remote branch
git push origin --delete feature/add-currency-support
```

## Continuous Integration (Optional)

Once on GitHub, you can add:
- GitHub Actions for automated testing
- Code coverage reports
- Automatic deployments
- Pull request checks

