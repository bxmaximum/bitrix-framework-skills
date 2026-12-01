---
name: bitrix-extensions
description: 'JS/CSS-расширения Битрикс в /local и модулях: config.php, bundle.config.js, Extension::load и сборка @bitrix/cli. Используй при подключении ресурсов, зависимостей и языковых фраз.'
---

# JS/CSS-расширения Битрикс

Baseline: main 23.0+ · Verified: main 26.1100.0, ui 26.794.0

Перед PHP-кодом прочитай `bitrix-framework`, если ещё не читал его в этой задаче.

В JavaScript PHP-шаблонов сайта и компонентов без Vue отдавай приоритет публичному API `BX`. Для операций, которые `BX` не покрывает, используй API браузера.

| Задача | Читать |
| --- | --- |
| Каталог по ID, config.php, сборка, зависимости, фразы, `Runtime.loadExtension()` и ресурсы AJAX-фрагмента | `rules/structure.md` |
| JS-запросы к Engine, HttpClient, Promise и ResizeObserver | `rules/http-client.md` |

Открой только нужный файл правил. Ресурсы подключай по ID; изменения исходников поставляй вместе с пересобранным dist/.
