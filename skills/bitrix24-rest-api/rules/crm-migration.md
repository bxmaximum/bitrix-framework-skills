# Переход CRM на REST 3.0

Для записей CRM выбирай `crm.<type>.<action>`, например `crm.deal.list` или `crm.smartprocess1038.list`. При переходе с `crm.item.*` сверь регистр полей, `select`, фильтр и форму `result`. Дела, история и комментарии таймлайна имеют свои группы методов. Для документов и автоматизации сверяй доступные классические методы. [Карта перехода CRM](https://apidocs.bitrix24.ru/api-reference/crm/migration.html)

## Письма CRM в облаке

| Прежний метод | Статус на 27 ноября 2026 | Замена в REST 3.0 |
| --- | --- | --- |
| `crm.activity.mail.getContent` | Удалён | `crm.activity.email.get` |
| `crm.activity.mail.getThread` | Удалён | `crm.activity.email.getthread` |
| `crm.activity.mail.reply` | Устарел | `crm.activity.email.reply` |

Вызови метод по `/rest/api/` с именем из документации. Проверь схему входа, результата и ошибку REST для каждой операции. Для ответа на письмо используй `reply`. [Изменения облачного REST от 27 ноября](https://apidocs.bitrix24.ru/whats-new.html#27-noyabrya,-2026)

Для коробки сверь версии `crm` и `rest`, наличие маршрута и его схему в `rest.documentation.openapi`, scope и права вызывающего. В исходниках `crm 26.2000.0` зарегистрированы старые маршруты. Поддержку новых подтверждай на целевом портале.
