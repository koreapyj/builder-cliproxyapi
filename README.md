# builder-cliproxyapi

Daily mirror of [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)
release Docker images, republished to GHCR.

## What this does

[`.github/workflows/build-release.yml`](.github/workflows/build-release.yml) runs once a day
(03:17 UTC) and can also be triggered manually:

1. Looks up the latest release tag of the upstream repo via the GitHub API.
2. Checks whether `ghcr.io/<owner>/cliproxyapi:<tag>` already exists.
3. If it doesn't: checks out upstream at that tag, builds upstream's own Dockerfile for
   `linux/amd64` + `linux/arm64` with `VERSION`/`COMMIT`/`BUILD_DATE` build args, and pushes
   `ghcr.io/<owner>/cliproxyapi:<tag>` and `:latest`.
4. If it does: does nothing. No state file is used — ghcr.io itself is the source of truth,
   so re-runs are safe and idempotent.

## Manually trigger

Actions tab → "Mirror CLIProxyAPI release to GHCR" → **Run workflow**, or:

    gh workflow run build-release.yml

To rebuild and re-push a tag that already exists in GHCR, check the **force** box in the
Run workflow dialog, or:

    gh workflow run build-release.yml -f force=true

## Pulling the image

    docker pull ghcr.io/<owner>/cliproxyapi:latest

The package defaults to **private** on first publish. Go to the package's settings on GitHub
and set visibility to Public if you want anonymous pulls.
