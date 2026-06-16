# Deploy to GitHub Pages

This folder is already a committed git repository for the interactive map.

## Option A: GitHub CLI

From this folder:

```bash
gh auth login -h github.com -p https -w
gh repo create bolivia-renewable-siting-map --public --source . --push
gh api repos/:owner/bolivia-renewable-siting-map/pages \
  --method POST \
  --field 'source[branch]=main' \
  --field 'source[path]=/'
```

The live map will be:

```text
https://astrohunter69.github.io/bolivia-renewable-siting-map/
```

## Option B: GitHub Website

1. Create a new public GitHub repository named `bolivia-renewable-siting-map`.
2. Upload all files from this folder.
3. Go to repository `Settings`.
4. Open `Pages`.
5. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Save.

GitHub usually publishes the site within a minute or two.
