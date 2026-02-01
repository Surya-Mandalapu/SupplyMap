# Push Supply Map to GitHub

Your project is committed locally. To create the repo on GitHub and push:

## 1. Create the repository on GitHub

1. Open [github.com/new](https://github.com/new).
2. **Repository name:** `SupplyMap` (or any name you prefer).
3. **Description:** optional, e.g. "Find what you need nearby – OpenStreetMap + AI ranking".
4. Choose **Public**.
5. **Do not** check "Add a README" (you already have one).
6. Click **Create repository**.

## 2. Add the remote and push

In a terminal, from this folder (`SupplyMap`), run (replace `YOUR_USERNAME` with your GitHub username):

```bash
git remote add origin https://github.com/YOUR_USERNAME/SupplyMap.git
git branch -M main
git push -u origin main
```

If you use SSH:

```bash
git remote add origin git@github.com:YOUR_USERNAME/SupplyMap.git
git push -u origin main
```

## 3. Optional: set your Git identity

If you want commits to show your name and email:

```bash
git config user.name "Your Name"
git config user.email "your@email.com"
```

Use `--global` to set for all repos, or omit it to set only for this repo.
