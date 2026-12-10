# Установка Docker, `docker-compose.yml`, `.env*`, версии PHP и БД

> До старта, если пользователь не задал стек явно, уточни одним вопросом: среда (локально на macOS/Windows или Linux-сервер), версии **PHP** (по умолчанию `8.2`, есть `8.3`/`8.4`) и **БД** (Percona `8.0`/`8.4` или `postgres`), нужны ли **Redis** (для БУС необязателен), **Memcached**, **Push** (для Б24), **Sphinx**, **Basic Auth / запрет индексации**.

## 1. Установка Docker Engine и Compose v2 (Linux, macOS, Windows)

Хосту нужны **Docker Engine** и **Compose v2** (`docker compose version`).

- **macOS:** Docker Desktop, OrbStack или Colima. На **Apple Silicon (`arm64`)** при отсутствии `arm64`-манифеста у нужного образа `quay.io/bitrix24/*` добавь `platform: linux/amd64` в `docker-compose.override.yml` (Rosetta/QEMU).
- **Windows:** WSL2 + Docker Desktop (или Docker Engine в WSL2). Храни проект **внутри ФС WSL2** (`~/projects/...`, не `/mnt/c/...` — NTFS сильно тормозит Битрикс) и включи LF (`git config --global core.autocrlf input`), иначе `\r\n` сломает `.env*` и конфиги в Linux-контейнерах.
- **Linux:** сначала проверь `/etc/os-release` (`ID`, `VERSION_CODENAME`).

**Debian / Ubuntu** (`${ID}` = `debian` или `ubuntu`):

```bash
. /etc/os-release
apt-get update && apt-get install -y ca-certificates curl gnupg git rsync apache2-utils zstd
install -m 0755 -d /etc/apt/keyrings
curl -fsSL "https://download.docker.com/linux/${ID}/gpg" -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/${ID} ${VERSION_CODENAME} stable" > /etc/apt/sources.list.d/docker.list
apt-get update && apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker && docker compose version
```

**EL-семейство** (CentOS Stream, AlmaLinux, Rocky, Oracle Linux):

```bash
dnf install -y dnf-plugins-core git curl rsync httpd-tools zstd
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker && docker compose version
```

**РЕД ОС, Astra Linux, ALT Linux и др.:** не подключай слепо репы `ubuntu`/`centos` (кодовые имена и политики не совпадут). Ставь Docker и Compose v2 из штатных репозиториев ОС или корпоративного зеркала (`dnf search docker` / `apt-cache policy docker.io docker-ce docker-compose-plugin`).

На сервере проверь файрвол (`ufw`, `firewalld`, `nftables`): наружу только `22`, `80`, `443`. Docker `ports: "HOST:CONT"` обходит `ufw` — не публикуй `3306`, `6379`, `5432`, `9000`, `11211`.

## 2. Клонирование `bitrix-tools/env-docker` и настройка секретов

На Linux-сервере удобно `/opt/bitrix-docker`, локально (macOS/Windows) — каталог проекта (на Windows — внутри ФС WSL2):

```bash
git clone -c core.autocrlf=input --depth 1 https://github.com/bitrix-tools/env-docker.git ./env-docker
cd ./env-docker
```

Обязательно замени заглушки до первого `docker compose up -d`:

| Файл | Переменная / директива | Что задать |
| --- | --- | --- |
| `.env` | `COMPOSE_PROJECT_NAME`, `TZ` | имя проекта (например `dev`) и таймзону (`Europe/Moscow` / `Europe/Saratov`) |
| `.env_mysql` | `MYSQL_ROOT_PASSWORD` | сильный случайный пароль (`openssl rand -hex 16`) |
| `.env_postgresql` | `POSTGRES_PASSWORD` | сильный пароль (если сервис остаётся в compose) |
| `.env_push` | `PUSH_SECURITY_KEY` | 64–128 случайных символов |
| `.env_redis` + `confs/redis/redis.conf` | `REDIS_PASSWORD` + `requirepass` | при включении пароля Redis синхронизируй оба файла и `.settings.php` |

Проверь, что заглушек не осталось: `grep -rn 'CHANGE_' .env* confs/redis/redis.conf`.

## 3. Выбор версий PHP и БД

В `docker-compose.yml` по умолчанию активна базовая пара (например PHP `8.2` и Percona `8.0`), а остальные поддерживаемые образы закомментированы рядом, их конфиги лежат в `./confs/php*/`.

Если нужна другая версия PHP или БД, поправь `docker-compose.yml` (или `docker-compose.override.yml`) до первого запуска:

1. **БД (`mysql` или `postgres`):** выбери нужный тег `quay.io/bitrix24/percona-server:...` из `docker-compose.yml` (ветка `8.0` или `8.4`, менять **до первой инициализации тома `mysql_lib_data`**!) либо используй сервис `postgres`.
2. **Сервис `php`:** выбери нужный тег `quay.io/bitrix24/php:<версия>-fpm-v1-alpine` из `docker-compose.yml` и соответствующий том конфигов `./confs/php<XY>/etc/:/usr/local/etc/` (например `php83` или `php84`).
3. **Сервис `cron`:** синхронно переключи на **тот же** образ PHP и том `./confs/php<XY>/etc/:/usr/local/etc/`!
4. Обнови таймзону в `confs/php<XY>/etc/php/conf.d/timezone.ini` под значение `TZ` из `.env`.

## 4. Состав сервисов и запуск

Поднимай только согласованные сервисы (`redis` добавляй, только если нужен; локально на macOS/Windows `lego` обычно не нужен):

```bash
# Локально (macOS / Windows / Linux, порты 8588/8589):
docker compose up -d mysql php nginx cron
# На публичном сервере с HTTPS (и опционально redis):
docker compose up -d mysql php nginx cron lego
docker compose ps
```

Или зафиксируй `profiles: ["extra"]` в `docker-compose.override.yml` для неиспользуемых сервисов (`redis`, `postgres`, `memcached`, `push-sub`, `push-pub`, `sphinx`, `ssl`), чтобы `docker compose up -d` всегда поднимал только рабочий набор.

> Опасно: `docker compose down -v` удаляет все именованные тома (`www_data`, `mysql_lib_data`, `ssl_data`). Для перезапуска используй `docker compose up -d` или `docker compose restart <service>`.

Проверь версии внутри контейнеров:

```bash
docker compose exec --user=bitrix php php -v
docker compose exec --user=bitrix cron php -v
docker compose exec mysql mysql --version
```
