# prettier-config
personal prettier config

## Installation and usage

```bash
npm install --save-dev @iwharris/prettier-config
```

In `prettier.config.js`:

```javascript
module.exports = require('@iwharris/prettier-config');
```

## Releasing

Releases are automated with [release-please](https://github.com/googleapis/release-please). Use [conventional commits](https://www.conventionalcommits.org/) (`fix:`, `feat:`, `feat!:` for breaking changes). Each push to `master` updates a release PR with the next version and changelog. Merging it tags the release and publishes to npm from GitHub Actions through npm trusted publishing, with provenance.
