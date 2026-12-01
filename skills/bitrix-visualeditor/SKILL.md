---
name: bitrix-visualeditor
description: 'Используй для модуля «Ретушь» (visualeditor): VisualEditor.mount(), EditorAdapterInterface, свой HTML, права, загрузка изображений и конфликт сохранения stale-version.'
---

# VisualEditor («Ретушь»)

Scope: БУС и коробочный Битрикс24 с модулем visualeditor · Verified: visualeditor 26.200.0, main 26.1100.0

Перед PHP-кодом прочитай `bitrix-framework`, если ещё не читал его в этой задаче.

## Подключить свой документ

1. Проверь модуль и наличие `EditorAdapterInterface`. Для редактора `fileman` используй его штатные поля и настройки. Если `visualeditor` отсутствует, редактор «Ретушь» подключить нельзя.
2. Реализуй `Bitrix\VisualEditor\Public\Adapter\EditorAdapterInterface` в `/local/`. Регистрируй адаптер один раз на запрос в событии `visualeditor:onRegisterEditorAdapters`: в параметре `registry` приходит реестр, вызови `register($id, $adapter)`. Подключай обработчик при AJAX-запросах, например из `/local/php_interface/init.php`.
3. Загрузи `visualeditor.editor` через `Bitrix\Main\UI\Extension::load()`. Дай контейнеру высоту. Передай `adapterId`, `context` и `editorOptions` с начальным файлом `entry` и абсолютным `siteUrl`, который заканчивается `/`. От `siteUrl` зависят относительные ссылки документа. Дождись `editor.ready`. При закрытии вызови `editor.destroy()`.

```js
const editor = VisualEditor.mount(document.getElementById('editor'), {
    adapterId: 'vendor.agenda',
    context: {},
    editorOptions: {
        siteUrl: new URL('/agenda/', location.origin).href,
        entry: 'index.html',
        features: { aiChat: false },
    },
});
await editor.ready;
```

## Права, чтение и запись

Методы адаптера возвращают `Bitrix\Main\Result`. `list()` отдаёт `paths` и `truncated`, `read()` отдаёт исходные байты HTML в `content`, `save()` получает `path` и итоговый HTML в `changeSet['content']`. Идентификатор адаптера, `context` и путь приходят от клиента. Проверь роль и право на конкретный документ в каждом методе. Разрешай только известные идентификаторы документов и сам сопоставляй их путям в хранилище.

- Ядро проверяет `baseVersion` документа перед применением операций. **Since visualeditor 26.200.0** при включённом по умолчанию `verifyBaseVersion` запрос также должен передать `changeSet.version` результата. Если её нет или она расходится с версией вычисленного HTML, ответ `write-rejected` приходит до `save()`. На 26.100.0 сервер проверяет базовую версию, а отдельной проверки версии результата нет. Для штатного `mount()` используй клиент SDK того же установленного модуля.
- Проверь `baseVersion` повторно в адаптере внутри блокировки или условной записи по версии в БД. Для файла используй стабильный файл блокировки, перечитай исходник под блокировкой, сравни первые 12 символов SHA-1 исходных байтов. Сохрани во временный файл в том же каталоге и замени исходник через `rename()`. Все пути записи в этот файл должны соблюдать тот же протокол.
- При `stale-version` сохрани черновик редактора, перечитай документ и предложи применить правки к новой версии. Для `write-rejected` сверяй формат операций и версии клиента и сервера. Не повторяй тот же запрос записи автоматически.
- Для `features.uploadMode = 'file'` передай флаг рядом с `editorOptions` и реализуй `EditorUploadInterface::upload(array $context, string $page, UploadedImage $file)`. Проверь права на `$page`, используй безопасное имя в заданном каталоге, верни `ok`, `src` и относительный `path`. Для нового кода используй публичный интерфейс адаптера.

Детали SDK и контракта адаптера — в `bitrix/modules/visualeditor/docs/adapter-integration.md` на 26.200.0. [Разбор обновления 26.200.0](https://bxmax.ru/bitrix-updates/visualeditor/visualeditor-26-200-0)

## Проверка

- [ ] Гость и пользователь без нужной роли не могут читать или менять документ через адаптер.
- [ ] Редактор открывает разрешённый документ, сохраняет правку и закрывается через `destroy()`.
- [ ] Вторая открытая копия получает `stale-version`, а первая правка остаётся в файле.
- [ ] Неверная версия результата на 26.200.0 приводит к `write-rejected` до записи.
