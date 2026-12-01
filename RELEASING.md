# Releasing

A release is a tag. Pushing `vX.Y.Z` runs `.github/workflows/release.yml`, which checks the code, builds
the multi-arch image on ghcr.io and creates the GitHub release.

## Checklist

1. Bump the version in `package.json` (then `npm install` to refresh the lockfile) and add the entry to `CHANGELOG.md`.
2. `npm run check`
3. Merge to `main`, then `git tag vX.Y.Z && git push origin vX.Y.Z`.

The workflow refuses to go further if the tag and `package.json` disagree.

## npm

Publishing to npm uses [trusted publishing](https://docs.npmjs.com/trusted-publishers/): GitHub Actions
proves its identity to npm with a short-lived OIDC token, so no npm token is stored in this repository.

A trusted publisher is configured from the package's own settings page on npmjs.com, so the first
version is published by hand, once:

```bash
npm login                       # the account that owns the @evolurise scope
git checkout vX.Y.Z && npm ci && npm run check
npm publish --access public
```

Then, on npmjs.com, open the package → Settings → Trusted publisher → GitHub Actions and enter:

| Field | Value |
|---|---|
| Organization or user | `walidsadfi-evolurise` |
| Repository | `woocommerce-agent-ready` |
| Workflow filename | `release.yml` |

From the next tag on, the workflow sees the package on npm and publishes each release itself, with
provenance. If that step fails, the image and the GitHub release are still
published and the run ends red with a pointer to this configuration.
