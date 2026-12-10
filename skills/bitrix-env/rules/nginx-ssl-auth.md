# Nginx, HTTPS (Let's Encrypt) и Basic Auth в BitrixEnv 9

## 1. Структура конфигов Nginx в BitrixEnv

- `/etc/nginx/bx/site_avaliable/` — шаблоны сайтов (именно `site_avaliable` с исторической опечаткой):
  - для `default`: `s1.conf` (HTTP) и `ssl.s1.conf` (HTTPS);
  - для доп. сайтов: `bx_ext_<site>.conf` и `bx_ext_ssl_<site>.conf`.
- `/etc/nginx/bx/site_enabled/` — симлинки на активные конфиги.
- `/etc/nginx/bx/site_settings/default/` (или `/etc/nginx/bx/site_settings/<site>/`) — **кастомные include-файлы**, которые подключаются внутри `server {}` и переживают перегенерацию пула.
- `/etc/nginx/bx/conf/ssl.conf` — общие параметры TLS (и пути к сертификату по умолчанию).

Внутри `s1.conf` / `ssl.s1.conf` подключён `include bx/site_settings/default/*.conf;`. Кастомные правила безопасности, заголовки и Basic Auth размещай именно там (либо в отдельном `site_settings`), а не переписывай весь `nginx.conf`.

## 2. Выпуск доверенного SSL (Let's Encrypt)

Для любого сайта (prod, stage, dev) с настроенным доменом выпускай доверенный сертификат (не самоподписанный и не Let's Encrypt Staging).

### Способ A: встроенный механизм BitrixEnv (`dehydrated`)

Через `/root/menu.sh` → `8. Manage pool web servers` → `3. Configure certificates` → `1. Configure "Let's encrypt" certificate`:
- укажи сайт (`default` или имя сайта), DNS-имя (`<domain>`), валидный e-mail;
- BitrixEnv запускает Ansible-задачу, выпускает сертификат через `/home/bitrix/dehydrated/dehydrated`, прописывает пути в конфиг SSL и добавляет задачу продления в cron;
- диагностика: `/home/bitrix/dehydrated_update.log` и `/opt/webdir/temp/`.

### Способ B: `certbot` (удобно в неинтерактивной сессии)

Если интерактивное меню неудобно или `dehydrated` не принял параметры, поставь `certbot` из EPEL и выпусти сертификат через `--webroot`, не ломая структуру Nginx BitrixEnv:

```bash
dnf install -y certbot
mkdir -p /home/bitrix/www/.well-known/acme-challenge
chown -R bitrix:bitrix /home/bitrix/www/.well-known

certbot certonly --webroot \
  -w /home/bitrix/www \
  -d "<DOMAIN>" \
  --email "<EMAIL>" \
  --agree-tos --non-interactive \
  --deploy-hook "systemctl reload nginx"
```

Подключи `fullchain.pem` и `privkey.pem` в HTTPS-конфиге сайта (`ssl.s1.conf` или `bx_ext_ssl_<site>.conf`), пропиши `server_name <DOMAIN>;` и включи таймер продления:

```bash
systemctl enable --now certbot-renew.timer
certbot renew --dry-run
```

> Важно: учитывай лимит Let's Encrypt — не более 5 дубликатов сертификата на один FQDN за 7 дней; при частых переустановках сохраняй выданные сертификаты или используй отдельный поддомен.

## 3. Редирект HTTP → HTTPS без поломки ACME

В HTTP-блоке (`listen 80;`) обязательно пропусти ACME challenge до редиректа:

```nginx
location ^~ /.well-known/acme-challenge/ {
    auth_basic off;
    allow all;
    default_type "text/plain";
    root /home/bitrix/www;
}

location / {
    return 301 https://$host$request_uri;
}
```

## 4. Basic Auth (для dev/stage), `X-Robots-Tag` и защита файлов

Basic Auth и `X-Robots-Tag` включай только на закрытых dev/stage-стендах; на открытом сайте оставь только `location`-блокировки служебных файлов. Если Basic Auth нужен, создай файл паролей вне docroot и закрой права:

```bash
htpasswd -bc /etc/nginx/bx/.htpasswd_dev "<USER>" "<PASS>"
chown root:bitrix /etc/nginx/bx/.htpasswd_dev
chmod 640 /etc/nginx/bx/.htpasswd_dev
```

Добавь кастомный конфиг `/etc/nginx/bx/site_settings/default/90-dev-access.conf`:

```nginx
# Закрыть dev-стенд от индексации
add_header X-Robots-Tag "noindex, nofollow, noarchive" always;

# Basic Auth для всего сайта, включая статику (CSS/JS/images/upload)
auth_basic "Dev Preview";
auth_basic_user_file /etc/nginx/bx/.htpasswd_dev;

# Разрешить продление Let's Encrypt без авторизации
location ^~ /.well-known/acme-challenge/ {
    auth_basic off;
    allow all;
    root /home/bitrix/www;
}

# Закрыть служебные файлы, дампы, архивы и приватные ключи
location ~* /\.(git|env|htaccess|htpasswd) {
    deny all;
    return 404;
}

location ~* \.(sql|gz|bz2|zst|zip|tar|tgz|7z|bak|swp|log|key|pem|p12|pfx)$ {
    deny all;
    return 404;
}

location ~* /(id_rsa|id_ed25519)(\.pub)?$ {
    deny all;
    return 404;
}

location ~* ^/(TASK|SOLUTION|DEV_SERVER|DEV_SERVERS|README)\.md$ {
    deny all;
    return 404;
}
```

Если дампы `.sql`, архивы, `.git/`, `.env` или приватные ключи уже лежат внутри `/home/bitrix/www` или `/home/bitrix/ext_www/<site>`, не удаляй чужие файлы без согласования: закрой доступ к ним извне через `location` в `/etc/nginx/bx/site_settings/<site>/` (в том числе на сайтах без Basic Auth), проверь `404` снаружи и явно сообщи пользователю, какие пути и расширения ты закрыл.

> Примечание: директива `add_header` внутри вложенных `location` в Nginx переопределяет заголовки уровня `server`. Проверь, что `X-Robots-Tag` реально возвращается в `curl -I` на главной, и продублируй закрытие в `/home/bitrix/www/robots.txt` (`User-agent: *` / `Disallow: /`).

После правок проверь конфиг и перезагрузи Nginx:

```bash
nginx -t && systemctl reload nginx
```

## 5. Быстрая верификация снаружи

Команды ниже работают в bash/zsh (Linux, macOS, WSL, Git Bash); в PowerShell на Windows вызывай `curl.exe` (вместо алиаса `curl`) и `Select-String` (вместо `grep`), либо выполняй проверки по SSH на сервере:

```bash
# HTTP редиректит на HTTPS
curl -sI "http://<DOMAIN>/" | head -n 5
# Если включён Basic Auth: без кредов — 401 (включая статику!)
curl -s -o /dev/null -w '%{http_code}\n' "https://<DOMAIN>/"
curl -s -o /dev/null -w '%{http_code}\n' "https://<DOMAIN>/robots.txt"
# ACME доступен без Basic Auth (не 401!)
curl -s -o /dev/null -w '%{http_code}\n' "http://<DOMAIN>/.well-known/acme-challenge/ping"
# С кредами (или без -u на открытом сайте) — 200 и валидный TLS без -k
curl -fsSI -u "<USER>:<PASS>" "https://<DOMAIN>/" | grep -iE '^(HTTP/|x-robots-tag)'
```
