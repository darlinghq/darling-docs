# Darling Docs

This repository stores the contents of https://docs.darlinghq.org

Generating a local copy
-----------------------

Download or compile mdbook from: https://github.com/rust-lang/mdBook/releases, or install a package from your Linux distribution if available.

Then run:

```
mdbook build
```

Or use `mdbook serve --open` for a live-reloading preview.

The resulting book will be available as a set of HTML files under the newly-created "book" subdirectory.

Deployment
----------

Every push to `master` is built and published to GitHub Pages by `.github/workflows/pages.yml`. Pull requests are built but not deployed.
