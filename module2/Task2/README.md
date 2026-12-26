# RTB и интеграция с DSP

DSP-партнёр отправляет bid-request по OpenRTB 2.5 в API Gateway, тот передаёт его по gRPC в сервис ставок. Сервис отвечает ставкой с креативом или отказом от участия. Уведомления о выигрыше и показе обрабатываются отдельно от аукциона через Kafka.

| Документ                                 | Содержание                                                |
|------------------------------------------|-----------------------------------------------------------|
| [bidding-service.md](bidding-service.md) | границы, API и зависимости сервиса ставок                 |
| [api-gateway.md](api-gateway.md)         | функции API Gateway и выбор Envoy                         |
| [interaction.md](interaction.md)         | способы взаимодействия сервисов и их обоснование          |

Диаграммы:

- [компоненты Auction Engine](diagrams/components.puml)
- [обработка bid-request и win notice](diagrams/sequence.puml)

