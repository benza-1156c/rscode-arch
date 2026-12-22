# rscode-arch

Arch Linux pacman repository for [RSCode](https://github.com/rokartur/rscode),
built and published automatically by GitHub Actions. The workflow checks the
upstream GitHub releases hourly, downloads the latest official
`.pacman` package, verifies its SHA-256 against the release digest, builds a
repo database, and deploys it to GitHub Pages.

## Use it

Add to `/etc/pacman.conf`:

```ini
[rscode]
SigLevel = Optional TrustAll
Server = https://benza-1156c.github.io/rscode-arch
```

Then install/update like any other package:

```bash
sudo pacman -Syy rscode   # first time
sudo pacman -Syu          # afterwards (hourly checks upstream for new releases)
```

Packages are the unmodified prebuilt binaries from the upstream
[rokartur/rscode](https://github.com/rokartur/rscode) releases — nothing is
compiled locally.
