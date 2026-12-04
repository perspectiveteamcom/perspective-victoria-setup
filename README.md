# Налаштування Perspective Victoria

Цей репозиторій містить файли Compose й конфігурацію для встановлення центрального стеку спостережуваності та підключення магазинів Magento. Скомпільований майстер налаштування й агенти публікуються в [репозиторії вихідного коду інструментів](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source).

Файли `compose*.yaml`, `config/` та `examples/` підтримуються в цьому репозиторії. Після встановлення каталоги на зразок `libexec/` і `tools/` містять файли з архіву релізу. Git ігнорує ці файли.

## 1. Клонуйте репозиторій

На центральному сервері з Linux AMD64 або ARM64 використовуйте обліковий запис із доступом до Docker і Docker Compose. Також потрібні Git, `curl`, `tar`, `sha256sum` і доступ до обох репозиторіїв на GitHub. Щоб магазини могли надсилати телеметрію, підготуйте DNS-ім’я й чинний TLS-сертифікат для центральної точки входу HTTPS.

Для нового встановлення в `/opt/victoria` виконайте:

```sh
sudo install -d -o "$(id -un)" -g "$(id -gn)" /opt/victoria
git clone git@github.com:perspectiveteamcom/perspective-victoria-setup.git /opt/victoria
```

## 2. Завантажте й установіть майстер

Завантажте архів для **архітектури центрального сервера** та файл `SHA256SUMS` з одного [релізу на GitHub](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/releases/latest). Для `x86_64` виберіть `observability-runtime-linux-amd64.tar.gz`, а для `aarch64` — `observability-runtime-linux-arm64.tar.gz`. Файли розміщено в розділі **Assets** на сторінці релізу.

Завантажте файли в браузері й перенесіть їх на центральний сервер або скористайтеся GitHub CLI. Якщо репозиторій вимагає автентифікації, спочатку виконайте `gh auth login --hostname github.com`.

```sh
(
  set -eu
  case "$(uname -m)" in
    x86_64) arch=amd64 ;;
    aarch64|arm64) arch=arm64 ;;
    *) echo "Непідтримувана архітектура центрального сервера" >&2; exit 1 ;;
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

Якщо ви завантажили файли в браузері, виконайте команди з каталогу, де лежать обидва файли. На сервері ARM64 підставте назву архіву для ARM64.

```sh
archive=observability-runtime-linux-amd64.tar.gz
awk -v asset="$archive" '$2 == asset { print }' SHA256SUMS | sha256sum --strict --check &&
  tar -xzf "$archive" -C /opt/victoria
```

Щоб установити певну версію через `gh`, додайте її тег одразу після `gh release download`. Для встановлення на центральному сервері достатньо готового архіву. [Довідка GitHub CLI](https://cli.github.com/manual/gh_release_download)

## 3. Запустіть центральний стек

```sh
cd /opt/victoria
./observability
```

1. Виберіть **1. Центр: початкове налаштування та запуск**. Майстер створить облікові дані, підготує Grafana й запустить спільні служби Docker.
2. Виберіть **4. Налаштувати HTTPS endpoint / конфіг Nginx**, щоб налаштувати або перевірити URL приймання телеметрії, доступний із серверів магазинів. Скористайтеся наявним зворотним проксі або конфігурацією Nginx, яку підготує майстер.
3. Виберіть **5. Статус центральних служб**, щоб перевірити стан служб. Grafana прослуховує `127.0.0.1:3000` на центральному сервері. Підключіться через SSH-тунель або налаштований приватний проксі. Створений пароль Grafana зберігається у файлі `.env`.

Панель **Dashboards → Operations → Active Issues** показує активні алерти Grafana за проєктами й окремі таблиці правил vmalert. Панель встановлює майстер із runtime `v0.1.3` або новішим.

## 4. Підключіть магазин

1. На центральному сервері запустіть `./observability` і виберіть **2. Створити середовище проєкту**. Вкажіть унікальний ідентифікатор середовища (slug), URL приймання телеметрії, ім’я хоста магазину і спосіб розгортання агентів.
2. Відкрийте збережений профіль командою `./observability --project <slug>`. У меню виберіть **3**, щоб створити облікові дані й комплект, **4**, щоб підключити комплект до спільного стеку, і **5**, щоб експортувати архів для сервера магазину.
3. Перенесіть архів на сервер магазину й дотримуйтеся інструкцій у розпакованому файлі `agent/README.md`. Для встановлення безпосередньо на Linux розпакуйте архів у каталог встановлення агента й виконайте `sudo ./observability-agent setup` з каталогу `agent/`. Для Hypernode, Docker, Warden або Kubernetes скористайтеся інструкцією зі згенерованого комплекту.
4. На центральному сервері відкрийте меню цього проєкту й виберіть **7**, щоб перевірити надходження телеметрії.

Центральна частина комплекту зберігається на центральному сервері в `projects/<bundle>/central/`. Експортований архів містить файли `agent/` для сервера магазину. [Докладна інструкція з підключення магазину](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/blob/main/docs/confluence/devops/project-installation/project-installation.md)

## Оновлення й резервні копії

Щоб отримати зміни конфігурації, виконайте `git pull --ff-only` у `/opt/victoria`. Оновлюйте виконувані файли окремо. Завантажте потрібну версію архіву, перевірте контрольну суму й розпакуйте його, як описано вище. Зміни центральних служб застосовуйте за [інструкцією з оновлення центрального сервера](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/blob/main/docs/confluence/devops/central-instance/central-update.md).

Зберігайте `.env`, `secrets/`, `config/projects/`, `projects/`, `config/grafana-central/` та `.local/` у приватних резервних копіях. Зберігайте активні комплекти за шляхами з `.local/manager/compose-files`, щоб майстер міг відтворити конфігурацію спільних служб. Створюйте резервні копії томів Docker із даними спостережуваності.

## Спільні перевірки й алерти магазинів

Для спільних служб потрібен runtime `v0.1.2` або новіший. Майстер під час підключення проєкту додає його HTTP-перевірки, браузерні сценарії та правила алертів до спільних служб. Для вже підключених серверів магазинів URL приймання телеметрії й облікові дані залишаються чинними.

| Служби | Файл Compose | Локальний файл із конфігурацією активних проєктів |
| --- | --- | --- |
| Blackbox Exporter і vmagent | `compose.storefront.yaml` | `.local/storefront/compose.yaml` |
| Браузерний runner і OpenTelemetry Collector | `compose.synthetic.yaml` | `.local/synthetic/compose.yaml` |
| vmalert для правил проєктів | `compose.project-alerts.yaml` | `.local/project-alerts/compose.yaml` |

Для ручного запуску передавайте Compose відповідну пару файлів після основного файлу й активних файлів проєктів. Старі комплекти, у яких прописані окремі служби, продовжують використовувати їх. Оновлення архіву майстра саме по собі не переносить чинні проєкти на спільні служби. [Ручна робота з повним набором Compose-файлів](https://github.com/perspectiveteamcom/perspective-victoria-toolset-source/blob/main/docs/confluence/devops/central-instance/shell-manager.md#повний-набір-compose-файлів)
