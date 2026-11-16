# Каталог микросервисов

Лабораторная работа №1, вариант 2225 — платформа сети кинотеатров.

Общие правила для всех сервисов:

- **Своя БД у каждого сервиса** (database per service). Чужие таблицы никто не читает.
- **Внешний API** — REST/JSON через API Gateway, с версией в пути (`/api/v1/...`).
- **Внутренние синхронные вызовы** — gRPC или REST. У каждого вызова есть таймаут, повторные попытки с экспоненциальной задержкой и circuit breaker.
- **События** публикуются в Kafka через Transactional Outbox: запись в БД и событие сохраняются одной транзакцией. Схемы событий (Avro) хранятся в Schema Registry с режимом совместимости `BACKWARD`.
- **Потребители событий идемпотентны.** Повторно пришедшее событие отбрасывается по `eventId`.
- **Сервисы stateless.** Масштабирование горизонтальное в Kubernetes (HPA по CPU, RPS или отставанию потребителя Kafka).

## Сводная таблица

| # | Сервис | Контекст | Тип поддомена | Владеет данными | Хранилище |
|---|---|---|---|---|---|
| 1 | Cinema Service | Cinema Network | Supporting | Cinema, Hall, Seat | PostgreSQL |
| 2 | Movie Catalog Service | Movie Catalog | Supporting | Movie | PostgreSQL + S3 |
| 3 | Schedule Service | Scheduling | Core | Session, Tariff | PostgreSQL + Redis |
| 4 | Seat Inventory Service | Booking | Core | SessionSeat | PostgreSQL (шарды) + Redis |
| 5 | Ticketing Service | Booking | Core | Booking, Ticket | PostgreSQL |
| 6 | Payment Service | Payment | Generic | Payment, Refund | PostgreSQL |
| 7 | Notification Service | Notification | Generic | Notification, Template, Preference | PostgreSQL |
| 8 | Operation History Service | Operation History | Supporting | OperationRecord | ClickHouse + S3 |

Готовые компоненты платформы (сопровождает команда DevOps): API Gateway (Envoy / Kong), Identity Provider (Keycloak), Apache Kafka + Schema Registry, Redis, PostgreSQL, ClickHouse, Kubernetes, стек наблюдаемости (OpenTelemetry, Prometheus, Grafana, Loki, Tempo).

---

## 1. Cinema Service

```
Service: Cinema Service

Responsibility:
Справочник сети кинотеатров: кинотеатры, залы и схемы мест в залах
(ряды, номера, категории мест, координаты на схеме).
Открытие и закрытие кинотеатров и залов.

Owned Data:
Cinema
Hall
Seat (физическое место в зале)

API:
GET  /cinemas?city=
GET  /cinemas/{id}
POST /cinemas                      (admin)
PUT  /cinemas/{id}                 (admin)
GET  /cinemas/{id}/halls
POST /cinemas/{id}/halls           (admin)
GET  /halls/{id}/layout
PUT  /halls/{id}/layout            (admin)
POST /halls/{id}/close             (admin)

Events (publishes):
CinemaOpened, CinemaClosed, HallCreated, HallLayoutChanged, HallClosed

Events (consumes):
—

Dependencies:
Identity Provider (проверка JWT на gateway)

Communication:
REST (внешний API) + Kafka (публикация событий)

Scalability:
Нагрузка в основном на чтение, записи редкие (администрирование).
2–3 реплики, ответы GET кэшируются на API Gateway или CDN (TTL — минуты).
```

## 2. Movie Catalog Service

```
Service: Movie Catalog Service

Responsibility:
Карточки фильмов: название, описание, длительность, возрастной рейтинг,
жанры, постеры, трейлеры. Публикация фильма в прокат и снятие с проката.
Поиск по каталогу.

Owned Data:
Movie

API:
GET  /movies?query=&genre=&nowShowing=
GET  /movies/{id}
POST /movies                       (admin)
PUT  /movies/{id}                  (admin)
POST /movies/{id}/publish          (admin)
POST /movies/{id}/archive          (admin)

Events (publishes):
MoviePublished, MovieUpdated, MovieArchived

Events (consumes):
—

Dependencies:
S3 (медиафайлы), CDN

Communication:
REST + Kafka

Scalability:
Одна из самых нагруженных точек по чтению (афиша), но данные почти статичны.
Горизонтальное масштабирование, кэш Redis и CDN, постеры отдаются напрямую из CDN.
```

## 3. Schedule Service

