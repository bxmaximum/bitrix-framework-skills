# Сайты и шаблоны

## Публичная страница БУС

Для главной, лендинга или другой обычной страницы используй штатный шаблон сайта. На существующем сайте сначала проверь, какой шаблон выбран для нужного URL и какие части страницы он уже выводит. Если в задаче есть и модуль, и страница, собери страницу по этим же правилам.

- В `index.php` подключи `/bitrix/header.php` и `/bitrix/footer.php`. Между ними задай свойства страницы, выведи её содержимое и вызови компоненты.
- В `/local/templates/<template_id>/` вынеси обрамление документа, шапку и подвал. Ядро само подключит файлы активного шаблона. Не подключай их из страницы вручную.
- Не собирай весь HTML-документ в `index.php` через `prolog_before.php` и `epilog_after.php`. Служебные обработчики, ответы AJAX/API и CLI могут обходиться без оформления. Если пользователь явно задал другую архитектуру, следуй ей.
- Для блоков конструктора Сайты24 открой `bitrix-landing`. Для разметки отдельного компонента открой `bitrix-components`.

## Минимальный пример

Пути даны от корня сайта. В примере идентификатор шаблона — `studio`.

### `/index.php`

```php
<?php
declare(strict_types=1);

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/header.php';
$APPLICATION->SetTitle('Мастерская');
$APPLICATION->SetPageProperty('title', 'Мастерская в Саратове');
?>
<h1><?php $APPLICATION->ShowTitle(false); ?></h1>
<p>Мы работаем по будням с 10 до 19 часов.</p>
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/footer.php';
```

### `/local/templates/studio/header.php`

```php
<?php
declare(strict_types=1);

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true) {
    exit;
}
?>
<!doctype html>
<html lang="<?= htmlspecialcharsbx(LANGUAGE_ID) ?>">
<head>
    <?php $APPLICATION->ShowHead(); ?>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><?php $APPLICATION->ShowTitle(); ?></title>
</head>
<body>
<?php $APPLICATION->ShowPanel(); ?>
<header><a href="<?= htmlspecialcharsbx(SITE_DIR) ?>">Главная</a></header>
<main>
```

### `/local/templates/studio/footer.php`

```php
<?php
declare(strict_types=1);

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true) {
    exit;
}
?>
</main>
<footer>Мастерская</footer>
</body>
</html>
```

`ShowHead()` выводит метаданные, стили и скрипты. Для `<title>` отдельно вызови `ShowTitle()`. Битрикс подставит заголовок при обработке буфера, поэтому можно задать его после подключения шапки. В примере вкладка получит свойство `title`, а `ShowTitle(false)` в `<h1>` выведет значение `SetTitle()`. Вызывай `ShowPanel()` сразу после `<body>`, без дополнительной проверки `IsAdmin()`.

## Многосайтовость

Используй `\Bitrix\Main\SiteTable` для работы с таблицей `b_lang`. В старом коде встречается `CSite`. Первичный ключ — `LID` (например, `s1`). У сайта есть поля `NAME`, `DIR`, `DOC_ROOT`, `SERVER_NAME`, `SITE_NAME`, `LANGUAGE_ID`, `CULTURE_ID`, `ACTIVE`, `DEF`.

```php
$site = \Bitrix\Main\SiteTable::getRow([
    'filter' => ['=LID' => SITE_ID],
    'select' => ['LID', 'DIR', 'SERVER_NAME', 'LANGUAGE_ID'],
]);
$docRoot = \Bitrix\Main\SiteTable::getDocumentRoot(SITE_ID);
$byHost = \Bitrix\Main\SiteTable::getByDomain($host, $directory);
```

Используй `SITE_ID` и `SITE_DIR` для текущего сайта. В публичном шаблоне бери адреса ресурсов от `SITE_TEMPLATE_PATH`, например `SITE_TEMPLATE_PATH . '/images/logo.svg'`.

## Шаблон сайта

```
/local/templates/<template_id>/
├── header.php, footer.php   # обрамление страницы
├── description.php          # метаданные $arTemplate, EDITOR_STYLES
├── styles.css               # стили содержимого; загружаются и в визуальный редактор
├── template_styles.css      # стили обрамления
├── .styles.php              # список стилей визуального редактора
├── components/<ns>/<name>/<tpl>/   # переопределения шаблонов компонентов (bitrix-components)
├── page_templates/          # макеты страниц для визуального редактора
└── lang/
```

Не изменяй `/bitrix/templates/`. Для общих частей шаблонов используй `/local/templates/.default/`. В объединённом поле `CONTENT` редактора шаблонов нужен разделитель `#WORK_AREA#`. При сохранении Битрикс разделит текст на шапку и подвал. В самих файлах `header.php` и `footer.php` маркер не пиши. Стили подключай по `rules/styles.md`.

## Привязка и проверка

В админке открой «Настройки → Настройки продукта → Сайты → Список сайтов» и проверь шаблоны нужного сайта, условия и сортировку. Если новый шаблон нужен только для главной, ограничь привязку её URL (например, `CSite::InDir('/index.php')`, а не `CSite::InDir('/')` — условие `'/'` совпадает со всеми адресами сайта). Для воспроизводимого развёртывания оформи привязку миграцией проекта. При использовании sprint.migration см. `bitrix-sprint-migration` → `rules/helpers-builders.md`.

- [ ] На целевом URL `SITE_TEMPLATE_ID` совпадает с ожидаемым. Другие разделы сохранили свои шаблоны.
- [ ] В HTML по одному `<html>`, `<head>` и `<body>`. Заголовок вкладки и `<h1>` соответствуют свойствам страницы.
- [ ] Стили и скрипты загрузились. Администратор видит панель, гость — только страницу.
- [ ] При повторном развёртывании нет дубликатов привязки, условия и порядок выбора шаблонов сохранены.
