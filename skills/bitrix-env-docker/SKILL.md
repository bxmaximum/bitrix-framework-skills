---
name: bitrix-env-docker
description: 'Развёртывание 1С-Битрикс в Docker на bitrix-tools/env-docker (Linux/macOS/Windows): docker-compose.yml, PHP, MySQL/Percona, Nginx, lego SSL, Basic Auth, Redis, cron. Для BitrixEnv 9 — bitrix-env.'
---

# Docker-окружение (`bitrix-tools/env-docker`)

Scope: Docker Engine + Compose (`bitrix-tools/env-docker`) · Verified: env-docker main (2026-12)

Открой нужный файл правил; пути относительны скиллу. Ядро и кеш: `bitrix-settings`, `bitrix-caching`, `bitrix-background-jobs`, при `sprint.migration` — `bitrix-sprint-migration`.

| Задача | Читать |
| --- | --- |
| Docker (Linux/macOS/Win WSL2), `docker-compose.yml`, `.env*`, PHP/БД | `rules/compose-and-stack.md` |
| Порты 80/443 или 8588/8589, Nginx, SSL (`lego`), Basic Auth, защита файлов | `rules/nginx-ssl-auth.md` |
| `/opt/www`, БД (`mysql`), Redis, `cron`, почта, деплой | `rules/site-deploy-ops.md` |

## Основные правила

- До старта спроси (если не указано): локально или сервер, версии PHP/БД (по умолчанию 8.2, Percona 8.0), нужны ли Redis, Postgres, Push, Memcached, Sphinx, Basic Auth.
- Используй `bitrix-tools/env-docker`, не собирай стек с нуля.
- До `up -d` замени `CHANGE_*_HERE` в `.env_mysql`, `.env_postgresql`, `.env_push` (и `.env_redis`/`redis.conf` при пароле Redis).
- При смене PHP обновляй образ и `./confs/php<XY>/etc/:/usr/local/etc/` в `php` и `cron`.
- На сервере переведи `nginx` на `80/443`, убери `80` у `lego`; локально оставь `8588/8589` без `lego`. `3306`, `6379`, `5432`, `9000` не публикуй.
- Windows: проект в WSL2 с LF (`core.autocrlf=input`); Mac `arm64`: при отсутствии `arm64`-образа — `platform: linux/amd64`.
- Хосты в Docker-сети: `mysql`, `redis`, `php:9000` (не `localhost`).
- Не клади дампы `.sql`, архивы, `.git/`, `.env` и ключи в `/opt/www`; если уже там — закрой через Nginx и напиши пользователю, что закрыл.

## Проверка

- [ ] Нужные контейнеры (`nginx`, `php`, БД, `cron`; `lego`, `redis` — если выбраны) `Up`, `nginx -t` без ошибок.
- [ ] На сервере открыты только `22`, `80`, `443` (`3306`, `6379`, `8588`, `8589` закрыты); локально сайт на `8588`/`8589`.
- [ ] На сервере HTTPS на `443` с доверенным Let's Encrypt, редирект HTTP → HTTPS и автопродление.
- [ ] При Basic Auth закрыты сайт и статика (`401`/`200`), `/.well-known/acme-challenge/` без пароля.
- [ ] `/opt/www` — `bitrix:bitrix`, агенты в `cron` (Redis — если включён), `BX_TEMPORARY_FILES_DIRECTORY` — `/opt/.bx_temp`.
