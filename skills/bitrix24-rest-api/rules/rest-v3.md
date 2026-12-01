# REST 3.0

**Since rest 26.200\***: транспорт и контроллеры V3 отсутствуют в rest 25.300. Для старого ядра используй классический аналог `/rest/…`. Реализация: `rest/lib/V3/`, маршруты `api/#aplogin#/#ap#/#method#`, `api/#method#` компонента `bitrix:rest.server`.

## Область применения

- Сверяй метод с [картой REST 3.0](https://apidocs.bitrix24.com/api-reference/rest-v3.html#where). У инфоблока должен быть включён доступ REST. Для `department.*` используй классический API, актуальные методы оргструктуры V3 начинаются с `humanresources.*`.
- CRM: `crm.<type>.<action>`, например `crm.deal.list` и `crm.smartprocess1038.list`. Замены `crm.item.*` и `crm.activity.mail.*` см. в `rules/crm-migration.md`.
- Задачи: методы `tasks.task.*` и [шаблоны `tasks.template.*`](https://apidocs.bitrix24.com/api-reference/tasks/template/index.html). Каталог: `catalog.store.*`, `catalog.store.product.*`, свойства товара и их значения, настройки и параметры в [разделе каталога](https://apidocs.bitrix24.com/api-reference/catalog/index.html).
- Одинаковое имя бывает в двух версиях с разными параметрами/ответом, например `tasks.task.get`. Версию смотри в заголовке официальной страницы.
- `rest.documentation.openapi` (псевдоним `documentation`) отдаёт OpenAPI 3.0 конкретного портала: методы в `paths`, схемы в `components.schemas`. В коробке состав зависит от модулей и флагов.
- `rest.scope.list` (псевдоним `scopes`, только V3) сопоставляет методы и scopes.

## Вызов

- Вебхук: `POST https://{host}/rest/api/{userId}/{code}/{method}`. Приложение: `POST https://{host}/rest/api/{method}`, `auth` в JSON.
- Тело только JSON (`Content-Type: application/json`); form-data даёт `…INVALIDJSONEXCEPTION`. Query string не используется для параметров. Методы без параметров также допускают GET.
- Без `/api/` вызывается классический одноимённый метод, если он существует. Имя только V3 без `/api/` даёт `ERROR_METHOD_NOT_FOUND`.
- b24jssdk: `$b24.actions.v3.*`. Для SDK без подтверждённой поддержки нужного V3-метода используй прямой HTTP (`rules/sdk.md`).

## Формат запроса

```json
{
  "select": ["id", "title", "responsible.name"],
  "filter": [["status", "=", "NEW"], {"logic": "or", "conditions": [["id", [1, 2]], ["id", "in", [3, 4]]]}],
  "order": {"id": "ASC"},
  "pagination": {"limit": 50, "page": 1}
}
```

- Связанные поля в `select`: `responsible.name`. Неизвестное связанное поле даёт `…UNKNOWNDTOPROPERTYEXCEPTION`; неизвестное собственное поле молча исключается из ответа. Проверяй результат.
- Условия одного уровня объединяются AND. Операторы: `=`, `!=`, `>`, `>=`, `<`, `<=`, `in`, `between`. Фильтруются только поля с `filterable: true` из `*.field.list`, сортируются с `sortable: true`.
- `pagination`: `limit` по умолчанию 50, максимум 1000 (`PaginationStructure`), плюс `offset` либо `page`.
- В коробке **Since rest 26.1200** `fields` проверяет типы DTO строго. Посылай `42` и `true` для `int` и `bool`, строки для `string`. Дробь не подходит для `int`, целое подходит для `float`. Передавай правильные типы и в старом API.

## Ответ и ошибки

- В успешном ответе смотри схему `result` метода: например, `result.item`, `result.items` или `result.id` после `crm.deal.add`. Метрики приходят в `time`.
- Ошибка: HTTP 4xx или 5xx и `{"error": {"code", "message", "validation": [{"field", "message"}]}}`. Коды `BITRIX_REST_V3_EXCEPTION_*` следуют классу исключения: `…VALIDATION_REQUESTVALIDATIONEXCEPTION`, `…ACCESSDENIEDEXCEPTION` (403), `…INSUFFICIENTSCOPEEXCEPTION` (403), `…ENTITYNOTFOUNDEXCEPTION`, `…UNKNOWNFILTEROPERATOREXCEPTION`, `…METHODNOTFOUNDEXCEPTION`. Лимиты и повторы — `rules/limits-errors.md`.
- Язык сообщения: заголовок `X-Bitrix-Rest-Response-Language`, читается ядром, хотя не описан в проверенной документации.

## Пакетные вызовы REST 3.0

Тело — JSON-массив в корне; классический `cmd` даёт `…INVALIDSELECTEXCEPTION`.

```json
[
  {"method": "tasks.task.get", "query": {"id": 101, "select": ["id"]}, "as": "first"},
  {"method": "tasks.task.update", "query": {"id": {"$ref": "first.id"}, "fields": {"title": "Updated"}}},
  {"method": "tasks.task.list", "query": {"select": ["id"], "filter": [["id", ">", 100]]}, "as": "found"},
  {"method": "tasks.task.list", "query": {"select": ["title"], "filter": [["id", "in", {"$refArray": "found.id"}]]}}
]
```

- `$ref` берёт значение `name.field`/`index.field` без обёртки `item`; `$refArray` собирает поле строк списка. Имена `as` уникальны. В коробке **Since rest 26.1300** ссылки внутри `fields` и правых частей `filter` приводятся к типу DTO, включая вложенные поля и фильтр `in`. Для поля `int` строка `"42"` преобразуется, `"042"` даст ошибку валидации. Для старого модуля передавай значения уже нужного типа.
- Выполнение последовательное, без вложенного batch и общей транзакции. Ошибка даёт верхнеуровневый `error` без результатов, хотя предыдущие команды уже могли записать данные.

## Защита от повторов Idempotency-Key

**Since rest 26.600.** На старой версии перед повтором создания ищи объект по собственному внешнему ключу.

- Заголовок `Idempotency-Key: <1–255 печатных ASCII-символов>` (например UUID) для add/update/delete. Повтор с тем же ключом и телом в течение 24 часов возвращает сохранённый ответ и `Idempotent-Replayed: true`, без повторного действия.
- Область ключа: приложение/вебхук + пользователь + метод. Тело сравнивается побайтно через sha256: повторяй исходные байты, не пересобранный JSON.
- Сохраняются только ответы 200; ошибочный вызов выполнится при повторе снова. Тот же ключ с другим телом: `…IDEMPOTENCYKEYREUSEDEXCEPTION` (422); неверный ключ: `…INVALIDIDEMPOTENCYKEYEXCEPTION` (400).
- Одновременные запросы с одним ключом могут выполниться оба: повторяй после ответа либо таймаута.
- Классический `/rest/` игнорирует заголовок.
