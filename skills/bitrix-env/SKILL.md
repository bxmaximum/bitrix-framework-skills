---
name: bitrix-env
description: 'BitrixEnv 9 на EL 9 (CentOS Stream / AlmaLinux / Rocky 9): bitrix-env-9.sh, пул, PHP, MySQL/Percona, Nginx, Let''s Encrypt, Basic Auth, Redis, cron. Для локальной Windows/macOS и Docker — bitrix-env-docker.'
---

# BitrixEnv 9 (CentOS Stream 9 / AlmaLinux 9 / Rocky Linux 9)

Scope: BitrixEnv 9 (EL 9, x86_64) · Verified: bitrix-env-9.sh (2026-12)

Открой нужный файл правил; пути относительны скиллу. Ядро и кеш: `bitrix-settings`, `bitrix-caching`, `bitrix-background-jobs`, при `sprint.migration` — `bitrix-sprint-migration`.

| Задача | Читать |
| --- | --- |
| `bitrix-env-9.sh`, SELinux, пул, версии PHP/MySQL, firewalld | `rules/install-and-pool.md` |
| Nginx BitrixEnv, Let's Encrypt, Basic Auth, `X-Robots-Tag`, защита | `rules/nginx-ssl-auth.md` |
| Деплой, права `bitrix:bitrix`, Redis, cron-агенты, почта, `deploy.sh` | `rules/site-deploy-ops.md` |

## Основные правила

- Для локальной машины (Windows/macOS) не ставь `bitrix-env-9.sh` в WSL2 — используй `bitrix-env-docker` или VMBitrix 9 в Hyper-V/VirtualBox/VMware.
- До старта уточни (если не указано): версии PHP/MySQL (по умолчанию 8.2, Percona 8.0; смена — `-m` и апгрейд PHP), нужны ли Redis, Push (`-P`), Basic Auth и др.
- Ставь через `bitrix-env-9.sh` от `root`, не собирай ручной LEMP/LAMP.
- Не правь конфиги, перезаписываемые `bvat`/пулом: выноси правки в `/etc/nginx/bx/site_settings/<site>/`, `/etc/mysql/conf.d/z_bx_custom.cnf`, `/etc/php.d/z_bx_custom.ini`.
- При Basic Auth оставь `location ^~ /.well-known/acme-challenge/` с `auth_basic off;`, иначе сломается Let's Encrypt.
- Не клади дампы `.sql`, архивы, `.git/`, `.env` и ключи в `/home/bitrix/www` и `/home/bitrix/ext_www/<site>`; если уже там — закрой через Nginx и напиши пользователю, что закрыл.
- Не меняй порт SSH и не удаляй `authorized_keys` без явной задачи.

## Проверка

- [ ] `nginx`, `httpd`, `mysqld`, `crond` (и `redis`, если подключён) активны и в автозагрузке, `nginx -t` без ошибок.
- [ ] HTTPS с доверенным сертификатом (полная цепочка), редирект HTTP → HTTPS и автопродление.
- [ ] При Basic Auth закрыты сайт и статика (`401`/`200`), `/.well-known/acme-challenge/` без пароля.
- [ ] Файрвол открывает наружу только `22`, `80`, `443`; БД и Redis не слушают публичный интерфейс.
- [ ] Права — `bitrix:bitrix`, агенты на cron (Redis — если включён); новых дампов и ключей в docroot нет, существующие закрыты в Nginx.
