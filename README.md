# During Search Prototype (Fixed, GitHub Pages PWA)

This is a static deployable project with 4 variants (`v1` to `v4`) and mobile/laptop parity fixes.

## Fixes applied
- During-search query normalization (`normalizeQuery`) in all variants.
- Search input mobile controls: `autocapitalize="none"`, `autocorrect="off"`, `spellcheck="false"`, `inputmode="search"`.
- SW registration uses relative path (`./sw.js`) in all variants.
- PWA manifest + SW use relative URLs for GitHub Pages subpaths.
- Cache-buster version bumped to `8`.

## Deploy to GitHub Pages
1. Push this folder as a repo to GitHub.
2. Keep branch as `main`.
3. In repo `Settings -> Pages`, set source to `GitHub Actions`.
4. Push to `main` and wait for workflow `Deploy Static Site to GitHub Pages`.

Your PWA link will be:
`https://<username>.github.io/<repo-name>/`
