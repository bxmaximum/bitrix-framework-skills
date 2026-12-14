# Bitrix Framework Skills: скиллы для ИИ-агентов на 1С-Битрикс D7 и Битрикс24

Скиллы для Claude Code, Codex, Antigravity и Cursor (теперь Grok Build) помогают писать и проверять код на 1С-Битрикс D7. В наборе 53 скилла по ORM, контроллерам, кешу, инфоблокам, «Ретуши», интернет-магазину, Битрикс24 и серверному окружению (BitrixEnv 9 и Docker). Ставится как скиллы через `npx skills` или как плагин.

## Зачем: нейросеть пишет на Битриксе по-старому

Без подсказок нейросеть пишет для Битрикса старым API: `CIBlockElement::GetList`, `$DB->Query` со склейкой SQL, глобальные `$USER` и `$APPLICATION`, код вне `/local/`. Такой код работает, но его трудно поддерживать, а безопасность и кеш остаются на совести разработчика. Скиллы дают агенту канон D7: ORM, контроллеры, сервисы через DI, проверки CSRF и прав, тегированный кеш. Агент открывает нужный скилл сам, когда задача его касается.

Это не официальная документация Битрикса, а правила, как писать код в `/local/`. Документация по продукту — на [docs.1c-bitrix.ru](https://docs.1c-bitrix.ru/) («1С-Битрикс: Управление сайтом») и [apidocs.bitrix24.ru](https://apidocs.bitrix24.ru/) (REST Битрикс24).

## Установка в Claude Code, Codex, Antigravity и Cursor (Grok Build)

### Через `npx skills` (в проект)

```bash
npx skills add bxmaximum/bitrix-framework-skills --skill '*'
```

Запустите в корне проекта. CLI [skills](https://www.npmjs.com/package/skills) спросит, в какие агенты ставить. Скиллы попадут в `.agents/skills/` (для Claude Code — ещё и в `.claude/skills/`).

### Как плагин

Репозиторий упакован как плагин для Codex (`.codex-plugin/` + `.agents/plugins/marketplace.json`), Claude Code (`.claude-plugin/`), Antigravity (`.antigravity-plugin/`) и Cursor / Grok Build (`.cursor-plugin/`). В корне также лежит общий манифест [Agent Plugins 1.0](https://agent-plugins.org/) (`plugin.json`). Плагин подключает все 53 скилла без глобальных правил, поэтому не мешает в проектах не на Битриксе.

**Claude Code** (внутри сессии, Claude Code 2.1.275+):

```txt
/plugin install bitrix-framework-skills --marketplace bxmaximum/bitrix-framework-skills
```

Или через CLI в два шага:

```bash
claude plugin marketplace add bxmaximum/bitrix-framework-skills
claude plugin install bitrix-framework-skills@bitrix-framework-skills
```

**Codex:**

```bash
codex plugin marketplace add bxmaximum/bitrix-framework-skills
codex plugin add bitrix-framework-skills@bitrix-framework-skills
```

**Antigravity:**

```bash
agy plugin install https://github.com/bxmaximum/bitrix-framework-skills
```

Без `agy` можно склонировать репозиторий в `~/.gemini/config/plugins/bitrix-framework-skills` (глобально) или в `.agents/plugins/bitrix-framework-skills` (для одного проекта).

**Cursor (Grok Build):**

```bash
agent plugin marketplace add https://github.com/bxmaximum/bitrix-framework-skills
```

После этого установите `bitrix-framework-skills` через `/plugin` в CLI или в Settings → Plugins редактора. Локальный вариант: склонировать репозиторий в `~/.cursor/plugins/local/bitrix-framework-skills` и перезагрузить окно.

### Другие способы

Без вопросов, сразу в нужные агенты (Codex, Antigravity, Cursor (Grok Build) и другие читают общую папку `.agents/skills/`):

```bash
npx skills add bxmaximum/bitrix-framework-skills --skill '*' -a claude-code cursor -y
```

Попросить агента:

```txt
Добавь в проект скиллы из репозитория https://github.com/bxmaximum/bitrix-framework-skills
```

Только нужные скиллы или список без установки:

```bash
npx skills add bxmaximum/bitrix-framework-skills --skill bitrix-framework bitrix-orm bitrix-controllers
npx skills add bxmaximum/bitrix-framework-skills --list   # список без установки
```

При выборочной установке PHP-скиллов добавляйте `bitrix-framework`. Он содержит общие правила и политику версий. Для лендинга или интеграции вёрстки в БУС добавьте `bitrix-cms-basics`, для конструктора Сайты24 — `bitrix-landing`. Клиентский облачный REST можно установить отдельно как `bitrix24-rest-api`.

Обновление:

```bash
npx skills update
```

Флаг `--all` не советуем: это `--skill '*' --agent '*' -y`, скиллы ставятся сразу во все ~60 поддерживаемых агентов, и в проекте появляются десятки папок вроде `.windsurf/`, `.roo/`.

### AGENTS.md

Общие правила — `/local/`, D7, границы DI, безопасность, политика версий — лежат в скилле `bitrix-framework`. При установке всего набора он включён; при выборочной установке его нужно указать. Профильные PHP-скиллы просят прочитать канон один раз перед кодом, поэтому отдельный системный промпт не обязателен.

[AGENTS.md](AGENTS.md) — короткая инструкция: язык ответов, порядок работы и индекс скиллов. Индекс нужен агентам, которые не показывают модели список установленных скиллов. Файл можно скопировать в корень проекта (его читают Codex, Antigravity и Cursor (Grok Build)) или подключить как rule. Claude Code читает `CLAUDE.md`, поэтому рядом положите `CLAUDE.md` с одной строкой `@AGENTS.md`, как [в этом репозитории](CLAUDE.md).

### Другие агенты

Скиллы работают в любом агенте, который видит `name`/`description` и умеет открыть `SKILL.md` и файлы `rules/`. Весь набор читать не нужно: обычно хватает канона, одного профильного скилла и одной-двух тем. Если агент не выбрал скилл сам, укажите его имя в запросе.

## Пример: выборка из инфоблока без скиллов и со скиллами

Задача: 10 активных новостей автора «Иван Петров».

Без скиллов агент часто пишет так:

```php
CModule::IncludeModule('iblock');

$res = CIBlockElement::GetList(
    ['SORT' => 'ASC'],
    ['IBLOCK_ID' => 5, 'ACTIVE' => 'Y', 'PROPERTY_AUTHOR' => 'Иван Петров'],
    false,
    ['nTopCount' => 10],
    ['ID', 'NAME', 'PREVIEW_TEXT', 'PROPERTY_AUTHOR']
);
while ($row = $res->GetNext()) {
    $items[] = $row;
}
```

Это работает, но ID инфоблока зашит в код и на другом стенде будет другим. Свойства идут через `PROPERTY_*`, результат — массивы без типов.

Со скиллом `bitrix-iblocks` агент берёт ORM D7:

```php
use Bitrix\Iblock\Elements\ElementNewsTable;
use Bitrix\Main\Loader;

Loader::includeModule('iblock');

$news = ElementNewsTable::query()
    ->setSelect(['ID', 'NAME', 'PREVIEW_TEXT', 'AUTHOR'])
    ->where('ACTIVE', 'Y')
    ->where('AUTHOR.VALUE', 'Иван Петров')
    ->setOrder(['SORT' => 'ASC'])
    ->setLimit(10)
    ->setCacheTtl(3600)
    ->cacheJoins(true)
    ->fetchCollection();
```

- Класс `ElementNewsTable` ядро создаёт само для инфоблока с `API_CODE = News`. Инфоблок находится по коду, без ID.
- Свойство `AUTHOR` — поле ORM: его можно выбрать и отфильтровать (`AUTHOR.VALUE`).
- Кеш запроса включён вместе с JOIN свойств.
- Результат — коллекция объектов: `$item->getName()`, `$item->getAuthor()?->getValue()`.

Скилл заодно предупреждает: ORM не проверяет права на инфоблок и даты активности, это нужно сделать отдельно. Пример взят из `skills/bitrix-iblocks/rules/`. Оба фрагмента проходят `php -l` и `tools/verify-skills.php` на main 26.800.0.

## Каталог скиллов

У каждого скилла вход `skills/<name>/SKILL.md`. В больших скиллах подробности лежат в `rules/*.md`, агент открывает нужные темы по задаче.

| Область | Skill |
| --- | --- |
| Каноны, версии, DI, безопасность — начать отсюда | `bitrix-framework` |
| Структура проекта, Loader, `/local` | `bitrix-project-structure` |
| Секции `.settings.php` ядра | `bitrix-settings` |
| Создание модулей, install/uninstall | `bitrix-modules` |
| CLI, `make:*`, cron, команды | `bitrix-console-commands` |
| Контроллеры, actions, фильтры | `bitrix-controllers` |
| Роутинг, генерация URL | `bitrix-routing` |
| Application, Context, Request/Response | `bitrix-request-response` |
| Валидация, DTO на атрибутах | `bitrix-validation` |
| CSRF, XSS, SQL-инъекции, SSRF, права, JWT | `bitrix-security` |
| Сессии, separated mode | `bitrix-sessions` |
| ServiceLocator, DI | `bitrix-service-locator` |
| Result, Error, ErrorCollection | `bitrix-result-and-errors` |
| События (D7 и legacy) | `bitrix-events` |
| Агенты, background jobs, Messenger | `bitrix-background-jobs` |
| PSR-3 logging | `bitrix-logger` |
| ORM: сущности, запросы, связи, объекты | `bitrix-orm` |
| SQL, транзакции, SqlHelper | `bitrix-database` |
| PostgreSQL: подключение, переход с MySQL | `bitrix-postgresql` |
| Кеш: Data\Cache, тегированный, кеш ORM и компонентов | `bitrix-caching` |
| Настройки модулей, фича-флаги, хранилище с TTL | `bitrix-storage` |
| Миграции БД/схемы ([sprint.migration](https://marketplace.1c-bitrix.ru/solutions/sprint.migration/)) | `bitrix-sprint-migration` |
| Date/DateTime, часовые пояса | `bitrix-datetime` |
| Локализация, Loc | `bitrix-localization` |
| HttpClient, SSRF, GeoIP | `bitrix-http-client` |
| Почтовые события, SMTP | `bitrix-mail` |
| Файлы, `CFile`, загрузка | `bitrix-files` |
| Производительность, композит, реплики | `bitrix-performance` |
| Компоненты, шаблоны, SEF | `bitrix-components` |
| JS/CSS extensions | `bitrix-extensions` |
| UI kit (popup, sidepanel, grid, формы) | `bitrix-ui` |
| BitrixVue 3 | `bitrix-vue` |
| Pull-сервер, real-time | `bitrix-pull` |
| Сайты БУС, лендинги, интеграция вёрстки, шаблоны сайта, меню, пагинация, пользовательские поля | `bitrix-cms-basics` |
| Инфоблоки, свойства, SEO-шаблоны | `bitrix-iblocks` |
| Highload-блоки | `bitrix-highloadblock` |
| Конструктор Сайты24 и API модуля `landing` | `bitrix-landing` |
| «Ретушь» (VisualEditor), адаптер HTML и конфликт сохранения | `bitrix-visualeditor` |
| sitemap.xml, robots.txt, вебмастера | `bitrix-seo` |
| Модуль поиска, индексация | `bitrix-search` |
| Генератор документов | `bitrix-documentgenerator` |
| Торговый каталог, цены, SKU | `bitrix-catalog` |
| Интернет-магазин, заказы, оплата | `bitrix-sale` |
| Бизнес-процессы | `bitrix-bizproc` |
| Свои REST-методы модуля, REST 3.0 | `bitrix-rest` |
| Сервер BitrixEnv 9 (CentOS Stream 9 / AlmaLinux / Rocky 9, Nginx, SSL, Basic Auth, Redis, cron) | `bitrix-env` |
| Официальный Docker (`bitrix-tools/env-docker`, Compose, lego SSL, Redis, cron) | `bitrix-env-docker` |

Битрикс24:

| Область | Skill |
| --- | --- |
| REST API снаружи: вебхуки, OAuth, batch, лимиты, события, REST 3.0 | `bitrix24-rest-api` |
| Официальный MCP документации, Vibecode | `bitrix24-ai-tools` |
| CRM в коробке: Factory, Item, смарт-процессы, права, события | `bitrix24-crm` |
| Задачи в коробке | `bitrix24-tasks` |
| Чаты, уведомления, боты в коробке | `bitrix24-im` |
| Кастомизация портала: страницы, меню, структура, диск | `bitrix24-portal` |

## MCP для Битрикс24: документация REST в агенте

Для работы с REST Битрикс24 подключите официальный MCP-сервер документации: он ищет методы, поля и события в актуальной документации REST. Доступа к данным портала у него нет, авторизация не нужна.

```bash
claude mcp add --transport http b24-dev-mcp https://mcp-dev.bitrix24.com/mcp
```

Настройка для Codex, Antigravity, Cursor (Grok Build) и других клиентов — в скилле `bitrix24-ai-tools`.

## Как проверяются скиллы

Декабрьский срез проверен на БУС и коробке Битрикс24 с **main 26.1100.0**. Версии модулей указаны в `Verified` соответствующих скиллов. [`tools/verify-skills.php`](tools/verify-skills.php) проверяет синтаксис PHP-примеров и сверяет классы, методы, константы и именованные аргументы с исходниками. Поведение проверяем отдельно по коду и сценариям.

Базовые паттерны рассчитаны на **main 23.0+**. Всё, что новее, помечено `Since` с вариантом для старого ядра.

## Какая нейросеть лучше пишет код на 1С-Битрикс

[Bitrix AI Challenge](https://bxmax.ru/bitrix-ai/challenge) — бенчмарк BXMax. Связки «приложение + модель + скиллы» (Claude Code, Codex, Antigravity, Cursor (Grok Build) и другие) делают один и тот же реальный заказ веб-студии на живом стенде 1С-Битрикс: лендинг с онлайн-записью, инфоблоками и модулем записи. Результат оценивают модель-ревьювер и автор по одной рубрике.

Все участники получают на стенде одни и те же скиллы из этого репозитория, коммит записан в `run.yaml` каждого прогона: с октября 2026 — релиз 2026-10.

Вклад скиллов отдельно не измеряется: бенчмарк оценивает связку целиком. Методология и код прогонов — в [bxmaximum/bitrix_ai_challenge](https://github.com/bxmaximum/bitrix_ai_challenge).

## Обновления и участие

Раз в месяц сверяем изменения в документации, обновления ядра, практику BXMax и issue сообщества. Список изменений ведём в [CHANGELOG.md](CHANGELOG.md). Формат скиллов и порядок проверки описаны в [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
php tools/verify-skills.php --kernel=/path/to/bitrix/modules \
    --kernel=/path/to/site/bitrix/modules/sprint.migration
php tools/verify-skills.php --files-only
```

Модуль `sprint.migration` не входит в коробку Битрикс24, поэтому его каталог передаётся вторым `--kernel`. Без него примеры `bitrix-sprint-migration` дают предупреждения о ненайденных классах.

`--files-only` проверяет структуру, ссылки и PHP-синтаксис без ядра. Он не подтверждает существование API и не заменяет полный прогон.

## Связанные проекты

- [bxmaximum/bitrix_ai_challenge](https://github.com/bxmaximum/bitrix_ai_challenge) — исследование AI-моделей на Bitrix; публикации на [bxmax.ru/bitrix-ai](https://bxmax.ru/bitrix-ai).
- [bitrix-tools/best-practice](https://github.com/bitrix-tools/best-practice) — operational best practices от команды Bitrix Tools.

## BXMax

Скиллы поддерживает [BXMax](https://bxmax.ru) — сообщество разработчиков 1С-Битрикс. Мы разбираем ядро и проверяем ИИ-агентов на реальных задачах, по этим задачам и собираем скиллы.

| Раздел | Что внутри |
| --- | --- |
| [Блог](https://bxmax.ru/blog) | Разборы API, туториалы, мнения о ядре |
| [Кофе && Код](https://bxmax.ru/coffee-code) | Короткие практические советы по D7 |
| [Bitrix × AI](https://bxmax.ru/bitrix-ai) | Сравнение AI-моделей на реальных ТЗ |
| [Telegram](https://t.me/bxmaximum) | Анонсы материалов, скиллов и обновлений |

**Ссылки:** [bxmax.ru](https://bxmax.ru) · [Telegram](https://t.me/bxmaximum) · [Bitrix × AI](https://bxmax.ru/bitrix-ai) · [GitHub](https://github.com/bxmaximum)

## Лицензия

[MIT](LICENSE)
