# ЛР2. Бронирование перелёта

[Задание 447](task.md) · [ADR-001. Оркестрация в Booking](ADR.md) · [Разбор выбора](decision.md)

Если место занято, Booking отменяет бронь сразу. При отказе банка сначала снимают резерв. Если после списания истёк резерв или Ticket отказал в выпуске билета, первым шагом будет возврат денег.

![Покупка билета и четыре причины отмены брони](diagrams/overview/booking.svg)

## Диаграммы

| Схема | Что показывает | PNG | PlantUML |
|---|---|---|---|
| Saga | какие действия компенсировать при каждом отказе | [Открыть](diagrams/saga/saga.png) | [Исходник](diagrams/plantuml/saga/saga.puml) |
| Sequence. Покупка | успешный путь и четыре причины отмены | [Открыть](diagrams/sequence/sequence.png) | [Исходник](diagrams/plantuml/sequence/sequence.puml) |
| Sequence. Сверка оплаты | что делать, если Payment не ответил или платёж ещё в обработке | [Открыть](diagrams/sequence/sequence-timeout.png) | [Исходник](diagrams/plantuml/sequence/sequence.puml) |
| Sequence. Компенсация | как восстановить возврат и когда можно снять резерв | [Открыть](diagrams/sequence/sequence-refund.png) | [Исходник](diagrams/plantuml/sequence/sequence.puml) |
| State Machine | какие ответы меняют состояние Booking | [Открыть](diagrams/saga/state-machine.png) | [Исходник](diagrams/plantuml/saga/state-machine.puml) |

На схеме покупки `alt` разделяет варианты, `break` завершает текущий сценарий, а `ref` отсылает к отдельной диаграмме. Блок `opt` выполняется при указанном условии, а `loop` повторяет проверку результата.

- [Сверка оплаты (P7)](diagrams/sequence/sequence-timeout.png) возвращает управление в основной сценарий после `CAPTURED` или `NO_CHARGE`. Пока результат неизвестен, Booking остаётся в `PAYING`.
- [Компенсация (B7)](diagrams/sequence/sequence-refund.png) начинается при истечении оплаченного резерва или окончательном отказе Ticket. Если возврат не подтверждён, бронь остаётся в `REFUNDING`.

На схеме Saga «нет» означает окончательный отказ. В автомате внутри состояния указана команда, на стрелке указан результат.

## Материалы к защите

| Документ | Что в нём |
|---|---|
| [Основания решения](decision.md) | исходные условия, шесть вопросов об оркестрации, выбор транспорта и [код переходов](decision.md#код-переходов) |
| [ADR-001](ADR.md) | принятое решение, альтернативы и последствия |
| [Согласованность](consistency.md) | владельцы данных, границы транзакций, защита от повторов и условия завершения |
| [Отказы](failure-scenarios.md) | пять сценариев восстановления и проверки конкурентных запросов |

## Обновление PNG

```sh
cd lab2/diagrams &&
plantuml -charset UTF-8 -tpng -o "$PWD/sequence" plantuml/sequence/sequence.puml &&
plantuml -charset UTF-8 -tpng -o "$PWD/saga" plantuml/saga/*.puml
```

[Обзор покупки](diagrams/overview/booking.svg) и [срок резерва](diagrams/overview/reservation-deadline.svg) хранятся в SVG.