```
Service: Schedule Service

Responsibility:
Расписание сеансов: какой фильм в каком зале и в какое время, тарифы
по категориям мест. Проверяет, что сеансы в одном зале не пересекаются,
фильм в прокате, а зал открыт. Перенос и отмена сеансов.

Owned Data:
Session
Tariff (цена по категориям мест для сеанса)
локальные проекции: HallRef (id, cinemaId, status, вместимость),
                    MovieRef (id, title, duration, ageRating)

API:
GET  /sessions?cinemaId=&movieId=&date=
GET  /sessions/{id}
POST /sessions                     (admin)
PUT  /sessions/{id}                (admin, перенос)
POST /sessions/{id}/cancel         (admin)

Events (publishes):
SessionScheduled, SessionRescheduled, SessionCancelled

Events (consumes):
HallCreated, HallClosed, HallLayoutChanged (из Cinema Service)
MoviePublished, MovieUpdated, MovieArchived (из Movie Catalog Service)

Dependencies:
Cinema Service и Movie Catalog Service — только асинхронно, через события

Communication:
REST + Kafka

Scalability:
Нагрузка в основном на чтение (расписание на день и по кинотеатру).
Горизонтальное масштабирование, Redis-кэш расписаний, реплики PostgreSQL для чтения.
```

## 4. Seat Inventory Service

```
Service: Seat Inventory Service

Responsibility:
Состояние каждого места на каждом сеансе: FREE / HELD / SOLD / BLOCKED.
Строит карту мест сеанса при его создании, удерживает места на время
оплаты (TTL 15 мин), фиксирует продажу, освобождает места.
Гарантирует, что одно место не продаётся дважды. См. ADR-001.

Owned Data:
SessionSeat (session_id, seat_id, row, number, category, status,
             booking_id, hold_expires_at, version)
локальная проекция: HallLayout (снимок схемы зала)

API:
GET  /sessions/{sessionId}/seats           (внешний, карта мест)
GET  /sessions/{sessionId}/seats/stream    (SSE, обновления карты)
gRPC HoldSeats(sessionId, seatIds, bookingId, ttl)   (внутренний)
gRPC ConfirmSeats(bookingId)
gRPC ReleaseSeats(bookingId)
gRPC ReturnSeats(bookingId)                 (возврат билета)

Events (publishes):
SeatsHeld, SeatsReleased, SeatsSold, SeatsReturned

Events (consumes):
HallLayoutChanged (из Cinema Service)
SessionScheduled, SessionRescheduled, SessionCancelled (из Schedule Service)

Dependencies:
Нет синхронных зависимостей. Его вызывает Ticketing Service.

Communication:
REST (карта мест) + gRPC (команды от Ticketing) + Kafka

Scalability:
Самый нагруженный сервис продаж (~2 500 RPS в пике).
Stateless, горизонтально по RPS; PostgreSQL шардирован по session_id;
карты мест кэшируются в Redis Cluster (TTL 1–2 с);
на премьеры — виртуальная очередь на API Gateway.
```

## 5. Ticketing Service

```
Service: Ticketing Service

Responsibility:
Покупка билетов: создание бронирования, оркестрация саги покупки
(удержание мест → оплата → подтверждение → выпуск билетов),
выпуск электронных билетов с подписанным QR-кодом, возврат билетов,
отмена бронирований при отмене сеанса, проверка билета на входе в зал.

Owned Data:
Booking (бронирование / заказ: пользователь, сеанс, места, сумма, статус)
Ticket (билет: место, цена, QR-токен, статус ISSUED / USED / REFUNDED)
SagaState, Outbox
локальная проекция: SessionSnapshot (время, зал, фильм, тарифы, статус)

API:
POST /bookings                      {sessionId, seatIds, contact}
GET  /bookings/{id}
POST /bookings/{id}/cancel
GET  /users/me/tickets
GET  /tickets/{id}                  (билет с QR)
POST /tickets/{id}/refund
POST /tickets/validate              {qrToken}   (контролёр)

Events (publishes):
BookingCreated, BookingConfirmed, BookingExpired, BookingCancelled,
BookingSessionChanged, TicketIssued, TicketRefunded, TicketUsed

Events (consumes):
SessionScheduled, SessionRescheduled, SessionCancelled (из Schedule Service)
PaymentSucceeded, PaymentFailed, RefundCompleted, RefundFailed (из Payment Service)

Dependencies:
Seat Inventory Service (gRPC, синхронно)
Payment Service (REST, синхронно, с Idempotency-Key)

Communication:
REST + gRPC + Kafka

Scalability:
~500 RPS бронирований в пике. Горизонтальное масштабирование (stateless),
PostgreSQL: основной узел + реплики для чтения, секционирование
таблиц Booking/Ticket по месяцу сеанса; старые секции архивируются.
```

## 6. Payment Service

