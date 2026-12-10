# Деплой сайта на BitrixEnv 9: файлы, БД, Redis, cron и почта

## 1. Перенос проекта и права

Корень сайта `default` — `/home/bitrix/www` (для доп. сайта — `/home/bitrix/ext_www/<domain>`).

- Переноси файлы через `rsync` (на Windows запускай `rsync`/`deploy.sh` из WSL или Git Bash, либо переноси архивом через `scp`/`sftp`), исключая `.git/`, `.dev-ssh/`, `DEV_SERVER*.md`, локальный кэш `bitrix/cache/`, `bitrix/managed_cache/`, `bitrix/stack_cache/`, `bitrix/tmp/` и локальный `bitrix/.settings.php` / `bitrix/php_interface/dbconn.php`, чтобы не затереть серверные креды БД.
- После переноса обязательно выставь владельца `bitrix:bitrix` и безопасные права:

```bash
chown -R bitrix:bitrix /home/bitrix/www
find /home/bitrix/www -type d -exec chmod 755 {} +
find /home/bitrix/www -type f -exec chmod 644 {} +
chmod 600 /home/bitrix/www/bitrix/.settings.php /home/bitrix/www/bitrix/php_interface/dbconn.php
```

- Импортируй дамп БД (или разверни чистую БД ядра и примени миграции проекта и установку модулей, если они используются). Удали временный `.sql`/архив из `/tmp` сразу после импорта — **никогда не клади дамп в `/home/bitrix/www`**.
- Проверь `b_lang` (`SERVER_NAME`, `DOMAINS`) и `b_option` (`main:server_name`) — в базе не должно оставаться старого локального домена.
- В `/home/bitrix/www/bitrix/.settings.php` проверь `connections.default` (хост `localhost`, верные `database`/`login`/`password`), `exception_handling.debug => false` и `composer.config_path` (если `composer.json` используется на сервере).

## 2. Подключение Redis-кеша (опционально)

Redis не обязателен для БУС: по умолчанию достаточно файлового кеша. Подключай Redis, если нужно ускорить кеширование или этого требует проект. BitrixEnv 9 ставит Redis локально (`127.0.0.1:6379` или Unix-сокет `/var/run/redis/redis.sock`; проверь `/etc/redis/redis.conf`), расширения `php-pecl-redis6` и `php-pecl-igbinary` уже входят в стек.

Проверь сервис:

```bash
systemctl enable --now redis
redis-cli ping   # PONG
```

Добавь секцию `cache` в `/home/bitrix/www/bitrix/.settings.php` (или `/home/bitrix/www/local/.settings_extra.php`, см. `bitrix-settings` и `bitrix-caching`):

```php
'cache' => [
    'value' => [
        'type' => 'redis',
        'redis' => [
            'host' => '127.0.0.1',
            'port' => 6379,
        ],
        'serializer' => \Redis::SERIALIZER_IGBINARY,
        'sid' => 'bxenv_dev',
    ],
    'readonly' => false,
],
```

После включения очисти файловый кэш, открой сайт и убедись, что ключи появились в Redis (`redis-cli dbsize` > 0).

## 3. Перевод агентов Битрикса на cron

Подробные правила ядра — в `bitrix-background-jobs`. На BitrixEnv 9 настрой полный перенос агентов на cron:

1. Отключи выполнение агентов на хитах в БД:

```php
\Bitrix\Main\Config\Option::set('main', 'agents_use_crontab', 'N');
\Bitrix\Main\Config\Option::set('main', 'check_agents', 'N');
```

2. В `/home/bitrix/www/bitrix/php_interface/dbconn.php` добавь:

```php
if (!(defined('CHK_EVENT') && CHK_EVENT === true)) {
    define('BX_CRONTAB_SUPPORT', true);
}
```

3. Создай `/home/bitrix/www/bitrix/php_interface/cron_events.php` (с `CHK_EVENT`, `CAgent::CheckAgents()`, `CEvent::CheckEvents()` — см. `bitrix-background-jobs`) и файл `/etc/cron.d/bxmax-bitrix`:

```cron
* * * * * bitrix /usr/bin/php -f /home/bitrix/www/bitrix/php_interface/cron_events.php >/dev/null 2>&1
```

Проверь запуск вручную от пользователя `bitrix` (`su -s /bin/bash bitrix -c '/usr/bin/php -f /home/bitrix/www/bitrix/php_interface/cron_events.php'`) — без fatal errors и предупреждений.

## 4. Почта на dev-сервере и проверка системы

- На dev-сервере письма не должны падать с 500 и не должны спамить случайные внешние адреса. Проверь отправку `msmtp` (`/home/bitrix/.msmtprc`) или настрой локальный перехват (например, запись в лог/локальный maildir или Mailpit на `127.0.0.1`), чтобы `CEvent::CheckEvents()` завершался корректно, а события в `b_event` фиксировались и контролировались.
- Проверь ключевые пункты «Проверки системы» (`/bitrix/admin/site_checker.php` или CLI-проверкой):
  - версия PHP и расширения (`mysqli`, `mbstring`, `gd`, `xml`, `opcache`; `redis` — если используется), `mbstring.func_overload` отсутствует, `short_open_tag = On` (если требуется ядром) / `default_charset = UTF-8`;
  - кодировка БД и таблиц `utf8mb4` / `utf8mb3` согласована с сайтом;
  - права на запись в `upload/`, `bitrix/cache/`, `bitrix/managed_cache/`, `bitrix/tmp/` для пользователя `bitrix`;
  - отсутствие ошибок в `/var/log/nginx/*error*.log` и `/var/log/httpd/error_log`.

## 5. Воспроизводимый `deploy.sh`

Вынеси повторный деплой в скрипт `deploy.sh` в корне проекта:
- никаких зашитых паролей, токенов и приватных ключей в коде скрипта — читай `SSH_HOST`, `SSH_USER`, `SSH_KEY`, `REMOTE_DIR` из переменных окружения;
- шаги скрипта: `rsync` файлов `/local/`, шаблонов, `index.php`, `robots.txt` → выставление прав `bitrix:bitrix` → миграции проекта (если используются: `sprint.migration`, другой пакет или свои скрипты) → сброс управляемого кеша (и Redis, если подключён) → проверка HTTP-статуса после выкладки.
