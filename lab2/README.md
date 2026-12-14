# ЛР2. Бронирование перелёта

[Задание 447](task.md) · [ADR-001. Оркестрация в Booking](ADR.md) · [Разбор выбора](decision.md)

Если место занято, Booking отменяет бронь сразу. При отказе банка сначала снимают резерв. Если после списания истёк резерв или Ticket отказал в выпуске билета, первым шагом будет возврат денег.

![Покупка билета и четыре причины отмены брони](diagrams/overview/booking.svg)

## Диаграммы

| Схема | Что показывает | PNG | PlantUML |
|---|---|---|---|
| Saga | какие действия компенсировать при каждом отказе | [Открыть](diagrams/saga/saga.png) | [Исходник](diagrams/plantuml/saga/saga.puml) |
| Sequence. Покупка | зачем закреплять место после оплаты | [Открыть](diagrams/sequence/sequence.png) | [Исходник](diagrams/plantuml/sequence/sequence.puml) |
| Sequence. Потеря ответа | как проверить списание и успеть закрепить место | [Открыть](diagrams/sequence/sequence-timeout.png) | [Исходник](diagrams/plantuml/sequence/sequence.puml) |
| Sequence. Отказ Ticket | когда можно снять резерв и отменить бронь | [Открыть](diagrams/sequence/sequence-refund.png) | [Исходник](diagrams/plantuml/sequence/sequence.puml) |
| State Machine | какие ответы меняют состояние Booking | [Открыть](diagrams/saga/state-machine.png) | [Исходник](diagrams/plantuml/saga/state-machine.puml) |

На схеме Saga «нет» означает окончательный отказ. При таймауте Booking остаётся на текущем шаге и запрашивает результат операции. В автомате внутри состояния указана команда, на стрелке указан результат.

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