```
Service: Payment Service

Responsibility:
Приём оплаты и возвраты через внешнего платёжного провайдера.
Изолирует остальную систему от API провайдера (Anticorruption Layer).
Идемпотентность платежей, обработка webhook, ежедневная сверка
с провайдером. Данные карт не хранятся: ввод на стороне провайдера,
поэтому PCI DSS касается минимальной части системы.

Owned Data:
Payment (bookingId, сумма, статус, id платежа у провайдера)
Refund
IdempotencyKey, Outbox

API:
POST /payments                      Idempotency-Key  {bookingId, amount, returnUrl}
GET  /payments/{id}
POST /payments/{id}/refunds         Idempotency-Key  {amount}
POST /webhooks/psp                  (от провайдера, проверка подписи)

Events (publishes):
PaymentSucceeded, PaymentFailed, RefundCompleted, RefundFailed

Events (consumes):
—

Dependencies:
Внешний платёжный провайдер (HTTPS API + webhook)

Communication:
REST + Kafka

Scalability:
~200 RPS в пике, ограничено лимитами провайдера.
Горизонтальное масштабирование, circuit breaker на вызовы провайдера,
возможность подключить второго провайдера через тот же ACL.
```

## 7. Notification Service

```
Service: Notification Service

Responsibility:
Отправка уведомлений по email, SMS и push: электронные билеты,
напоминания о сеансе, отмена и перенос сеанса, чеки о возврате.
Шаблоны, предпочтения пользователя по каналам, повторные попытки, DLQ.

Owned Data:
Notification (получатель, канал, шаблон, статус доставки, попытки)
NotificationTemplate
NotificationPreference

API:
GET /users/me/notifications
GET /users/me/notification-preferences
PUT /users/me/notification-preferences
PUT /templates/{id}                 (admin)

Events (publishes):
NotificationSent, NotificationFailed

Events (consumes):
TicketIssued, BookingExpired, BookingCancelled, BookingSessionChanged,
TicketRefunded (из Ticketing Service)
RefundCompleted (из Payment Service)

Dependencies:
Email / SMS провайдеры, FCM / APNs — через адаптеры (ACL)

Communication:
Kafka (основной вход) + REST (настройки)

Scalability:
Асинхронные обработчики (workers), масштабирование по отставанию потребителя Kafka.
Отказ сервиса не влияет на продажи: события дождутся в Kafka.
```

## 8. Operation History Service

```
Service: Operation History Service

Responsibility:
Хранит историю всех операций отдельно от транзакционных данных
(ограничение варианта): покупки, оплаты, возвраты, изменения расписания,
действия администраторов. Отдаёт историю операций пользователю и журнал
аудита администраторам. Записи только добавляются (append-only).

Owned Data:
OperationRecord (eventId, eventType, aggregateType, aggregateId,
                 userId, cinemaId, payload, occurredAt)

API:
GET /users/me/history?from=&to=
GET /admin/audit?aggregateType=&aggregateId=&from=&to=
GET /admin/reports/sales?cinemaId=&from=&to=

Events (publishes):
—

Events (consumes):
все доменные события из всех топиков (*.events)

Dependencies:
Kafka

Communication:
Kafka (запись) + REST (чтение)

Scalability:
Число потребителей = числу партиций топиков. ClickHouse-кластер
с шардированием и секционированием по месяцу; ReplacingMergeTree по eventId
для дедупликации; данные старше 3 лет переносятся в S3 (холодный архив).
```

---

## Топики Kafka (Published Language)

| Топик | Производитель | Ключ партиции | Основные события | Потребители |
|---|---|---|---|---|
| `cinema.events` | Cinema | `hallId` | CinemaOpened/Closed, HallCreated, HallLayoutChanged, HallClosed | Schedule, Seat Inventory, History |
| `catalog.events` | Movie Catalog | `movieId` | MoviePublished, MovieUpdated, MovieArchived | Schedule, History |
| `schedule.events` | Schedule | `sessionId` | SessionScheduled, SessionRescheduled, SessionCancelled | Seat Inventory, Ticketing, History |
| `seat-inventory.events` | Seat Inventory | `sessionId` | SeatsHeld, SeatsReleased, SeatsSold, SeatsReturned | History, SSE-обновления карты мест |
| `ticketing.events` | Ticketing | `bookingId` | Booking*, Ticket* | Notification, History |
| `payment.events` | Payment | `bookingId` | PaymentSucceeded/Failed, RefundCompleted/Failed | Ticketing, Notification, History |
| `notification.events` | Notification | `notificationId` | NotificationSent, NotificationFailed | History |

Общий формат события (конверт):

```json
{
  "eventId": "8a4c…",
  "eventType": "TicketIssued",
  "eventVersion": 1,
  "occurredAt": "2026-11-16T18:05:12Z",
  "producer": "ticketing-service",
  "aggregateType": "Booking",
  "aggregateId": "b-102938",
  "correlationId": "saga-77f1…",
  "payload": { "...": "..." }
}
```
