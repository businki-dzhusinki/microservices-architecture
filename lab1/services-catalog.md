# Каталог микросервисов

Лабораторная работа №1, вариант 2225 - платформа сети кинотеатров.

Общие правила для всех сервисов:

- **Своя БД у каждого сервиса**. Сервисы не читают чужие таблицы.
- **Внешний API** - REST/JSON через API Gateway.
- **Внутренние синхронные вызовы** - gRPC.
- **События** публикуются в Kafka через Transactional Outbox: запись в БД и событие сохраняются одной транзакцией.
- **Потребители событий идемпотентны.** Повторно пришедшее событие отбрасывается по `eventId`.
- **Сервисы stateless.** Масштабирование горизонтальное в Kubernetes (HPA по CPU или RPS).

## Сводная таблица

В [указателе диаграмм уровня Component](diagrams/components.md) собраны схемы восьми микросервисов платформы.

| # | Сервис | Контекст | Тип поддомена | Владеет данными | Хранилище |
|---|---|---|---|---|---|
| 1 | Cinema Service | Cinema Network | Supporting | Cinema, Hall, Seat | PostgreSQL |
| 2 | Movie Catalog Service | Movie Catalog | Supporting | Movie | PostgreSQL + S3 |
| 3 | Schedule Service | Scheduling | Core | Session, Tariff | PostgreSQL + Redis |
| 4 | Seat Inventory Service | Booking | Core | SessionSeat | PostgreSQL + Redis |
| 5 | Ticketing Service | Booking | Core | Booking, Ticket | PostgreSQL |
| 6 | Payment Service | Payment | Supporting | Payment, Refund | PostgreSQL |
| 7 | Notification Service | Notification | Supporting | Notification, Template, Preference | PostgreSQL |
| 8 | Operation History Service | Operation History | Supporting | OperationRecord | ClickHouse + S3 |
| 9 | Identity & Access (Keycloak, готовый компонент) | Identity & Access | Generic | User, Role | БД Keycloak |

---

## 1. Cinema Service

```
Service: Cinema Service

Responsibility:
Справочник сети кинотеатров: кинотеатры, залы и схемы мест в залах (ряды, номера, категории мест, координаты на схеме). Открытие и закрытие кинотеатров и залов.

Owned Data:
Cinema
Hall
Seat

API:
GET  /cinemas?city=
GET  /cinemas/{id}
POST /cinemas (admin)
PUT  /cinemas/{id} (admin)
GET  /cinemas/{id}/halls
POST /cinemas/{id}/halls (admin)
GET  /halls/{id}/layout
PUT  /halls/{id}/layout (admin)
POST /halls/{id}/close (admin)

Dependencies:
Identity & Access (проверка JWT на gateway)

Communication:
Внешнее: REST через API Gateway
Внутреннее: Kafka (публикует изменения кинотеатров и залов)

Scalability:
Нагрузка в основном на чтение, записи редкие.
2–3 реплики, ответы GET кэшируются на API Gateway или CDN.
```

## 2. Movie Catalog Service

```
Service: Movie Catalog Service

Responsibility:
Карточки фильмов: название, описание, длительность, возрастной рейтинг, жанры, постеры, трейлеры. Публикация фильма в прокат и снятие с проката. Поиск по каталогу.

Owned Data:
Movie

API:
GET  /movies?query=&genre=&nowShowing=
GET  /movies/{id}
POST /movies (admin)
PUT  /movies/{id} (admin)
POST /movies/{id}/publish (admin)
POST /movies/{id}/archive (admin)

Dependencies:
S3 (медиафайлы), CDN

Communication:
Внешнее: REST через API Gateway
Внутреннее: Kafka (публикует изменения фильмов)

Scalability:
Одна из самых нагруженных точек по чтению (афиша), но данные почти статичны.
Горизонтальное масштабирование, кэш Redis и CDN, медиафайлы отдаются напрямую из CDN.
```

## 3. Schedule Service

```
Service: Schedule Service

Responsibility:
Расписание сеансов: какой фильм в каком зале и в какое время, тарифы по категориям мест. Проверяет, что сеансы в одном зале не пересекаются, фильм в прокате, а зал открыт. Перенос и отмена сеансов.

Owned Data:
Session
Tariff

API:
GET  /sessions?cinemaId=&movieId=&date=
GET  /sessions/{id}
POST /sessions (admin)
PUT  /sessions/{id} (admin, перенос)
POST /sessions/{id}/cancel (admin)

Dependencies:
Cinema Service и Movie Catalog Service - только асинхронно, через события

Communication:
Внешнее: REST через API Gateway
Внутреннее: Kafka (получает залы и фильмы, публикует изменения сеансов)

Scalability:
Нагрузка в основном на чтение (расписание на день и по кинотеатру).
Горизонтальное масштабирование, Redis-кэш расписаний, реплики PostgreSQL для чтения.
```

## 4. Seat Inventory Service

