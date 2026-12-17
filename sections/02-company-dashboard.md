# 2. Dashboard — оставшиеся требования

Метод `company.dashboard` описан в разделе «API Fullio → Компания» (`/api/company#company-dashboard`).

## Дополнения к сводке

- Добавить в `billing` [суммы невыставленных услуг](10-billing.md#невыставленные-услуги) с НДС по валютам.
- Согласовать порог низкого остатка для `products.low_stock`.

## 2.3. `dashboard.attention`

Поддерживает `filter.type`, `pagination`. Типы: `product`, `inbound`, `order`, `problem`, `invoice`.

```json
{
  "result": {
    "attention": [
      {
        "id": "problem:301",
        "type": "problem",
        "priority": "high",
        "title": "Проблема при приёмке поставки SUPPLY-9001",
        "description": "Недостача 4 единиц",
        "entity": {
          "type": "problem",
          "id": 301
        },
        "required_action": "respond",
        "due_at": "2026-08-20T12:00:00Z",
        "created_at": "2026-08-18T09:00:00Z"
      }
    ],
    "pagination": {
      "next_cursor": null,
      "has_more": false
    }
  }
}
```

`priority`: `low`, `normal`, `high`, `urgent`.

## 2.4. `dashboard.activity`

Возвращает клиентские события: создание и изменение статуса товара, поставки, заказа, проблемы или счёта. Внутренние складские детали и пользователи склада не раскрываются.

Поддерживает `filter.type`, `filter.created_from`, `filter.created_to`, `pagination`.

```json
{
  "result": {
    "activity": [
      {
        "id": 90001,
        "type": "inbound.status_changed",
        "title": "Поставка принята",
        "entity": {
          "type": "inbound",
          "id": 701
        },
        "created_at": "2026-08-18T09:15:00Z"
      }
    ],
    "pagination": {
      "next_cursor": null,
      "has_more": false
    }
  }
}
```
