# Выборки, SEO, производительность

## Выборки и фильтры свойств

```php
$elements = $elementClass::query()
    ->setSelect(['ID', 'NAME', 'PREVIEW_TEXT', 'AUTHOR', 'SOURCE.ITEM'])
    ->where('ACTIVE', 'Y')
    ->where('IBLOCK_SECTION_ID', $sectionId)
    ->where('AUTHOR.VALUE', 'Анна Иванова') // значение свойства
    ->whereIn('SOURCE.VALUE', [$enumId1, $enumId2])
    ->setOrder(['SORT' => 'ASC', 'ID' => 'DESC'])
    ->setLimit(10)
    ->fetchCollection();

foreach ($elements as $el) {
    $el->getName();
    $el->getAuthor()?->getValue(); // S: объект значения → VALUE
    $el->getSource()?->getItem()?->getXmlId(); // L: вариант списка через ITEM
}
```

- Множественное свойство — коллекция: `foreach ($el->getTags()->getAll() as $value) { $value->getValue(); }`. Фильтр добавляет JOIN, возможны повторы; используй `->setDistinct()` либо собери ID.
- Разделы элемента: `select SECTIONS`, ManyToMany только прямых связей.
- ORM `getList` игнорирует права и даты активности: фильтруй `ACTIVE`, `ACTIVE_FROM`/`ACTIVE_TO`, проверяй права по `rules/basics.md`.

## Фасетный индекс

- Условия ORM вида `SOURCE.VALUE` соединяют таблицы свойств. `CIBlockElement::GetList()` с фильтром `PROPERTY_*` может использовать фасетный индекс через `PropertyIndex\QueryBuilder`.
- Для фасетного пути нужен валидный индекс, верхний уровень `AND`, скалярный `IBLOCK_ID`, `ACTIVE = 'Y'` и положительный `SECTION_ID` либо непустые `FACET_OPTIONS` без `SECTION_ID`. Свойства должны быть включены в умный фильтр. У каталога с торговыми предложениями проверь `PROPERTY_INDEX = 'Y'` у обоих инфоблоков. Для диагностики проверь SQL и наличие фасетного JOIN.
- Компилируемые классы элементов обновляют фасет и сбрасывают тег при записи через ORM (`rules/orm-entities.md`). После прямой записи в таблицы эти обработчики не срабатывают. Фасетный индекс свойств и индекс полнотекстового поиска обслуживаются отдельно.

## Значения SEO

Шаблоны задаются через `IPROPERTY_TEMPLATES` в `Add/Update` классов `CIBlock`/`CIBlockSection`/`CIBlockElement`. Вычисленные значения:

```php
$values = (new \Bitrix\Iblock\InheritedProperty\ElementValues($iblockId, $elementId))->getValues();
$title = $values['ELEMENT_META_TITLE'] ?? '';
```

Также `SectionValues($iblockId, $sectionId)`, `IblockValues($iblockId)`. Значения кешируются на сущность; установка шаблонов сбрасывает кеш. ORM-запись не меняет шаблоны и кеш значений.

## Производительность

- Выбирай нужные поля и свойства, избегай `['*']` при множестве свойств. Каждое свойство в `select`/`where` — JOIN, в v1 к общей таблице.
- Кеш ORM: `->setCacheTtl(3600)` и `->cacheJoins(true)` (свойства — JOIN). Запись элементов / разделов ORM чистит теги инфоблока; кеш компонентов использует тегированный кеш (`bitrix-caching`).
- Без N+1: один запрос со свойствами в `select` либо собери ID и загрузи их одним `whereIn('ID', $ids)`. Если ID нет, сразу верни пустой результат (`bitrix-orm`).
- `ElementTable` подходит для списков ID/NAME; свойствам нужен компилируемый класс.
- Массовый импорт `CIBlockElement`: `Add($fields, false, false)` / `Update($id, $fields, false, false)` отключают поэлементную индексацию (`$bUpdateSearch = false`). После запуска переиндексируй один раз.
