# Git Basics
A personal reference for Git commands and working with GitHub through Ubuntu.
## Initial Setup
### Install Git and GitHub CLI

```bash
sudo apt update
sudo apt install git gh
```

### Configure Git

```bash
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR EMAIL"
```

### Authenticate with GitHub

```bash
gh auth login
```

Select GitHub.com, HTTPS, and authenticate through the web browser.
## Uploading Files from Ubuntu to GitHub
### 1. Clone the repository

```bash
cd ~
git clone https://github.com/USERNAME/REPOSITORY.git
```

Only necessary if the repository has not already been cloned.
### 2. Copy the file into the repository

```bash
cp ~/filename.c ~/REPOSITORY/
```

### 3. Navigate to the repository

```bash
cd ~/REPOSITORY
```

### 4. Check the repository status

```bash
git status
```

### 5. Stage the file

```bash
git add filename.c
```

### 6. Commit the changes

```bash
git commit -m "Add new file"
```

### 7. Push the changes to GitHub

```bash
git push
```

## Downloading Changes from GitHub

```bash
git pull
```

## Useful Commands

| Command | Description |
|---|---|
| `pwd` | Display current directory |
| `ls` | List files |
| `cd` | Change directory |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `vi` | Edit a file |
| `git status` | Check repository status |
| `git log` | View commit history |
| `git diff` | View unstaged changes |
| `git clone` | Clone a repository |
| `git add` | Stage changes |
| `git commit` | Record changes locally |
| `git push` | Upload commits |
| `git pull` | Retrieve and integrate changes |
| `git remote -v` | View remote repositories |
| `gh auth status` | Check authentication |

## Notes

- Initial setup generally only needs to be completed once.
- Replace placeholder names with actual file and repository names.
- Copying files preserves the original files.
- Always check which files are being staged.
- Never upload passwords, tokens, or restricted information.

I'll continue adding to this repository as I learn more!
