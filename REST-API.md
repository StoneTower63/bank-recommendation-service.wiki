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

---

**OpenAPI-спецификация**

Полная спецификация ниже в формате OpenAPI 3.0.1 (YAML). Её можно открыть в [Swagger Editor](https://editor.swagger.io/), скопировав содержимое блока.

```yaml
openapi: 3.0.1
info:
  title: Bank Recommendation Service API
  description: |
    Микросервис рекомендаций банковских продуктов для банка «Стар».
    Предоставляет рекомендации клиентам, управляет динамическими правилами,
    ведёт статистику срабатываний и обслуживает management-запросы.
  version: 0.0.1-SNAPSHOT

servers:
  - url: http://localhost:8080
    description: Локальный сервер разработки

tags:
  - name: Recommendation
    description: Получение рекомендаций
  - name: Rule
    description: Управление динамическими правилами и статистикой
  - name: Management
    description: Управление кешами и информация о сборке

paths:
  /recommendation/{user_id}:
    get:
      tags: [Recommendation]
      summary: Получить рекомендации для клиента
      operationId: getRecommendations
      parameters:
        - name: user_id
          in: path
          required: true
          description: UUID пользователя банка
          schema:
            type: string
            format: uuid
          example: cd515076-5d8a-44be-930e-8d4fcb79f42d
      responses:
        '200':
          description: Успешный ответ (список может быть пустым)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecommendationResponse'
        '400':
          description: Некорректный UUID

  /rule:
    post:
      tags: [Rule]
      summary: Создать динамическое правило
      operationId: createRule
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RuleDto'
      responses:
        '200':
          description: Правило создано
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RuleDto'
        '400':
          description: Некорректное тело запроса
    get:
      tags: [Rule]
      summary: Получить список всех правил
      operationId: getAllRules
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RulesResponseDto'

  /rule/{id}:
    delete:
      tags: [Rule]
      summary: Удалить правило по id
      operationId: deleteRule
      parameters:
        - name: id
          in: path
          required: true
          description: ID правила
          schema:
            type: integer
            format: int64
          example: 1
      responses:
        '204':
          description: Правило удалено (статистика — каскадно)
        '404':
          description: Правило не найдено

  /rule/stats:
    get:
      tags: [Rule]
      summary: Статистика срабатываний всех правил
      description: Возвращает все правила, включая те, у которых count = 0.
      operationId: getRuleStats
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RuleStatsResponse'

  /management/clear-caches:
    post:
      tags: [Management]
      summary: Очистить все Caffeine-кеши
      operationId: clearCaches
      responses:
        '200':
          description: Кеши очищены

  /management/info:
    get:
      tags: [Management]
      summary: Информация о сборке сервиса
      operationId: getServiceInfo
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ServiceInfoResponse'

components:
  schemas:
    RecommendationDto:
      type: object
      required: [name, id, text]
      properties:
        name:
          type: string
          example: Invest 500
        id:
          type: string
          format: uuid
          example: 147f6a0f-3b91-413b-ab99-87f081d60d5a
        text:
          type: string
          example: Откройте свой путь к успеху...

    RecommendationResponse:
      type: object
      required: [user_id, recommendations]
      properties:
        user_id:
          type: string
          format: uuid
          example: cd515076-5d8a-44be-930e-8d4fcb79f42d
        recommendations:
          type: array
          items:
            $ref: '#/components/schemas/RecommendationDto'

    QueryDto:
      type: object
      required: [query, arguments, negate]
      properties:
        query:
          type: string
          enum:
            - USER_OF
            - ACTIVE_USER_OF
            - TRANSACTION_SUM_COMPARE
            - TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW
        arguments:
          type: array
          items:
            type: string
        negate:
          type: boolean
          example: false

    RuleDto:
      type: object
      required: [product_name, product_id, product_text, rule]
      properties:
        id:
          type: integer
          format: int64
          readOnly: true
          example: 1
        product_name:
          type: string
          example: Простой кредит
        product_id:
          type: string
          format: uuid
          example: ab138afb-f3ba-4a93-b74f-0fcee86d447f
        product_text:
          type: string
          example: Текст рекомендации
        rule:
          type: array
          items:
            $ref: '#/components/schemas/QueryDto'

    RulesResponseDto:
      type: object
      required: [data]
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/RuleDto'

    RuleStatsDto:
      type: object
      required: [rule_id, count]
      properties:
        rule_id:
          type: integer
          format: int64
          example: 1
        count:
          type: integer
          format: int64
          example: 5

    RuleStatsResponse:
      type: object
      required: [data]
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/RuleStatsDto'

    ServiceInfoResponse:
      type: object
      properties:
        name:
          type: string
          example: bank-recommendation-service
        version:
          type: string
          example: 0.0.1-SNAPSHOT
        buildTime:
          type: string
          example: '2026-10-01T03:00:00Z'
```