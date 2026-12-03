# Perspective Victoria setup

Use this repository to install the central observability stack and connect Magento stores. It contains the Compose files and configuration. The [toolset source repository](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source) publishes the compiled setup wizard and agent binaries.

This repository is the source of truth for `compose*.yaml`, `config/`, and `examples/`. After installation, folders such as `libexec/` and `tools/` contain files from the runtime archive. Git ignores those installed files.

## 1. Clone the setup

On a Linux AMD64 or ARM64 central server, use an account with Docker and Docker Compose access. You also need Git, `curl`, `tar`, `sha256sum`, and GitHub access to both repositories. For store traffic, prepare a DNS name and a valid TLS certificate for the central HTTPS endpoint.

For a fresh installation at `/opt/victoria`:

```sh
sudo install -d -o "$(id -un)" -g "$(id -gn)" /opt/victoria
git clone git@github.com:perspectiveteamcom/perspective-victoria-setup.git /opt/victoria
```

## 2. Download and install the wizard

Download the runtime archive for **the central server's architecture** and `SHA256SUMS` from the same [GitHub release](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/releases/latest). Choose `observability-runtime-linux-amd64.tar.gz` for `x86_64` or `observability-runtime-linux-arm64.tar.gz` for `aarch64`. The assets are under **Assets** on the release page.

You can download the assets in your browser and copy them to the central server, or use GitHub CLI. If the repository requires authentication, sign in with `gh auth login --hostname github.com` first.

```sh
(
  set -eu
  case "$(uname -m)" in
    x86_64) arch=amd64 ;;
    aarch64|arm64) arch=arm64 ;;
    *) echo "Unsupported central server architecture" >&2; exit 1 ;;
  esac

  archive="observability-runtime-linux-$arch.tar.gz"
  download_dir=$(mktemp -d)
  gh release download --repo perspectiveteamcom/perspective-victoria-toolset-source \
    --pattern "$archive" --pattern SHA256SUMS --dir "$download_dir"
  cd "$download_dir"
  awk -v asset="$archive" '$2 == asset { print }' SHA256SUMS | sha256sum --strict --check
  tar -xzf "$archive" -C /opt/victoria
)
```

If you downloaded the assets in your browser, run this from the directory holding both files. Use the ARM64 filename on an ARM64 server.

```sh
archive=observability-runtime-linux-amd64.tar.gz
awk -v asset="$archive" '$2 == asset { print }' SHA256SUMS | sha256sum --strict --check &&
  tar -xzf "$archive" -C /opt/victoria
```

To install a specific release with `gh`, add its tag immediately after `gh release download`. The central server needs no Go toolchain. [GitHub CLI download reference](https://cli.github.com/manual/gh_release_download)

## 3. Start the central stack

```sh
cd /opt/victoria
./observability
```

1. Choose **1. Центр: початкове налаштування та запуск**. The wizard generates credentials, prepares Grafana, and starts the shared Docker services.
2. Choose **4. Налаштувати HTTPS endpoint / конфіг Nginx** to configure or validate the telemetry URL reachable from the store servers. Use the existing reverse proxy or the wizard's Nginx configuration.
3. Choose **5. Статус центральних служб** to check the services. Grafana listens on `127.0.0.1:3000` on the central server. Access it through an SSH tunnel or your configured private proxy. The generated Grafana password is in `.env`.

## 4. Connect a store

1. On the central server, choose **2. Створити середовище проєкту** in `./observability`. Enter a unique slug for the store environment, the telemetry URL, the store hostname, and the store runtime.
2. Open the saved profile with `./observability --project <slug>`. In its menu choose **3** to generate credentials and the bundle, **4** to activate the bundle in the shared stack, then **5** to export the shop-side archive.
3. Transfer the exported archive to the store server and follow the extracted `agent/README.md`. On a native Linux store, unpack it into the intended agent installation directory and run `sudo ./observability-agent setup` from inside `agent/`. Follow the generated guide for Hypernode, Docker, Warden, or Kubernetes.
4. Back on the central server, open that project's menu and choose **7** to verify fresh telemetry.

The central half of the bundle stays under `projects/<bundle>/central/` on the central server. The export contains the shop-side `agent/` files. [Detailed store installation](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/blob/main/docs/confluence/devops/project-installation/project-installation.md)

## Update and back up

Pull setup configuration changes with `git pull --ff-only` in `/opt/victoria`. Update binaries separately by downloading, verifying, and extracting the desired runtime release as above. To apply central service updates, follow the [central update guide](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/blob/main/docs/confluence/devops/central-instance/central-update.md).

Keep `.env`, `secrets/`, `config/projects/`, `projects/`, `config/grafana-central/`, and `.local/` in private backups. Preserve the active bundle paths listed in `.local/manager/compose-files` so Compose can recreate the project services. Back up the Docker volumes that hold observability data.
