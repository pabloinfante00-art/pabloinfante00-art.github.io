# How to publish this portfolio on GitHub Pages

## Step 1: Create the repo

Go to github.com and create a new **public** repository named exactly:

```
pabloinfante00-art.github.io
```

## Step 2: Upload these files

Upload everything in this folder (`_config.yml`, `index.md`) to the root of that repo.

## Step 3: Add your photo (optional but recommended)

Create an `images/` folder in the repo and upload a square photo named `profile.jpg`.
Then the sidebar will show it automatically (it's already referenced in `_config.yml`).

## Step 4: Enable GitHub Pages

In your repo settings, go to **Pages** → set source to **main branch / root** → Save.

Your site will be live at: **https://pabloinfante00-art.github.io** within a few minutes.

---

## To add more projects later

Edit `index.md` and copy the project block pattern:

```markdown
### Project Title

[![View on GitHub](https://img.shields.io/badge/GitHub-View_on_GitHub-blue?logo=GitHub)](YOUR_GITHUB_LINK)

Description of the project.

**Methods:** ...
**Tools:** ...
```

---

## To add a project page (Jupyter notebook as HTML)

1. In Jupyter: File → Download as → HTML
2. Create a `projects/` folder in your repo
3. Upload the HTML file there
4. Link to it from index.md with:
   `[![Open Notebook](https://img.shields.io/badge/Jupyter-Open_Notebook-blue?logo=Jupyter)](projects/your-notebook.html)`
