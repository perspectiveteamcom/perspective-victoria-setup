# Perspective Victoria setup

This repository holds the central observability setup. It tracks the shared Compose definitions, configuration templates, Nginx configuration, image lock and example project profiles. The CLI, agent binaries and runtime build assets come from a release of the toolset source repository. [Toolset source and operator documentation](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source)

## Install the toolset runtime

On a build machine with Go and a checkout of the source repository, build the release archives.

```sh
go run ./cmd/package-release --runtime-only --output dist-runtime
```

Transfer the archive for the central server’s Linux architecture and its `SHA256SUMS` to an operator-controlled directory on the central server. Run the following from that directory. Use `arm64` for ARM64 hosts.

```sh
archive=observability-runtime-linux-amd64.tar.gz
grep -F "  $archive" SHA256SUMS | sha256sum --check &&
  tar -xzf "$archive" -C /opt/victoria
```

The archive installs the CLI, helpers and runtime resources at the paths used by Compose and the project generator. Use the same procedure to update the runtime. Update tracked setup files separately through Git. For a fresh installation, run `/opt/victoria/observability` from `/opt/victoria` and choose the central setup option.

## Installation state

Keep `.env`, `secrets/`, `config/projects/`, `projects/`, `config/grafana-central/` and `.local/` on the installation host and in its private backups. The manager loads the selected project bundles through the Compose file list in `.local/manager/compose-files`. Keep the referenced `projects/<bundle>/central/` directories available at their existing paths for container recreation. Docker volumes hold service data.