```
Service: Seat Inventory Service

Responsibility:
Состояние каждого места на каждом сеансе. Строит карту мест сеанса при его создании, удерживает места на время оплаты, фиксирует продажу, освобождает места. Гарантирует, что одно место не продаётся дважды.

Owned Data:
SessionSeat

API:
GET  /sessions/{sessionId}/seats
GET  /sessions/{sessionId}/seats/stream
gRPC HoldSeats(sessionId, seatIds, bookingId, ttl)
gRPC ConfirmSeats(bookingId)
gRPC ReleaseSeats(bookingId)
gRPC ReturnSeats(bookingId)

Dependencies:
Ticketing Service во время бронирования.

Communication:
Внешнее: REST через API Gateway (карта мест)
Внутреннее: gRPC (команды от Ticketing), Kafka (получает сеансы и схемы залов)

Scalability:
Горизонтальное масштабирование по RPS.
```

## 5. Ticketing Service

```
Service: Ticketing Service

Responsibility:
Покупка билетов: создание бронирования, покупка билетов, выпуск электронных билетов с подписанным QR-кодом, возврат билетов, отмена бронирований при отмене сеанса, проверка билета на входе в зал.

Owned Data:
Booking
Ticket
SagaState, Outbox

API:
POST /bookings
GET  /bookings/{id}
POST /bookings/{id}/cancel
GET  /users/me/tickets
GET  /tickets/{id} (билет с QR)
POST /tickets/{id}/refund
POST /tickets/validate (для контролёра)

Dependencies:
Seat Inventory Service (gRPC, синхронно)
Payment Service (gRPC, синхронно, с ключом идемпотентности)

Communication:
Внешнее: REST через API Gateway
Внутреннее: gRPC (вызывает Seat Inventory и Payment), Kafka (получает изменения сеансов от Schedule и результаты оплаты и возврата от Payment, публикует изменения броней и билетов)

Scalability:
Горизонтальное масштабирование по RPS.
PostgreSQL: основной узел + реплики для чтения, партиционирование таблиц Booking/Ticket по неделям; старые партиции архивируются.
```

## 6. Payment Service

На [диаграмме компонентов Payment Service](diagrams/c4-component.png) показан Anti-Corruption Layer (ACL) на границе с платёжным провайдером. Этот адаптер переводит команды оплаты и возврата в формат провайдера, а его ответы и webhook — в статусы Payment и Refund. Ticketing получает результаты в терминах платформы.

```
Service: Payment Service

Responsibility:
Приём оплаты и возвраты через внешнего платёжного провайдера. Идемпотентность платежей, обработка webhook. Данные карт не хранятся.

Owned Data:
Payment
Refund
IdempotencyKey, Outbox

API:
gRPC CreatePayment
gRPC GetPayment
gRPC CreateRefund
POST /webhooks/psp (внешний webhooks от провайдера)

Dependencies:
Внешний платёжный провайдер (HTTPS API + webhook)

Communication:
Внешнее: REST (webhook от провайдера, вызовы API провайдера)
Внутреннее: gRPC (вызовы от Ticketing), Kafka (публикует результаты оплаты и возвратов)

Scalability:
Горизонтальное масштабирование, circuit breaker на вызовы провайдера.
```

## 7. Notification Service

```
Service: Notification Service

Responsibility:
Отправка уведомлений по email, SMS и push: электронные билеты, напоминания о сеансе, отмена и перенос сеанса, чеки о возврате. Шаблоны, предпочтения пользователя по каналам, повторные попытки, DLQ.

Owned Data:
Notification
NotificationTemplate
NotificationPreference

API:
GET /users/me/notifications
GET /users/me/notification-preferences
PUT /users/me/notification-preferences
PUT /templates/{id} (admin)

Dependencies:
Ticketing Service, Schedule Service и Payment Service (события через Kafka)
Внешние провайдеры email, SMS и push

Communication:
Внешнее: REST через API Gateway (настройки уведомлений)
Внутреннее: Kafka (Ticketing сообщает о выпуске и возврате билетов, Schedule — о переносе и отмене сеансов, Payment — о результате возврата денег)

Scalability:
Асинхронные воркеры, масштабирование по отставанию потребителя Kafka.
Отказ сервиса не влияет на продажи: события дождутся в Kafka.
```

## 8. Operation History Service

```
Service: Operation History Service

Responsibility:
Хранит историю операций отдельно от транзакционных данных: покупки, оплаты, возвраты. Отдаёт историю операций пользователю и журнал аудита администраторам. Записи только добавляются.

Owned Data:
OperationRecord

API:
GET /users/me/history?from=&to=
GET /admin/audit?aggregateType=&aggregateId=&from=&to=
GET /admin/reports/sales?cinemaId=&from=&to=

Dependencies:
Kafka

Communication:
Внешнее: REST через API Gateway (история и аудит)
Внутреннее: Kafka (получает события о покупках, оплатах и возвратах от Ticketing и Payment)

Scalability:
Число потребителей = числу партиций топиков. ClickHouse-кластер
с шардированием и секционированием по месяцу; данные старше 3 лет переносятся в S3 (охлаждение данных).
```
