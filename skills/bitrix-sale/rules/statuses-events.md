# Статусы, права, история, события

## Статусы

- Заказ: `STATUS_ID`, начальный N, конечный F, `Bitrix\Sale\OrderStatus`. Отгрузка: свой `STATUS_ID`, DN → DF, `Bitrix\Sale\DeliveryStatus`. Справочник `StatusTable` (`TYPE_ORDER`/`TYPE_SHIPMENT`), названия `StatusLangTable`.
- Переходы: `OrderStatus::getAllowedUserStatuses($userId, $currentStatusId)`. Операции статуса: `getStatusesUserCanDoOperations()`, `canGroupDoOperations()` (`view`, `update`, `delete`, `cancel`, `mark`, `payment`, `delivery`, `deduction`, `from`, `to`). Разрешение оплаты: `OrderStatus::isAllowPay($statusId)`.

## Права

Объектный API **не проверяет права**. Перед действием по запросу проверь конкретный заказ старым `CSaleOrder`:

- `CSaleOrder::CanUserViewOrder($id, $groups, $userId)` — до `Order::load()`.
- `CSaleOrder::CanUserUpdateOrder($id, $groups, $siteId)`; создание — ID 0.
- `CSaleOrder::CanUserCancelOrder()`, `CSaleOrder::CanUserMarkOrder()`, `CSaleOrder::CanUserDeleteOrder()`.
- `CSaleOrder::CanUserChangeOrderStatus($id, $statusId, $groups)`.
- `CSaleOrder::CanUserChangeOrderFlag($id, 'PERM_PAYMENT'|'PERM_DELIVERY'|'PERM_DEDUCTION', $groups)`.

Уровни модуля: D — запрет, P — привязка компании, U — обработка (также нужны права сайта и задач статуса), W — полный доступ.

`OrderHistory` пишет историю при сохранении; чтение: `CSaleOrderChange::GetList()` (`'@TYPE' => ['ORDER_STATUS_CHANGED', …]`).

## Контроллеры Sale и REST 3.0

- **Since sale 26.700** `Bitrix\Sale\Controller\Barcode` и `Bitrix\Sale\Controller\Tracking` лишились защищённых `checkPermission()`, `getApplication()` и констант `PERMISSION_*` каждой реализации. Перенеси логику в свой контроллер. На старых и новых версиях явно проверяй доступ к заказу, отгрузке и складу. После проверок используй `Sale\Provider::checkProductBarcode()` или `Sale\Delivery\Tracking\Manager::getStatusByShipmentId()`. Контроллеры ядра проверяют право модуля через `sale.moduleAccess`. Сохранение статуса трекинга требует `canModify()`.
- В коде `sale 26.700.0` появились REST 3.0 контроллеры заказов и позиций, в `26.800.0` добавились статусы, переводы и торговые привязки. В проверенных БУС и коробке `sale 26.800.0` конфигурация содержит `controllers.restIntegration`, а `rest.defaultNamespace` для регистрации REST 3.0 отсутствует. Перед переходом проверь доступность метода для приложения на целевой установке. Если метода нет, сохраняй работающий классический REST либо используй объектный PHP API на сервере (`bitrix-rest`, `bitrix24-rest-api`).
- Реализация REST 3.0 Sale проверяет право модуля. Для чтения подходит право, отличное от `D`, для изменения требуется `W` или выше. Проверяй принадлежность конкретного заказа сам, если пишешь внешний API для покупателей. После обновления проверь отказы для чужого заказа, отгрузки и платежа, а также разделение прав чтения и записи.

## События

Регистрируй через `EventManager` в `init.php` либо установщике (`bitrix-events`).

| Событие | Когда / назначение |
| --- | --- |
| `OnSaleOrderBeforeSaved` | До сохранения; изменение или запрет |
| `OnSaleOrderSaved` | После сохранения (`IS_NEW`, `IS_CHANGED`); результат игнорируется |
| `OnSaleStatusOrderChange` (`VALUE`/`OLD_VALUE`), `OnSaleOrderPaid`, `OnSaleOrderCanceled`, `OnSaleStatusShipmentChange`, `OnShipmentDeducted`, `OnShipmentAllowDelivery`, `OnShipmentTrackingNumberChange` | Отложенно после сохранения |
| `OnSaleShipmentDelivery` | Разрешение доставки обработано, `Order::save()` ещё не завершён |
| `OnBefore/On/OnAfter` + `Sale{BasketItem,Payment,Shipment,ShipmentItem,PropertyValue}SetField`, `OnSale*EntitySaved` | Для каждой сущности |
| `OnSaleBasketItemBeforeSaved`, `OnSaleBasketItemSaved`, `OnSaleBasketItemRefreshData` | Корзина |
| `OnBeforeSaleOrderFinalAction`, `OnAfterSaleOrderFinalAction` | До / после `doFinalAction()` |
| `OnSaleOrderBeforeArchived` | До архивации |

- **Не вызывай `$order->save()` из `OnSaleOrderSaved`**: рекурсия. Меняй в `OnSaleOrderBeforeSaved` либо ставь фоновую задачу, перечитывающую заказ (`bitrix-background-jobs`).
- `EventResult::ERROR` из `OnBefore*` превращается в ошибку `setField()`/`save()`.
