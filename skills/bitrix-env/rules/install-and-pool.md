# Установка BitrixEnv 9, пул, версии PHP/MySQL и файрвол

Поддерживаемые ОС (`x86_64`): CentOS Stream 9, AlmaLinux 9, Rocky Linux 9, Oracle Linux 9 (выделенный Linux-сервер или ВМ). Установка выполняется от `root`.

> **Локально на Windows / macOS:** не ставь `bitrix-env-9.sh` внутрь WSL2 (нет официальной поддержки, конфликты `systemd`, `firewalld`, SELinux, `bvat` и `mysqld`). Для локальной разработки на Windows/macOS переходи на `bitrix-env-docker` (`bitrix-tools/env-docker` поверх Docker/WSL2), либо — если нужен именно BitrixEnv 9 локально на Windows — используй готовый образ **VMBitrix 9** в Hyper-V / VirtualBox / VMware.

> Перед стартом работ, если пользователь не задал состав стека явно, уточни одним вопросом: нужные версии **PHP** (по умолчанию ставится `8.2`, доступно обновление до более свежей ветки, например `8.3`/`8.4`) и **MySQL / Percona Server** (`8.0` по умолчанию или `8.4` через `-m 8.4`), а также нужны ли **Redis** (для БУС необязателен), **Push-сервер** (`-P`, нужен для Битрикс24), **Basic Auth / запрет индексации** (dev/stage), почта и доп. сайты. Не выбирай версии и сервисы наугад.

## 1. SELinux и перезагрузка

`bitrix-env-9.sh` требует отключённый SELinux. Если `sestatus` возвращает `enabled`, скрипт изменит `/etc/selinux/config` на `SELINUX=disabled` и завершится с просьбой перезагрузить сервер.

Чтобы не ловить интерактивный запрос в неинтерактивной сессии, отключи SELinux и перезагрузи ВМ заранее:

```bash
if command -v sestatus >/dev/null && ! sestatus | grep -q 'SELinux status:.*disabled'; then
  sed -i 's/^SELINUX=\(enforcing\|permissive\)/SELINUX=disabled/' /etc/selinux/config
  reboot
fi
```

После перезагрузки дождись подъёма SSH и проверь `sestatus` (`disabled`).

## 2. Штатная установка `bitrix-env-9.sh`

Официальный скрипт ставит EPEL, Remi, CRB, Percona Server, Redis, Nginx (`bx-nginx`), Apache (`httpd`), PHP, Ansible-коллекции и конфигурирует `firewalld` (отключает `cockpit` и порт `9090`).

```bash
curl -fsSLO https://repo.bitrix24.tech/dnf/bitrix-env-9.sh
chmod +x bitrix-env-9.sh

# Тихая установка с созданием пула (укажи выбранную ветку Percona через -m: 8.0 или 8.4)
./bitrix-env-9.sh -s -p -H server1 -m <8.0|8.4> -M '<STRONG_MYSQL_ROOT_PASSWORD>'
```

Ключи `bitrix-env-9.sh`:

| Ключ | Назначение |
| --- | --- |
| `-s` | тихий режим (без интерактивных вопросов) |
| `-p` | создать management pool сразу после установки пакета |
| `-H <name>` | имя хоста в пуле (например `server1`) |
| `-m 8.0\|8.4` | версия Percona Server (по умолчанию `8.0`; укажи ветку, выбранную для проекта) |
| `-M <pass>` | пароль `root` для MySQL (сохраняется в `/root/.my.cnf`) |
| `-P` | запустить Push-сервер (требует `-p`; для обычного сайта без Битрикс24 не нужен) |
| `-t` | тестовый репозиторий `dnf-testing` (для прода и обычного dev не используй) |

> Опасно: `./bitrix-env-9.sh clean` полностью удаляет окружение, БД, конфиги и `/home/bitrix/www`. Не запускай на сервере с данными.

Логи установки пишутся в `/tmp/bitrix-env-*.log`. После завершения проверь состояние пула и фоновых задач Ansible:

```bash
/opt/webdir/bin/pool_manager.sh --list
ls -la /opt/webdir/temp/
```

Если нужен дополнительный сайт (кроме `default` в `/home/bitrix/www`), создай его через `/root/menu.sh` (`6. Manage sites in the pool` → `1. Create a site`) или через пул-скрипты `/opt/webdir/bin/`, чтобы окружение само сгенерировало БД, Apache и Nginx-конфиги. Для одного сайта достаточно штатного `default` (`/home/bitrix/www`).

## 3. Смена версии PHP (если нужна не дефолтная)

По умолчанию `bitrix-env-9.sh` активирует модуль `php:remi-8.2` и удаляет `php-fpm` (веб работает через связку `bx-nginx` → `httpd` `mod_php` на `127.0.0.1:8887`/`8888`). Если проекту нужна другая версия (например `8.3` или `8.4`), переключи PHP сразу после установки пула:

- **Штатный способ:** `/root/menu.sh` → `1. Manage servers in the pool` → `8. Update PHP and MySQL` → выбрать хост → `Upgrade PHP` → нужная версия (`<X.Y>`).
- **Неинтерактивный способ (CLI через Remi, сохраняя набор пакетов BitrixEnv):**

```bash
dnf module reset php -y
dnf module enable php:remi-<X.Y> -y   # например php:remi-8.4
dnf clean metadata
dnf upgrade -y 'php*'
# Проверь, что php-fpm не перехватывает mod_php
systemctl disable --now php-fpm 2>/dev/null || true
systemctl restart httpd nginx
php -v
```

После обновления проверь, что `php -m` содержит `mysqli`, `mbstring`, `gd`, `xml`, `curl`, `zip`, `Zend OPcache`, `igbinary` (и `redis`, если используется), а Apache действительно отдаёт выбранную версию PHP (не забудь перезапустить `httpd`).

## 4. Автонастройка `bvat` и кастомные конфиги

Служба `bvat` (Bitrix Virtual Appliance Tuner) подстраивает лимиты MySQL/Apache/PHP под RAM сервера и может перезаписывать штатные файлы.

- Переопределения PHP клади в `/etc/php.d/z_bx_custom.ini` (например `date.timezone`, `memory_limit`, `max_input_vars`, `opcache.*`).
- Переопределения MySQL — в `/etc/mysql/conf.d/z_bx_custom.cnf` (например `innodb_strict_mode = OFF` при необходимости).
- Проверь `systemctl is-enabled nginx httpd mysqld crond` (и `redis`, если используется) — нужные службы должны подниматься после перезагрузки ВМ.

## 5. Файрвол и сетевые порты

Скрипт включает `firewalld`. Проверь, что наружу открыты только `ssh` (`22`), `http` (`80`), `https` (`443`), а внутренние сервисы слушают только `127.0.0.1`:

```bash
firewall-cmd --list-all
ss -tulpn | grep -E ':(22|80|443|3306|6379|8887|8888|8890|9090)\b'
```

Если открыты лишние сервисы (`cockpit`, `dhcpv6-client` не критичен, но `3306`/`6379`/`8888`/`9090` быть не должно), закрой их через `firewall-cmd --permanent --remove-port=... && firewall-cmd --reload`.
