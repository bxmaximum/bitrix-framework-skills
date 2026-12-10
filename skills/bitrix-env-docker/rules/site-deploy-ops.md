# Деплой сайта в `env-docker`: `/opt/www`, БД, Redis, `cron` и почта

## 1. Файлы сайта и права в `/opt/www`

Файлы сайта внутри контейнеров `php`, `nginx` и `cron` находятся в `/opt/www/` (именованный том `www_data` или bind-mount `./www:/opt/www/`). Путь `/var/lib/docker/volumes/...` доступен на хосте только при rootfull Docker на Linux; на **macOS и Windows** (Docker Desktop / OrbStack / WSL2) том живёт внутри VM — для локальной разработки используй bind-mount `./www:/opt/www/` (на Windows — из ФС WSL2) или `docker cp`.

- Переноси файлы сайта в том (исключая `.git/`, `.dev-ssh/`, `DEV_SERVER*.md`, локальные кеши `bitrix/cache/`, `bitrix/managed_cache/`, `bitrix/stack_cache/`, `bitrix/tmp/` и локальные `bitrix/.settings.php` / `dbconn.php`).
- Выстави владельца `bitrix:bitrix` внутри контейнера:

```bash
docker compose exec --user=root php chown -R bitrix:bitrix /opt/www /opt/.bx_temp
```

- Не оставляй после установки `bitrix_server_test.php`, `bitrixsetup.php`, `restore.php` и временные дампы в `/opt/www`; если дампы, архивы, `.git/`, `.env` или приватные ключи уже есть в проекте — не удаляй их без согласования, а закрой доступ извне через Nginx (`rules/nginx-ssl-auth.md`) и сообщи пользователю.

## 2. База данных (`mysql`) и `.settings.php`

Внутри Docker-сети БД доступна по хосту `mysql` (порт `3306`). Создать БД и пользователя, импортировать дамп (через `stdin`, не кладя `.sql` в `/opt/www`):

```bash
docker compose exec -T mysql mysql -uroot -p"<MYSQL_ROOT_PASSWORD>" -e \
  "CREATE DATABASE IF NOT EXISTS bitrix CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER IF NOT EXISTS 'bitrix'@'%' IDENTIFIED BY '<DB_PASS>';
   GRANT ALL PRIVILEGES ON bitrix.* TO 'bitrix'@'%';
   FLUSH PRIVILEGES;"

# Обычный .sql (Linux / macOS / WSL / Git Bash):
docker compose exec -T mysql mysql -ubitrix -p"<DB_PASS>" bitrix < dump.sql
# В PowerShell на Windows:
# Get-Content -Raw dump.sql | docker compose exec -T mysql mysql -ubitrix -p"<DB_PASS>" bitrix
# Сжатый .sql.zst (при наличии zstd):
zstd -dc /tmp/dump.sql.zst | docker compose exec -T mysql mysql -ubitrix -p"<DB_PASS>" bitrix
rm -f /tmp/dump.sql.zst
```

В `/opt/www/bitrix/.settings.php` (и `/opt/www/bitrix/php_interface/dbconn.php`) укажи:
- `'host' => 'mysql'` (не `localhost` — в контейнере `php` локального сокета MySQL нет);
- `'exception_handling' => ['value' => ['debug' => false, ...]]`;
- обнови `b_lang` (`SERVER_NAME`, `DOMAINS`) и `b_option` (`main:server_name`) под актуальный домен сайта (без старого локального домена).

В `/opt/www/bitrix/php_interface/dbconn.php` добавь вынос временных файлов (том `bxtemp_data` уже примонтирован в `/opt/.bx_temp/`):

```php
define('BX_TEMPORARY_FILES_DIRECTORY', '/opt/.bx_temp');
```

## 3. Кеш в Redis (`redis:6379`, опционально)

Redis не обязателен для БУС: по умолчанию достаточно файлового кеша. Если контейнер `redis` включён в стек, он доступен внутри сети по имени `redis`, порт `6379` (`php-redis` и `igbinary` уже включены в `confs/php<XY>/etc/php/conf.d/`). См. также `bitrix-caching`:

```php
'cache' => [
    'value' => [
        'type' => 'redis',
        'redis' => [
            'host' => 'redis',
            'port' => 6379,
            // 'password' => '<REDIS_PASSWORD>', // если включён requirepass в confs/redis/redis.conf
        ],
        'serializer' => \Redis::SERIALIZER_IGBINARY,
        'sid' => 'bxdocker_dev',
    ],
    'readonly' => false,
],
```

Проверь, что кеш реально пишется в Redis:

```bash
docker compose exec redis redis-cli dbsize
# с паролем: docker compose exec redis redis-cli -a "<REDIS_PASSWORD>" dbsize
```

## 4. Агенты Битрикса в контейнере `cron`

Сервис `cron` работает на том же образе `bitrix24/php` с командой `crond -f -d 8` и раз в минуту запускает от пользователя `bitrix`:

```bash
php -f /opt/www/bitrix/modules/main/tools/cron_events.php
```

Чтобы полностью перевести агенты с хитов на `cron` (см. `bitrix-background-jobs`):
1. Установи опции в БД: `Option::set('main', 'agents_use_crontab', 'N')` и `Option::set('main', 'check_agents', 'N')`.
2. Добавь в `/opt/www/bitrix/php_interface/dbconn.php`:

```php
if (!(defined('CHK_EVENT') && CHK_EVENT === true)) {
    define('BX_CRONTAB_SUPPORT', true);
}
```

3. Проверь выполнение вручную и по логам контейнера:

```bash
docker compose exec --user=bitrix cron php -f /opt/www/bitrix/modules/main/tools/cron_events.php
docker compose logs --tail=30 cron
```

## 5. Почта, проверка системы и `deploy.sh`

- В образе `bitrix24/php` установлен `msmtp` (`/opt/msmtp/.msmtprc`, том `msmtp_data`). На dev-сервере без боевого SMTP можно логировать отправку через `custom_mail()` (в файл вне docroot, например `/opt/.bx_temp/mail.log`) или локальный Mailpit в Docker-сети, чтобы события `b_event` обрабатывались без ошибок.
- Проверь `docker compose logs --tail=50 php nginx` и `/bitrix/admin/site_checker.php` — не должно быть критических ошибок по правам, расширениям, БД и временному каталогу.
- Повторный деплой оформи скриптом (`deploy-docker.sh` для Linux/macOS/WSL/Git Bash или PowerShell-скрипт на Windows, без зашитых секретов): синхронизация `/local/`, `index.php`, `robots.txt` в том `/opt/www` → `chown -R bitrix:bitrix /opt/www/local` → прогон миграций проекта в контейнере `php` (если используются) → сброс кеша (и Redis, если подключён) → HTTP-проверка.
