---
name: bitrix-cms-basics
description: 'Создание сайта, лендинга, главной и публичных страниц на 1С-Битрикс: интеграция вёрстки, шаблон сайта, header.php, footer.php, ShowHead(), ShowPanel(), меню, PageNavigation, CUserTypeEntity. Сайты24 — bitrix-landing.'
---

# Публичные страницы, шаблоны сайта и основы CMS

Baseline: main 23.0+ · Verified: main 26.1000.0

Перед PHP-кодом прочитай `bitrix-framework`, если ещё не читал его в этой задаче. Перед вёрсткой публичной страницы БУС открой `rules/sites-templates.md`. Это правило действует и для одностраничника, и для сайта со своим модулем.

| Задача | Читать |
| --- | --- |
| Создание сайта, лендинг, главная, интеграция HTML, шаблон сайта, `#WORK_AREA#`, привязка к сайту | `rules/sites-templates.md` |
| Шаблон отдельного компонента | `bitrix-components` → `rules/template.md` |
| JavaScript шаблона сайта | `bitrix-extensions` |
| Размещение CSS, `Asset::addCss()`, объединение стилей | `rules/styles.md` |
| Свойства страницы и раздела, `.section.php`, меню, включаемые области, цепочка навигации, пользователи | `rules/pages.md` |
| Пагинация: `PageNavigation`, обратная и административная, `bitrix:main.pagenavigation` | `rules/page-navigation.md` |
| Пользовательские поля: схема, значения, публичный и административный вывод | `rules/user-fields.md` |
| Собственный тип UF и компонент его вывода | `rules/user-field-types.md` |
| Конструктор Сайты24, блоки модуля `landing` | `bitrix-landing` |
| Почтовые события и шаблоны | `bitrix-mail` |
| Файлы, загрузка | `bitrix-files` |

## Общие правила

- Шаблоны, компоненты и включаемые файлы — в `/local/`; шаблоны ядра переопределяй копией.
- Пагинация: считай строки с фильтром запроса, до `initFromUri()`; не включай `allowAllRecords(true)` для больших таблиц.
- Схема UF — только через `CUserTypeEntity`; `UserFieldTable` и `UserTable` доступны только для чтения.
- Экранируй вывод шаблона (`htmlspecialcharsbx`).
- Новый код: `Asset::addCss()` / `Extension::load()` вместо `SetAdditionalCSS()`; чтение через D7 (`SiteTable`, `UserTable`).
