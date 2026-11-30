# ЛР1. Сеть кинотеатров

[Задание 2225](https://guest-ivisaev-lab-generator.cloud.cosm-lab.science/?variant=2225) · [Каталог сервисов](services-catalog.md) · [ADR-001. История операций](adr/ADR-001-operation-history.md)

## Диаграммы

| Схема | Что показывает | PNG | PlantUML |
|---|---|---|---|
| C1. Контекст системы | Зрителя, сотрудников, платформу и внешние системы | [Открыть](diagrams/c4/c1-system-context.png) | [Исходник](diagrams/plantuml/c4/c1-system-context.puml) |
| C2. Контейнеры | Сервисы, их БД, Kafka и связи между ними | [Открыть](diagrams/c4/c2-containers.png) | [Исходник](diagrams/plantuml/c4/c2-containers.puml) |
| C3. Компоненты | Устройство одного сервиса | [Список схем](#c3-компоненты-сервисов) | [Папка исходников](diagrams/plantuml/c4/c3-components/) |
| Context Map (DDD) | Предметные контексты и обмен между ними | [Открыть](diagrams/context-map.png) | [Исходник](diagrams/plantuml/context-map.puml) |

## C3. Компоненты сервисов

У платформы восемь микросервисов. На каждой схеме C3 показаны компоненты одного сервиса и его зависимости.

| Сервис | PNG | PlantUML |
|---|---|---|
| Cinema Service | [Открыть](diagrams/c4/c3-components/cinema.png) | [Исходник](diagrams/plantuml/c4/c3-components/cinema.puml) |
| Movie Catalog Service | [Открыть](diagrams/c4/c3-components/movie-catalog.png) | [Исходник](diagrams/plantuml/c4/c3-components/movie-catalog.puml) |
| Schedule Service | [Открыть](diagrams/c4/c3-components/schedule.png) | [Исходник](diagrams/plantuml/c4/c3-components/schedule.puml) |
| Seat Inventory Service | [Открыть](diagrams/c4/c3-components/seat-inventory.png) | [Исходник](diagrams/plantuml/c4/c3-components/seat-inventory.puml) |
| Ticketing Service | [Открыть](diagrams/c4/c3-components/ticketing.png) | [Исходник](diagrams/plantuml/c4/c3-components/ticketing.puml) |
| Payment Service | [Открыть](diagrams/c4/c3-components/payment.png) | [Исходник](diagrams/plantuml/c4/c3-components/payment.puml) |
| Notification Service | [Открыть](diagrams/c4/c3-components/notification.png) | [Исходник](diagrams/plantuml/c4/c3-components/notification.puml) |
| Operation History Service | [Открыть](diagrams/c4/c3-components/operation-history.png) | [Исходник](diagrams/plantuml/c4/c3-components/operation-history.puml) |

## Обновление PNG

Выполните из `lab1/diagrams` после правок в `plantuml/`.

```sh
plantuml -tpng -o "$PWD" plantuml/context-map.puml
plantuml -tpng -o "$PWD/c4" plantuml/c4/*.puml
plantuml -tpng -o "$PWD/c4/c3-components" plantuml/c4/c3-components/*.puml
```
