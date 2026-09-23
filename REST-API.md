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

## Эндпоинт: создание динамического правила

**Запрос**:
`POST /rule`

**Тело запроса** (JSON):
```json
{
    "product_name": "Простой кредит",
    "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
    "product_text": "Текст рекомендации",
    "rule": [
        {
            "query": "USER_OF",
            "arguments": ["CREDIT"],
            "negate": true
        },
        {
            "query": "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW",
            "arguments": ["DEBIT", ">"],
            "negate": false
        },
        {
            "query": "TRANSACTION_SUM_COMPARE",
            "arguments": ["DEBIT", "DEPOSIT", ">", "100000"],
            "negate": false
        }
    ]
}

