# Hangang Wang’s academic homepage

Open `index.html` in a browser to review the site. The bundled CV retains the original phone number and detailed address. Review the PDF before uploading it to a public repository.

## Publish on GitHub Pages

1. Review the page and CV locally.
2. After approval, create a repository named `<your-github-username>.github.io` and copy the contents of this folder into its `main` branch, including `.nojekyll` and `assets/`.
3. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save. Once the deployment succeeds, open **Visit site**. [GitHub Pages instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Update the site

- Edit `index.html` to update the page. For a new preprint version, update its Hexagon link and title as needed.
- Replace `assets/hangang-wang-cv.pdf` with the reviewed PDF using the same filename.
- Use `\(...\)` for inline math and `\[...\]` for displayed equations. MathJax loads from a CDN. [MathJax documentation](https://docs.mathjax.org/en/stable/web/start.html)
