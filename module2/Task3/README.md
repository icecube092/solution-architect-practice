# Данные, масштабирование и отказоустойчивость

| Документ                                     | Содержание                                                |
|----------------------------------------------|-----------------------------------------------------------|
| [database-strategy.md](database-strategy.md) | выбор базы данных и владение данными                      |
| [scaling.md](scaling.md)                     | репликация, шардирование, read replicas, CQRS, этапы      |
| [caching.md](caching.md)                     | что кешируем, размещение Redis, TTL, инвалидация, прогрев |
| [event-streaming.md](event-streaming.md)     | топики Kafka, схемы событий, consumer groups, хранение    |
| [fault-tolerance.md](fault-tolerance.md)     | RPO/RTO, резервное копирование, 12 факторов               |

Диаграммы:

- [хранилища и потоки данных](diagrams/data-stores.puml)
- [топики и потребители Kafka](diagrams/event-streaming.puml)
- [обновление, чтение и прогрев кеша](diagrams/cache-sequence.puml)
