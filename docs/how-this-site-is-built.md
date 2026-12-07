# How this site is built

This portfolio is documentation treated as code.

- **Source:** Every page is a Markdown file in a [public Git repository](https://github.com/ksalavei-by/portfolio).
- **Build:** [MkDocs](https://www.mkdocs.org/) with the Material theme turns the Markdown into a static site.
- **Checks:** A GitHub Actions workflow builds the site on every change and fails if a link is broken.
- **Style checks:** [Vale](https://vale.sh/) checks the prose against rules based on the Microsoft Writing Style Guide. It reports issues in the build log but doesn't block publishing.
- **Review:** Changes are made on a branch and merged through a pull request.
- **Publishing:** When a pull request is merged into `main`, GitHub Actions deploys the site to GitHub Pages.
