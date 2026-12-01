# Кеш результата действия (**Since main 26.1100**)

Подключай один экземпляр `CacheResponse` в обе фазы через `#[Rule\EnableFilter([...])]` или `+filters` в `configureActions()`. На попадании в кеш `ActionEventResult::skipAction()` пропускает вызов действия. Остальные префильтры выполняются, поэтому перенеси туда проверку прав на ресурс и валидацию, которая нужна при каждом запросе. Ставь кеш последним в наборе постфильтров.

```php
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\ActionFilter\CacheResponse;
use Bitrix\Main\Engine\ActionFilter\CacheResponse\ContextField;

#[Rule\EnableFilter([new CacheResponse(
    ttl: 300,
    cacheKeyRequestFields: ['code'],
    cacheKeyContextFields: [ContextField::User, ContextField::Site, ContextField::Language],
)])]
public function labelAction(string $code): array
{
    return ['code' => $code, 'label' => $this->loadLabel($code)];
}
```

- TTL по умолчанию 3600 секунд. Поля `Request::get()` и контекст входят в ключ только при явном выборе. Для JSON-тела передай `cacheKeyAdditionalDataCallback: [SomeKey::class, 'resolve']`, где `resolve(Action $action): array` возвращает нормализованные параметры.
- Фильтр кеширует данные и тела обычных ответов. Заголовки укажи через `cachedResponseHeaders`, по умолчанию сохраняется `Content-Type`. Оставляй `Set-Cookie` вне этого списка. Ответы 3xx, файлы, ZIP и результаты действий с ошибками пропускаются. Проверь попадание под тем же пользователем после отзыва доступа к ресурсу.
- Сбрасывай записи контроллера через `CacheResponse::cleanCacheController(MyController::class)`. До 26.1100 кешируй чтение через `Bitrix\Main\Data\Cache` после проверки прав и параметров (`bitrix-caching`).

[Пре- и постфильтры](https://github.com/bitrix-tools/framework-docs/blob/1c168fb/pages/framework/pre-post-filters.md) · [Разбор main 26.1100](https://bxmax.ru/bitrix-updates/main/main-26-1100-0)
