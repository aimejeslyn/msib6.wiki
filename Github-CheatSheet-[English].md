### Three Main States in Git: "Modified", "Staged", and "Committed"

In Git, files go through three main states as you manage and track changes: "modified", "staged", and "committed".

### 1. Modified
The "modified" state occurs when changes have been made to a file in the working directory but have not yet been added to the staging area. This means the file has been modified but is not yet saved in Git.

To move a file from the "modified" state to the "staged" state, you use the `git add` command to add the file to the staging area.

### 2. Staged
The "staged" state is when changes to a file have been added to the staging area. Files in the staging area are ready to be committed to the repository.

To move a file from the "staged" state to the "committed" state, you use the `git commit` command to create a commit with the changes.

### 3. Committed
The "committed" state occurs when changes to a file have been committed to the Git repository. Committed files become part of the version history.

![Uploading image.png…]()

source images: https://medium.com/@lucasmaurer/git-gud-the-working-tree-staging-area-and-local-repo-a1f0f4822018

### Initial Configuration
After installing Git, the first step is to configure your user information:
```bash
git config --global user.name "aime jeslyn"
git config --global user.email jeslyns62@gmail.com
git config --list
git config --global init.defaultBranch main
```

### Creating a Repository
To create a new repository:
```bash
git init <directory-name>  # Initialize a repository in a specific directory
git init .                 # Initialize a repository in the current directory
```

### Setting `.gitignore`
Use a `.gitignore` file to ignore specific files or directories in Git.

### Checking Status and History
Check the status and history of changes:
```bash
git status           # View the status of files in the repository
git log              # View the commit history
git log --oneline    # View commit history in one-line format
git log index.html   # View commit history for a specific file
git log --author='aime jeslyn'  # View commit history by a specific author
```

### Comparing Code
View differences between current code and committed code:
```bash
git diff index.html          # See differences between working directory and staging area
git diff <commit1> <commit2> # See differences between two commits
```

### Adding Changes to the Staging Area
Add changes to the staging area before committing:
```bash
git add .            # Add all modified files
git add index.html   # Add a specific file
git add index.html style.css app.js  # Add multiple files
```

### Undoing Changes Before Staging
Undo changes before they are added to the staging area:
```bash
git checkout <file>    # Restore a file from the working directory to its last staged version
git reset              # Unstage changes in the staging area
git revert -n <commit> # Revert changes from a specific commit
```

### Branch Usage
Manage branches for separate development:
```bash
git branch <branch-name>      # Create a new branch
git checkout <branch-name>    # Switch to a different branch
git branch -d <branch-name>   # Delete a branch
```

### Common Workflow Steps
Common steps for using Git:
```bash
git init .                           # Initialize a repository in the current directory
git add .                            # Add all changes to the staging area
git commit -m "comment"              # Commit changes with a commit message
git push origin main / <branch-name> # Upload changes to Remote Repository (GitHub)
```
