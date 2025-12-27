# I

To check available branches on GitHub, you have a few options:

**On the GitHub website:**
- Go to your repository
- Click the branch dropdown menu (usually shows "main" or "master" by default) near the top left
- You'll see a list of all branches with a search box to filter them

**Using Git command line:**
```bash
# See local branches
git branch

# See all branches (local and remote)
git branch -a

# See only remote branches
git branch -r

# Get fresh list of remote branches
git fetch
git branch -r
```

**Using GitHub CLI:**
```bash
gh repo view --json branches -q '.branches[].name'
```

The command line approach is usually fastest if you already have the repo cloned. The `git branch -a` command is particularly useful because it shows you everything at once - your local branches and what exists on the remote repository.

# II
To delete the `master` branch both locally (if you create it) and remotely, use:

**Delete the remote branch:**
```bash
git push origin --delete master
```

Since you only have `main` checked out locally right now, you don't need to delete any local branches. But if you had checked out `master` locally at some point, you'd also run:

```bash
git branch -d master
```

After deleting the remote branch, you can clean up the remote tracking reference with:
```bash
git fetch --prune
```

This removes any references to remote branches that no longer exist on the server.

# III


I see you're starting fresh with git in your Documents folder. Here's what to do:

```bash
# Check if git is already initialized (look for .git folder)
# If there's no .git folder, initialize it first:
git init

# Add your files
git add .

# Make your first commit
git commit -m "Initial commit"

# Connect to the existing remote repository
git remote add origin https://github.com/username/repo-name.git

# Push to the remote (you'll need authentication here)
git push -u origin main

# If prompted for authentication:
# Username: your-github-username
# Password: your-personal-access-token (NOT your GitHub password)

# To create a Personal Access Token (PAT):
# 1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
# 2. Generate new token
# 3. Give it a name and select scopes (at minimum: 'repo' for private repos)
# 4. Copy the token immediately (you won't see it again!)
# 5. Use this token as your password when git prompts you

# Alternative: Use token directly in the URL (less secure, but convenient)
# git remote set-url origin https://your-token@github.com/username/repo-name.git

# Note: If the branch is named 'master' instead of 'main', use:
# git push -u origin master

# If the remote already has commits and you get a rejection, you may need to pull first:
# git pull origin main --rebase
# Then push again: git push -u origin main
```

**For the token access:**

Since GitHub deprecated password authentication, you'll need either:

1. **Personal Access Token (PAT)** - When you push, use your token as the password:
   - Generate one at: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Give it `repo` scope
   - When prompted for password during push, paste the token

2. **SSH Key** (better long-term solution):
   ```bash
   # Generate SSH key
   ssh-keygen -t ed25519 -C "your_email@example.com"
   
   # Add to ssh-agent
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   
   # Copy public key and add to GitHub
   cat ~/.ssh/id_ed25519.pub
   
   # Then use SSH URL instead:
   git remote set-url origin git@github.com:username/repo-name.git
   ```

What's the repository you're trying to connect to? I can give you the exact commands.