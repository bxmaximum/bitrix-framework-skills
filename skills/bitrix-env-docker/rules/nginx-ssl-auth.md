# Порты 80/443, Nginx, Let's Encrypt (`lego`) и Basic Auth

## 1. Порты `nginx` и `lego`: локально vs публичный сервер

В штатном `docker-compose.yml` `nginx` публикует `"8588:80"` и `"8589:443"`, а `lego` — `"80:80"`.
- **Локально (macOS / Windows / dev-машина):** оставляй порты `8588`/`8589` (`http://127.0.0.1:8588/`) и не запускай `lego` — разделы 1–2 ниже нужны только для публичного сервера с доменом и Let's Encrypt.
- **Публичный сервер (prod, stage, dev) на стандартных `80`/`443`:**
1. У `nginx` замени `ports` на `"80:80"` и `"443:443"`.
2. У `lego` **убери** секцию `ports: ["80:80"]` (иначе порт `80` будет конфликтовать с `nginx`) и добавь общий том `www_data:/opt/www/` для прохождения HTTP-01 через `--http.webroot /opt/www` без остановки Nginx.

Пример `docker-compose.override.yml`:

```yaml
services:
  nginx:
    ports: !override
      - "80:80"
      - "443:443"
  lego:
    ports: !reset []
    volumes:
      - ssl_data:/ssl/
      - www_data:/opt/www/
```

## 2. Выпуск доверенного SSL-сертификата через `lego`

В контейнере `lego` бинарник расположен в `/lego`, том `ssl_data` смонтирован в `/ssl/` (он же доступен в `nginx` по `/ssl/`).

Выпуск доверенного сертификата на домен `<DOMAIN>` (prod, stage или dev) через webroot без простоя Nginx:

```bash
docker compose exec --user=bitrix php mkdir -p /opt/www/.well-known/acme-challenge
docker compose exec --user=bitrix lego /lego \
  --server="https://acme-v02.api.letsencrypt.org/directory" \
  --accept-tos \
  --email "<EMAIL>" \
  --path="/ssl/<DOMAIN>/" \
  --domains "<DOMAIN>" \
  --http \
  --http.webroot "/opt/www" \
  run
```

> Не используй `acme-staging-v02` в финале и не оставляй самоподписанные файлы из `/etc/nginx/certs/example.com/` — браузер и `curl` без `-k` не примут такой сертификат.

После выпуска пропиши пути в `confs/nginx/ssl/ssl.conf`:

```nginx
ssl_certificate /ssl/<DOMAIN>/certificates/<DOMAIN>.crt;
ssl_certificate_key /ssl/<DOMAIN>/certificates/<DOMAIN>.key;
ssl_trusted_certificate /ssl/<DOMAIN>/certificates/<DOMAIN>.issuer.crt;
ssl_dhparam /etc/nginx/certs/example.com/dhparam.pem;
```

Настрой автопродление на Linux-сервере (`/etc/cron.d/bxmax-docker-ssl`):

```cron
17 3 * * * root cd /opt/bitrix-docker && docker compose exec -T --user=bitrix lego /lego --server="https://acme-v02.api.letsencrypt.org/directory" --accept-tos --email "<EMAIL>" --path="/ssl/<DOMAIN>/" --domains "<DOMAIN>" --http --http.webroot "/opt/www" renew --days 30 && docker compose exec -T nginx nginx -s reload >/var/log/lego-renew.log 2>&1
```

## 3. Редирект HTTP → HTTPS, Basic Auth (для dev/stage) и защита файлов

Basic Auth и `X-Robots-Tag` включай только на закрытых dev/stage-стендах; на открытом сайте пропусти `.htpasswd`, `auth_basic` и `X-Robots-Tag`, оставив редирект, ACME и `block.conf`. Если Basic Auth нужен, создай `.htpasswd` внутри примонтированного каталога конфигов Nginx (`confs/nginx/.htpasswd_dev`, внутри контейнера `/etc/nginx/.htpasswd_dev`) с правами `640` (или `644` если UID `nginx` внутри Alpine отличается; файл вне `/opt/www` и недоступен по HTTP):

```bash
# Вариант 1 (кроссплатформенно — Linux/macOS/Windows через контейнер, без установки htpasswd):
docker run --rm httpd:alpine htpasswd -nbB "<USER>" "<PASS>" > ./confs/nginx/.htpasswd_dev
# Вариант 2 (на Linux-хосте: apache2-utils / httpd-tools):
htpasswd -bc ./confs/nginx/.htpasswd_dev "<USER>" "<PASS>"
chmod 644 ./confs/nginx/.htpasswd_dev
```

В `confs/nginx/conf.d/default.conf`:

1. **HTTP `server` (`listen 80;`):** пропиши `server_name <DOMAIN>;`, открой ACME и редиректь всё остальное на HTTPS:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name <DOMAIN>;

    location ^~ /.well-known/acme-challenge/ {
        auth_basic off;
        allow all;
        default_type "text/plain";
        root /opt/www;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

2. **HTTPS `server` (`listen 443 ssl;`):** пропиши `server_name <DOMAIN>;`. Для закрытого dev/stage-стенда добавь Basic Auth, `X-Robots-Tag` и исключение для ACME (на открытом сайте пропусти):

```nginx
add_header X-Robots-Tag "noindex, nofollow, noarchive" always;
auth_basic "Dev Preview";
auth_basic_user_file /etc/nginx/conf.d/../.htpasswd_dev;

location ^~ /.well-known/acme-challenge/ {
    auth_basic off;
    allow all;
    root /opt/www;
}
```

3. **Дополни `confs/nginx/inc/block.conf`:** штатный `block.conf` уже закрывает `/bitrix/.settings*.php` и `.git`/`.env`, но не закрывает `/local/.settings*.php`, дампы, архивы, приватные ключи и служебные `.md`. Добавь:

```nginx
location ~* ^/local/\.settings(_extra)?\.php$ {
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

Если дампы `.sql`, архивы, `.git/`, `.env` или приватные ключи уже лежат внутри `/opt/www`, не удаляй чужие файлы без согласования: закрой доступ к ним извне через `confs/nginx/inc/block.conf` (в том числе на сайтах без Basic Auth), проверь `404` снаружи и явно напиши пользователю, какие пути и расширения ты закрыл.

> Если включён `X-Robots-Tag`, проверь `confs/nginx/inc/static.conf`: директива `add_header` внутри `location` статики переопределяет `add_header X-Robots-Tag` уровня `server`; продублируй `X-Robots-Tag` или проверь `curl -I` на главной и в `/robots.txt` (`Disallow: /`).

Проверь синтаксис и перезагрузи контейнер:

```bash
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload
```
