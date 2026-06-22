To push code to GitHub, follow these steps:

### 1. Create a repository on GitHub

* Go to [GitHub](https://github.com?utm_source=chatgpt.com)
* Click **New Repository**
* Give it a name and create it

### 2. Open a terminal in your project folder

```bash
cd path/to/your/project
```

### 3. Initialize Git (if not already initialized)

```bash
git init
```

### 4. Add all files

```bash
git add .
```

### 5. Commit the files

```bash
git commit -m "Initial commit"
```

### 6. Connect your local project to GitHub

Replace `your-username` and `repo-name` with your values:

```bash
git remote add origin https://github.com/your-username/repo-name.git
```

### 7. Push the code

For a new repository:

```bash
git branch -M main
git push -u origin main
```

### If Git asks for authentication

GitHub no longer accepts passwords for Git operations. Use:

* A **Personal Access Token (PAT)**, or
* **SSH keys**

GitHub's guide:

* [GitHub Docs - Pushing commits to a remote repository](https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository?utm_source=chatgpt.com)

### Verify

Refresh your GitHub repository page. Your files should appear there.

If you're using **VS Code**, **Git Bash**, **Windows**, **Mac**, or **Linux**, let me know and I can give the exact steps for your setup.