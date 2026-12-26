# Потоковая обработка событий

[Диаграмма топиков и потребителей](diagrams/event-streaming.puml)

Кластер Kafka: 3 брокера в разных зонах, режим KRaft. Очереди из TO-BE - это логические группы топиков одного кластера.

## Топики

| Топик                    | Очередь в TO-BE    | Producer                                   | Ключ          | Партиции | Хранение |
|--------------------------|--------------------|--------------------------------------------|---------------|----------|----------|
| `advertiser.campaign.v1` | `Advertiser queue` | `Advertiser Service`                       | `campaign_id` | 6        | compact  |
| `advertiser.bid.v1`      | `Advertiser queue` | `Advertiser Service`                       | `campaign_id` | 6        | compact  |
| `auction.completed.v1`   | `Auction queue`    | `Auction Engine`                           | `auction_id`  | 24       | 6 часов  |
| `ads.targeting.v1`       | `Ads queue`        | `Ad Server`                                | `user_id`     | 24       | 6 часов  |
| `delivery.win.v1`        | `Delivery queue`   | `Event Collector`                          | `campaign_id` | 12       | 7 дней   |
| `delivery.impression.v1` | `Delivery queue`   | `Event Collector`, `User Delivery Service` | `campaign_id` | 12       | 7 дней   |
| `delivery.click.v1`      | `Delivery queue`   | `User Delivery Service`                    | `campaign_id` | 12       | 7 дней   |
| `finance.budget.v1`      | новый              | `Financial Service`                        | `campaign_id` | 6        | compact  |

## Схема событий

Формат - Avro со Schema Registry, выбран из-за 18 000 событий в секунду и потребителей на разных языках. Внутри gRPC
остаётся protobuf.

Показ, `delivery.impression.v1`:

```json
{
  "type": "record",
  "name": "ImpressionRegistered",
  "namespace": "io.adscale.delivery.v1",
  "fields": [
    {
      "name": "event_id",
      "type": {
        "type": "string",
        "logicalType": "uuid"
      }
    },
    {
      "name": "auction_id",
      "type": "string"
    },
    {
      "name": "bid_id",
      "type": "string"
    },
    {
      "name": "campaign_id",
      "type": "string"
    },
    {
      "name": "creative_id",
      "type": [
        "null",
        "string"
      ],
      "default": null
    },
    {
      "name": "source",
      "type": {
        "type": "enum",
        "name": "Source",
        "symbols": [
          "UNKNOWN",
          "DSP",
          "DIRECT"
        ],
        "default": "UNKNOWN"
      }
    },
    {
      "name": "price_micros",
      "type": "long",
      "doc": "Сумма списания за показ, миллионные доли валюты"
    },
    {
      "name": "currency",
      "type": "string",
      "default": "USD"
    },
    {
      "name": "auction_ts",
      "type": {
        "type": "long",
        "logicalType": "timestamp-millis"
      }
    },
    {
      "name": "received_at",
      "type": {
        "type": "long",
        "logicalType": "timestamp-millis"
      }
    },
    {
      "name": "trace_id",
      "type": [
        "null",
        "string"
      ],
      "default": null
    }
  ]
}
```

Остаток бюджета, `finance.budget.v1`:

```json
{
  "type": "record",
  "name": "BudgetChanged",
  "namespace": "io.adscale.finance.v1",
  "fields": [
    {
      "name": "campaign_id",
      "type": "string"
    },
    {
      "name": "remaining_micros",
      "type": "long"
    },
    {
      "name": "spend_rate_micros_per_sec",
      "type": "long",
      "doc": "Средний расход за последние 5 минут"
    },
    {
      "name": "currency",
      "type": "string",
      "default": "USD"
    },
    {
      "name": "version",
      "type": "long"
    },
    {
      "name": "calculated_at",
      "type": {
        "type": "long",
        "logicalType": "timestamp-millis"
      }
    }
  ]
}
```

## Группы потребителей

| Группа           | Сервис               | Топики                                  | Действие                      |
|------------------|----------------------|-----------------------------------------|-------------------------------|
| `billing`        | `Financial Service`  | `delivery.impression`                   | списание бюджета              |
| `auction-budget` | `Auction server`     | `finance.budget`                        | обновление остатка в аукционе |
| `auction-config` | `Auction server`     | `advertiser.campaign`, `advertiser.bid` | обновление кампаний и ставок  |
| `ads-config`     | `Advertiser handler` | `advertiser.campaign`                   | обновление таргетинга         |
| `auction-stats`  | `Auction server`     | `auction.completed`                     | счётчики для темпа показов    |
| `ads-feedback`   | `Advertiser handler` | `ads.targeting`                         | обновление профилей           |
| `statistics`     | `Statistics Service` | `delivery.*`                            | пакетная вставка в ClickHouse |

## Политика хранения

| Топики                               | Политика          | Обоснование                                                                                                           |
|--------------------------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------|
| `delivery.*`                         | `delete`, 7 дней  | Повторное чтение после ошибки или восстановления ClickHouse из суточного бэкапа. Долгосрочное хранение - в ClickHouse |
| `auction.completed`, `ads.targeting` | `delete`, 6 часов | Нужны только для текущих счётчиков                                                                                    |
| `advertiser.*`, `finance.budget`     | `compact`         | Хранится последнее состояние каждой кампании, по нему можно заново построить `Campaign DB` и `Bid DB`                 |
| `*.dlq`                              | `delete`, 30 дней | Время на разбор                                                                                                       |
