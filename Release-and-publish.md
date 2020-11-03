How to make a new relase of `soundcraft-ui-connection` on NPM

* add entry to `CHANGELOG.md`. The GitHub URL should reflect the latest and the new version tags so that they can be compared.
* Bump version number
  - `package.json`
  - `packages/mixer-connection/package.json`
* commit with message `release: X.Y.Z`
* run build: `nx build mixer-connection`
* run tests: `nx test mixer-connection`
* create release on GitHub and ad tag `X.Y.Z`
* `cd dist/packages/mixer-connection`
* `npm publish`

