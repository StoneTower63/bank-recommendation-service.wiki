**Эндпоинт: получение рекомендаций для пользователя**

**Запрос**:
`GET /recommendation/{user_id}`

**Параметры пути**:
`user_id` (UUID) — идентификатор пользователя банка.

**Пример запроса**:
`GET /recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d`

**Успешный ответ** (200 OK):
```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "name": "Invest 500",
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "text": "Откройте свой путь к успеху..."
    }
  ]
}
```

**Если рекомендаций нет** (тоже 200 OK):
```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": []
}
```

**Формат ответа**:

`Content-Type: application/json`

`user_id` — UUID пользователя.

`recommendations` — массив объектов `RecommendationDto` (поля: `name`, `id`, `text`).

**Тестовые пользователи для проверки**:

`cd515076-5d8a-44be-930e-8d4fcb79f42d` — подходит под **Invest 500**.

`d4a4d619-9a0c-4fc5-b0cb-76c49409546b` — подходит под **Top Saving**.

`1f9b149c-6577-448a-bc94-16bea229b71a` — подходит под **Простой кредит**.

---

**Эндпоинт: создание динамического правила**

**Запрос**:
`POST /rule`

**Тело запроса** (JSON):

`{`
`"product_name": "Простой кредит",`
`"product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",`
`"product_text": "Текст рекомендации",`
`"rule": [`
`{`
`"query": "USER_OF",`
`"arguments": ["CREDIT"],`
`"negate": true`
`},`
`{`
`"query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",`
`"arguments": ["DEBIT", ">"],`
`"negate": false`
`},`
`{`
`"query": "TRANSACTION_SUM_COMPARE",`
`"arguments": ["DEBIT", "DEPOSIT", ">", "100000"],`
`"negate": false`
`}`
`]`
`}`

**Успешный ответ** (200 OK):

`{`
`"id": 1,`
`"product_name": "Простой кредит",`
`"product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",`
`"product_text": "Текст рекомендации",`
`"rule": [ ... ]`
`}`

**Описание полей**:

`product_name` — имя рекомендуемого продукта.

`product_id` — UUID продукта.

`product_text` — текст рекомендации для клиента.

`rule` — массив запросов (условий) правила.

`query` — тип запроса: `USER_OF`, `ACTIVE_USER_OF`, `TRANSACTION_SUM_COMPARE`, `TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW`.

`arguments` — аргументы запроса.

`negate` — инвертировать результат (true/false).

---

**Эндпоинт: получение списка всех правил**

**Запрос**:
`GET /rule`

**Успешный ответ** (200 OK):

`{`
`"data": [`
`{`
`"id": 1,`
`"product_name": "Простой кредит",`
`"product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",`
`"product_text": "Текст рекомендации",`
`"rule": [ ... ]`
`}`
`]`
`}`

**Формат ответа**:

`data` — массив правил.

Каждое правило содержит поля: `id`, `product_name`, `product_id`, `product_text`, `rule`.

---

**Эндпоинт: удаление правила**

**Запрос**:
`DELETE /rule/{id}`

**Параметры пути**:

`id` (Long) — идентификатор правила.

**Пример запроса**:

`DELETE /rule/1`

**Успешный ответ**:

`204 No Content` (тело пустое)

**Особенности**:

При удалении правила **каскадно удаляется** связанная статистика из `rule_stats` (на уровне БД — `ON DELETE CASCADE`).

---

**Эндпоинт: статистика срабатываний правил**

**Запрос**:
`GET /rule/stats`

**Успешный ответ** (200 OK):
```json
{
  "data": [
    {
      "rule_id": 1,
      "count": 5
    },
    {
      "rule_id": 2,
      "count": 0
    }
  ]
}
```

**Формат ответа**:

`data` — массив объектов `RuleStatsDto`.

`rule_id` — ID правила.

`count` — количество срабатываний правила (0, если правило ни разу не сработало).

**Особенности**:

Возвращаются **все** правила из таблицы `rules`, даже те, для которых нет записи в `rule_stats` (через `LEFT JOIN`). Счётчик инкрементируется при каждом запросе рекомендаций для правила, все условия которого выполнены.

---

**Эндпоинт: очистка кешей**

**Запрос**:
`POST /management/clear-caches`

**Тело запроса**: отсутствует.

**Успешный ответ**:

`200 OK` (тело пустое)

**Особенности**:

Очищает **все три** Caffeine-кеша: `countCache`, `sumCache`, `checkCache`. Используется после изменения данных клиентов или для отладки.

---

**Эндпоинт: информация о сборке**

**Запрос**:
`GET /management/info`

**Успешный ответ** (200 OK):
```json
{
  "name": "bank-recommendation-service",
  "version": "0.0.1-SNAPSHOT",
  "buildTime": "2026-10-01T03:00:00Z"
}
```

**Формат ответа**:

`name` — имя сервиса (из `BuildProperties`).

`version` — версия сборки.

`buildTime` — время сборки.

**Особенности**:

`BuildProperties` доступны только после `mvnw package` (когда создан файл `META-INF/build-info.properties`). Если их нет (например, при запуске из IDE), поля возвращают значение `"unknown"` — это реализовано через `ObjectProvider` и не приводит к падению приложения.