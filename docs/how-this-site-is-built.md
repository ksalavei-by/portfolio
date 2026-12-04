# How this site is built

This portfolio is documentation treated as code.

- **Source:** Every page is a Markdown file in a [public Git repository](https://github.com/ksalavei-by/portfolio).
- **Build:** [MkDocs](https://www.mkdocs.org/) with the Material theme turns the Markdown into a static site.
- **Checks:** A GitHub Actions workflow builds the site on every change and fails if a link is broken.
- **Review:** Changes are made on a branch and merged through a pull request.
- **Publishing:** When a pull request is merged into `main`, GitHub Actions deploys the site to GitHub Pages.
- **Style:** The samples follow the Microsoft Writing Style Guide, with two deliberate exceptions. Dates are written day month year (for example, 15 March 2027) because the audience is international. Timestamps in technical notices use the 24-hour clock in Coordinated Universal Time (UTC).
