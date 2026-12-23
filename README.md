# homebrew-devzone

Homebrew tap and Scoop bucket of [devzone](https://www.npmjs.com/package/devzone): a development workspace in a
Kubernetes cluster, ready in one command. This repository holds the release archives (binaries and package files)
and the install manifests only, no source code. They are generated and published by devzone's release script.

## Install

macOS and Linux (Homebrew):

```bash
brew install simbienvenuehoulboumi/devzone/devzone
```

Windows (Scoop):

```powershell
scoop bucket add devzone https://github.com/SimBienvenueHoulBoumi/homebrew-devzone
scoop install devzone/devzone
```

Update with `brew upgrade devzone` or `scoop update devzone`, then run `devzone update` in each devzone folder.
Each archive is checked against its SHA-256 sum (in the formula, the manifest and the `SHA256SUMS` file of each
release). The binaries are not yet notarized on macOS nor signed for Windows SmartScreen.

## Publication

Each release published here by devzone's `ci/release.sh --tap` starts `.github/workflows/publish.yml`: it publishes
the attached npm package on npm (trusted publishing, with provenance) and builds the workspace image
`ghcr.io/simbienvenuehoulboumi/devzone-workspace` from the package and the attached pod CLI (linux/amd64, arm64).

## License

devzone is distributed under the GNU General Public License v3.0 (see `LICENSE` in each archive).
