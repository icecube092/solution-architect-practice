# Спецификация сервиса ставок

## Границы сервиса

Сервис ставок - это [Auction Engine](diagrams/components.puml) как точка входа и оркестратор, плюс зависимые
`Bid scoring` и `Campaign`.

Зона ответственности: принять bid-request от DSP-партнёра, за 100 мс вернуть ставку с креативом или отказ от участия.

## Внешний API

`POST /openrtb/2.5/bid`, OpenRTB 2.5 поверх HTTPS, аутентификация по заголовку `X-API-Key`.

Коды ответа:

| Код   | Когда                                                                                            | Тело                    |
|-------|--------------------------------------------------------------------------------------------------|-------------------------|
| `200` | ставка рассчитана                                                                                | `BidResponse`           |
| `200` | участие невозможно: дедлайн истёк, цепь к зависимому сервису разомкнута, подходящих кампаний нет | `BidResponse` с `nobid` |
| `401` | невалидный или отсутствующий `X-API-Key`                                                         | -                       |
| `429` | превышен лимит запросов партнёра                                                                 | -                       |

Согласно стандарту OpenRTB 2.5 пример запроса от DSP такой:

```json
{
  "id": "req-849201",
  "at": 1,
  "tmax": 120,
  "cur": [
    "USD"
  ],
  "imp": [
    {
      "id": "imp-1",
      "bidfloor": 0.5,
      "bidfloorcur": "USD",
      "secure": 1,
      "banner": {
        "w": 300,
        "h": 250,
        "pos": 1
      }
    }
  ],
  "site": {
    "id": "site-12",
    "domain": "example.com",
    "page": "https://example.com",
    "publisher": {
      "id": "pub-5"
    }
  },
  "device": {
    "ua": "Mozilla/5.0 ...",
    "ip": "198.51.100.14",
    "devicetype": 4,
    "geo": {
      "country": "SRB",
      "lat": 44.8125,
      "lon": 20.4612
    }
  },
  "user": {
    "id": "usr-999"
  },
  "regs": {
    "coppa": 0
  }
}
```

ответ от сервиса ставок:

```json
{
  "id": "req-849201",
  "bidid": "bid-resp-7741",
  "cur": "USD",
  "seatbid": [
    {
      "seat": "dsp-seat-12",
      "bid": [
        {
          "id": "bid-1",
          "impid": "imp-1",
          "price": 1.25,
          "adid": "ad-450",
          "nurl": "https://rtb.adscale.io/win?auction_id=req-849201&bid=bid-1&cid=camp-90&ts=1766750400000&price=${AUCTION_PRICE}",
          "burl": "https://rtb.adscale.io/billing?auction_id=req-849201&bid=bid-1&cid=camp-90&ts=1766750400000&price=${AUCTION_PRICE}",
          "adm": "<a href=\"https://example.com\"><img src=\"https://example.com\" width=\"300\" height=\"250\"/></a>",
          "adomain": [
            "example.com"
          ],
          "cid": "camp-90",
          "crid": "creat-310",
          "w": 300,
          "h": 250
        }
      ]
    }
  ]
}
```

отказ от участия:

```json
{
  "id": "req-849201",
  "bidid": "bid-resp-7742",
  "nbr": 1
}
```

## Внутренний API

Контракт взаимодействия с Campaign service:

```protobuf
service Campaign {
    rpc GetApplicableCampaigns(GetApplicableCampaignsRequest) returns (GetApplicableCampaignsResponse);
}
```

Контракт взаимодействия с Bid scoring:

```protobuf
service BidScoring {
    rpc ScoreBids(ScoreBidsRequest) returns (ScoreBidsResponse);
}
```

## Приём уведомлений от партнёра

Эндпоинты обслуживает `Event Collector`.

| Эндпоинт       | Когда вызывается        | Ответ            |
|----------------|-------------------------|------------------|
| `GET /win`     | партнёр выиграл аукцион | `204 No Content` |
| `GET /billing` | креатив показан         | `204 No Content` |

Параметры в URL уведомления:

| Параметр     | Значение                                               |
|--------------|--------------------------------------------------------|
| `auction_id` | идентификатор bid-request                              |
| `bid`        | идентификатор ставки                                   |
| `cid`        | кампания, с бюджета которой списывается показ          |
| `ts`         | время аукциона в миллисекундах                         |
| `price`      | цена, партнёр подставляет её вместо `${AUCTION_PRICE}` |

Партнёр может вызвать URL повторно. Тип события, `auction_id` и `bid` однозначно определяют `event_id`, поэтому показ
не будет списан дважды. Подробнее - в [описании событий](../Task3/event-streaming.md#гарантии-доставки).

## Зависимости

| Зависимость            | Протокол        |
|------------------------|-----------------|
| `Campaign`             | gRPC            |
| `Bid scoring`          | gRPC            |
| `DSP Delivery Service` | gRPC            |
| `Auction queue`        | Kafka, producer |
