# Safely updating an existing GitHub repository

This ZIP is a complete starter snapshot, but it does **not** contain your personal files unless you copy them into it. Do not delete your old repository folder or your backup.

## Recommended safe method

1. Keep your existing `HTML` folder and `HTML-BACKUP` folder unchanged until the new version is verified.
2. Extract this ZIP into a separate folder.
3. Copy your own completed exercises and projects from the backup into the matching folders in this new folder. Do not overwrite the new `README.md` or shared assets without checking them.
4. Open the new folder in VS Code and run:

```bash
git status
git remote -v
```

5. If this folder is not already a Git repository, initialize it and add the existing remote:

```bash
git init
git branch -M main
git remote add origin https://github.com/maryam-rz/html-learning-hub.git
```

6. Fetch the remote and preserve it with a backup branch before replacing anything:

```bash
git fetch origin
git push origin origin/main:refs/heads/backup-before-html-replacement
```

7. Only after checking the backup branch exists on GitHub, stage and commit the new files. For an existing Git repository, do not reinitialize it.
8. If you intentionally want the new snapshot to replace `main`, confirm the backup branch exists and then use `--force-with-lease` only when you understand that it rewrites the `main` branch history. Never use plain `--force` as a shortcut.

The previous `main` branch remains available at `backup-before-html-replacement` if the backup push succeeded.
