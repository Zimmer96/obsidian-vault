[![ObsidianのGit PluginでWindowsとAndroidでノートを同期方法を紹介(画面操作説明付き) - Ohina Work](https://tse2.mm.bing.net/th/id/OIP.ajZYNLgqHrjqI0MMkB4j9QHaEZ?pid=Api)](https://ohina.work/post/obsidian/?utm_source=chatgpt.com)

Certainly! Here's a comprehensive guide to backing up your Obsidian vault on Windows using Git, ensuring your notes are safely stored and easily recoverable.

---

## 🧰 Prerequisites

Before proceeding, ensure you have the following:

1. **Git**: Version control software to track changes.
    
2. **GitHub Account**: For creating a remote repository.
    
3. **Obsidian**: Your note-taking application.
    
4. **Obsidian Git Plugin**: A community plugin for integrating Git with Obsidian.([Obsidian Forum](https://forum.obsidian.md/t/the-easiest-way-to-setup-obsidian-git-to-backup-notes/51429?utm_source=chatgpt.com "The Easiest Way to Setup Obsidian Git (to backup notes)"), [LSETC о мире IT на понятном языке](https://lsetc.ru/obsidian-git-backup-na-privatnyj-repozitorij-github/?utm_source=chatgpt.com "Obsidian Git Backup на приватный GitHub репозиторий"), [Reddit](https://www.reddit.com/r/ObsidianMD/comments/1bn2j9v/using_git_plugin_to_backup_an_existing_obsidian/?utm_source=chatgpt.com "Using Git plugin to backup an EXISTING Obsidian Vault"), [GitHub](https://github.com/Vinzent03/obsidian-git?utm_source=chatgpt.com "Vinzent03/obsidian-git"))
    

---

## 🛠️ Step-by-Step Setup

### 1. Install Git

- Download and install Git from the official website: [git-scm.com](https://git-scm.com/download/win).
    
- During installation, ensure to select the option to add Git to your system PATH.
    

### 2. Create a GitHub Repository

- Log in to your GitHub account.
    
- Click on the "+" icon in the top right corner and select **"New repository"**.
    
- Name your repository (e.g., `obsidian-vault`).
    
- Set the repository to **Private** to keep your notes secure.
    
- Do **not** initialize with a README or .gitignore; this will be done locally.([desktopofsamuel.com](https://desktopofsamuel.com/how-to-sync-obsidian-vault-for-free-using-git?utm_source=chatgpt.com "How to sync Obsidian vault for free using Git? | Samuel Wong — Hong ..."), [Dann Berg](https://dannb.org/blog/2024/obsidian-backup-github/?utm_source=chatgpt.com "How I back up my Obsidian vault to Github (free & cheap ..."), [Obsidian Forum](https://forum.obsidian.md/t/the-easiest-way-to-setup-obsidian-git-to-backup-notes/51429?utm_source=chatgpt.com "The Easiest Way to Setup Obsidian Git (to backup notes)"))
    

### 3. Initialize Git in Your Obsidian Vault

- Open **Command Prompt** or **PowerShell**.
    
- Navigate to your Obsidian vault directory:
    

```bash
  cd path\to\your\obsidian\vault
```

- Initialize a new Git repository:
    

```bash
  git init
```

- Add all files to the staging area:([LSETC о мире IT на понятном языке](https://lsetc.ru/obsidian-git-backup-na-privatnyj-repozitorij-github/?utm_source=chatgpt.com "Obsidian Git Backup на приватный GitHub репозиторий"))
    

```bash
  git add .
```

- Commit the changes:([LSETC о мире IT на понятном языке](https://lsetc.ru/obsidian-git-backup-na-privatnyj-repozitorij-github/?utm_source=chatgpt.com "Obsidian Git Backup на приватный GitHub репозиторий"))
    

```bash
  git commit -m "Initial commit"
```

- Add the remote repository:([LSETC о мире IT на понятном языке](https://lsetc.ru/obsidian-git-backup-na-privatnyj-repozitorij-github/?utm_source=chatgpt.com "Obsidian Git Backup на приватный GitHub репозиторий"))
    

```bash
  git remote add origin https://github.com/yourusername/obsidian-vault.git
```

- Push the changes to GitHub:
    

```bash
  git push -u origin master
```

### 4. Install the Obsidian Git Plugin

- Open Obsidian.
    
- Go to **Settings** → **Community plugins** → **Browse**.
    
- Search for **"Obsidian Git"** and click **Install**.
    
- After installation, click **Enable**.([Obsidian Forum](https://forum.obsidian.md/t/backup-and-sync-for-free/56476?utm_source=chatgpt.com "Backup and sync for free - Help"), [Stephan Miller](https://www.stephanmiller.com/sync-obsidian-vault-across-devices/?utm_source=chatgpt.com "How to Sync Obsidian Across All Your Devices (Including Free ..."), [ohina.work](https://ohina.work/post/obsidian/?utm_source=chatgpt.com "ObsidianのGit PluginでWindowsとAndroidでノートを同期方法を紹介(画面操作説明付き) - Ohina Work"))
    

### 5. Configure the Obsidian Git Plugin

- Go to **Settings** → **Obsidian Git**.
    
- Set the **Auto commit-and-sync interval** to your preferred time (e.g., 10 minutes).
    
- Enable **Auto pull updates on startup** to keep your vault synchronized.
    
- Disable **Disable push** to allow pushing changes to GitHub.
    
- In the **Commit message template**, you can use placeholders like `{{date}}` to include the current date in commit messages.([Obsidian Forum](https://forum.obsidian.md/t/the-easiest-way-to-setup-obsidian-git-to-backup-notes/51429?utm_source=chatgpt.com "The Easiest Way to Setup Obsidian Git (to backup notes)"), [ohina.work](https://ohina.work/post/obsidian/?utm_source=chatgpt.com "ObsidianのGit PluginでWindowsとAndroidでノートを同期方法を紹介(画面操作説明付き) - Ohina Work"), [Obsidian Forum](https://forum.obsidian.md/t/using-gitdesktop-github-obsidiangit-to-backup-vaults/14219?utm_source=chatgpt.com "Using Gitdesktop + Github + ObsidianGit to backup vaults"), [desktopofsamuel.com](https://desktopofsamuel.com/how-to-sync-obsidian-vault-for-free-using-git?utm_source=chatgpt.com "How to sync Obsidian vault for free using Git? | Samuel Wong — Hong ..."))
    

### 6. (Optional) Set Up Authentication

If you prefer not to enter your GitHub credentials each time:

- Generate a **Personal Access Token** on GitHub:
    
    - Go to **Settings** → **Developer settings** → **Personal access tokens**.
        
    - Click **Generate new token**, select the necessary scopes (e.g., `repo`), and click **Generate token**.
        
    - Copy the token; you won't be able to see it again.([Obsidian Forum](https://forum.obsidian.md/t/the-easiest-way-to-setup-obsidian-git-to-backup-notes/51429?utm_source=chatgpt.com "The Easiest Way to Setup Obsidian Git (to backup notes)"))
        
- In Obsidian Git settings, enter your GitHub username and the generated token as the password.
    

---

## 🔄 Automating Backups

The Obsidian Git plugin can automate backups:

- It can commit and push changes at regular intervals.
    
- It can pull updates from the remote repository on startup to keep your vault up to date.([GitHub](https://github.com/Vinzent03/obsidian-git?utm_source=chatgpt.com "Vinzent03/obsidian-git"))
    

Ensure that your vault is connected to a private GitHub repository to keep your notes secure.

---

## 💡 Tips

- Regularly check the **Obsidian Git** plugin settings to ensure synchronization is working as expected.
    
- Consider using **GitHub Desktop** for a graphical interface to manage your repository.
    
- For mobile access, you can use apps like **Working Copy** (iOS) or **Git** (Android) to clone your repository and access your notes.([Obsidian Forum](https://forum.obsidian.md/t/using-gitdesktop-github-obsidiangit-to-backup-vaults/14219?utm_source=chatgpt.com "Using Gitdesktop + Github + ObsidianGit to backup vaults"), [desktopofsamuel.com](https://desktopofsamuel.com/how-to-sync-obsidian-vault-for-free-using-git?utm_source=chatgpt.com "How to sync Obsidian vault for free using Git? | Samuel Wong — Hong ..."))
    

---

By following these steps, you'll have a robust, automated backup system for your Obsidian vault, leveraging Git and GitHub.

If you need assistance with setting up synchronization across multiple devices or have any other questions, feel free to ask!