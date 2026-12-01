# Условный GET по `ETag` (**Since main 26.900**)

`Bitrix\Main\Web\Http\Etag::quote()` заключает идентификатор представления в кавычки. Передавай хеш содержимого. Метод не проверяет символы. `Etag::matches()` сравнивает `If-None-Match` в слабом режиме, учитывает список тегов и заголовок `*`. Проверяй права на ресурс до сравнения. На старом main отдавай обычный ответ `200` с телом, если проект не реализует условные запросы.

```php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Web\Http\Etag;
use Bitrix\Main\Web\Json;

function unitsResponse(HttpRequest $request): HttpResponse
{
    $body = Json::encode(['units' => ['kg', 'g', 'm']]);
    $tag = hash('sha256', $body);
    $response = new HttpResponse();
    $response->addHeader('ETag', Etag::quote($tag));

    if (Etag::matches($request->getHeader('If-None-Match'), $tag))
    {
        $response->setStatus('304 Not Modified');

        return $response;
    }

    $response->addHeader('Content-Type', 'application/json; charset=UTF-8');
    $response->setContent($body);

    return $response;
}
```

Вызывай этот пример из GET-маршрута. `304` сохраняет `ETag` и возвращается без тела. [Справочник `Etag`](https://github.com/bitrix-tools/framework-docs/blob/1c168fb/pages/api-reference/main/web/http/etag/index.md)
