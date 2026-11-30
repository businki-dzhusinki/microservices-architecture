# Каталог микросервисов сети кинотеатров

[ЛР1, вариант 2225](README.md) · [Диаграммы](README.md#диаграммы)

Каждый сервис владеет своей БД. Клиенты используют REST/JSON через Envoy. Envoy проверяет JWT на пользовательских маршрутах. Сервисы вызывают друг друга по gRPC и обмениваются событиями через Kafka.

Сервис сохраняет изменение и событие в одной транзакции при помощи Transactional Outbox. Kafka доставляет события по модели at-least-once. Повторы сохраняют `eventId` и не меняют бизнес-состояние ещё раз.

| Сервис | Контекст | Поддомен | Данные | Хранилище |
|---|---|---|---|---|
| Cinema Service | Cinema Network | Supporting | Cinema, Hall, Seat | PostgreSQL |
| Movie Catalog Service | Movie Catalog | Supporting | Movie | PostgreSQL, S3, кэш Redis |
| Schedule Service | Scheduling | Core | Session, Tariff | PostgreSQL, кэш Redis |
| Seat Inventory Service | Booking | Core | SessionSeat | PostgreSQL, кэш Redis |
| Ticketing Service | Booking | Core | Booking, Ticket, SagaState | PostgreSQL |
| Payment Service | Payment | Generic | Payment, Refund, IdempotencyKey | PostgreSQL |
| Notification Service | Notification | Generic | Notification, NotificationTemplate, NotificationPreference | PostgreSQL |
| Operation History Service | Operation History | Supporting | OperationRecord | ClickHouse с холодным томом S3 |
| Keycloak | Identity & Access | Generic | User, Role | БД Keycloak |

## Обоснование декомпозиции

- Cinema хранит схему зала. Seat Inventory хранит доступность каждого места на сеансе. Schedule получает залы и фильмы через Kafka и может выкатывать изменения расписания отдельно от справочников.
- Seat Inventory обслуживает чтение карты и конкурентное удержание мест. Ticketing ведёт покупки и возвраты. Раздельные сервисы позволяют масштабировать эти нагрузки по отдельности. Для покупки нужна сага с компенсациями.
- Payment инкапсулирует работу с провайдером. Ticketing завершает покупку без ожидания уведомления и записи в историю.

| Вариант | Что выигрываем | Цена |
|---|---|---|
| Отдельные Schedule, Seat Inventory и Ticketing | Независимые релизы и масштабирование | Сага для покупки и возврата |
| Объединить Seat Inventory и Ticketing | Подтверждение мест и выпуск билетов в одной транзакции | Общий релиз и масштабирование для карты и покупок |
| Объединить Schedule, Seat Inventory и Ticketing | Отмена сеанса и закрытие продаж в одной БД | Отказ затрагивает и расписание, и продажи |

## Правила покупки и возврата

1. Seat Inventory фиксирует схему мест при создании сеанса. PostgreSQL хранит состояние `(sessionId, seatId)`, Redis обслуживает чтение карты. Inventory удерживает весь набор мест одной транзакцией или отклоняет запрос.
2. Один `bookingId` соответствует одному удержанию. Повтор `HoldSeats` не продлевает TTL. Inventory атомарно проверяет владельца удержания, состояние `HELD` и срок перед подтверждением. Повтор возвращает результат той же операции.
3. Ticketing фиксирует цену и валюту каждого билета на срок удержания. Он сохраняет `SagaState` до внешних команд, удерживает места, создаёт платёж, после подтверждения оплаты фиксирует продажу мест и выпускает билеты. Запросы создания брони, отмены и возврата принимают `Idempotency-Key`. При таймауте Ticketing продолжает сохранённую сагу с тем же идентификатором операции.
4. Если оплата прошла, а места подтвердить нельзя, Ticketing запускает возврат денег и оставляет билет невыпущенным. При сбое возврата сага сохраняет состояние для повторной попытки.
5. Получив отмену сеанса, Ticketing блокирует новые брони, отменяет неоплаченные и возвращает деньги за оплаченные билеты и поздние оплаты. Пока событие в пути, покупка может завершиться. Перенос меняет дату и время. Зал и места сохраняются, билет даёт право на возврат.
6. При возврате отдельного билета Ticketing одной транзакцией проверяет, что билет действителен и не использован, и переводит его в `REFUND_PENDING`. Пока провайдер обрабатывает возврат, билет закрыт для прохода, место занято. После подтверждения Ticketing ставит `REFUNDED` и вызывает `ReturnSeats` для этого места. При сбое повторяет команду с тем же `refundOperationId`.
7. При входе Ticketing проверяет подпись QR и сеанс. Проверку статуса билета и отметку об использовании он проводит в одной транзакции на основном узле БД.

## Оценка нагрузки

Принимаем 10 000 RPS и среднее время ответа 200 мс. По закону Литтла это `10 000 × 0,2 = 2 000` запросов в обработке и очереди. Генератор не расшифровывает «10 млн», в расчётах эту величину не используем.

- Для каждого сервиса считаем свой поток с учётом кэша и внутренних вызовов. Оценка реплик `ceil(RPS_service / (RPS_replica × u))`. Пропускную способность реплики измеряем нагрузочным тестом, коэффициент `0 < u < 1` задаёт запас.
- Число активных удержаний оцениваем как частоту успешных удержаний, умноженную на их среднюю длительность. Долгие соединения SSE считаем отдельно.
- При одной покупке на 100 запросов и трёх событиях на покупку получаем `300 событий/с`. При 1 кБ на запись это `25,92 ГБ/сутки` без сжатия, индексов и реплик. Возвраты и прочие операции добавляют свой поток.
- За час простоя History накопится `1,08 млн событий`. При обработке 600 событий/с и притоке 300 событий/с сервис разберёт очередь за час. Retention Kafka должен покрывать простой и разбор очереди с запасом. Для Outbox считаем поток каждого источника.

## Риски и эксплуатация

- Потребители могут получить дубли и события от разных источников в разном порядке. Проекции сверяют версии состояния. `eventId` защищает от повторной обработки одного события.
- Шардирование по `sessionId` держит места одного сеанса в одном шарде. Популярный сеанс концентрирует записи на этом шарде.
- Сбой Inventory или Payment мешает завершить покупку. Афиша и расписание обслуживают свои запросы. Таймауты и circuit breaker ограничивают ожидание ответа.
- Команды сервисов отвечают за бизнес-правила и совместимые изменения API, событий и миграций. Команда DevOps сопровождает инфраструктуру. Реплики приложений масштабируем через Kubernetes HPA по CPU или RPS.

## 1. Cinema Service

Управляет кинотеатрами, залами и схемами мест. Публикует изменения залов и схем для Schedule и Seat Inventory через Kafka. Кэшируем публичные GET на Gateway или CDN.

```text
GET  /cinemas?city=
GET  /cinemas/{id}
POST /cinemas (admin)
PUT  /cinemas/{id} (admin)
GET  /cinemas/{id}/halls
POST /cinemas/{id}/halls (admin)
GET  /halls/{id}/layout
PUT  /halls/{id}/layout (admin)
POST /halls/{id}/close (admin)
```

## 2. Movie Catalog Service

Ведёт карточки фильмов и их статус в прокате. Публикует изменения для Schedule через Kafka. Кладёт постеры и трейлеры в S3 и отдаёт их через CDN. Redis обслуживает повторные чтения каталога.

```text
GET  /movies?query=&genre=&nowShowing=
GET  /movies/{id}
POST /movies (admin)
PUT  /movies/{id} (admin)
POST /movies/{id}/publish (admin)
POST /movies/{id}/archive (admin)
```

## 3. Schedule Service

Ведёт сеансы и тарифы по категориям мест. Получает залы и фильмы через Kafka. Проверяет статус зала и фильма по локальной проекции, а пересечения сеансов защищает ограничением в БД. Публикует сеансы, цены, переносы и отмены. Чтение обслуживает Redis-кэш, при необходимости добавляем реплики PostgreSQL.

```text
GET  /sessions?cinemaId=&movieId=&date=
GET  /sessions/{id}
POST /sessions (admin)
PUT  /sessions/{id} (admin, перенос времени)
POST /sessions/{id}/cancel (admin)
```

## 4. Seat Inventory Service

Получает сеансы от Schedule и схемы залов от Cinema через Kafka. Отдаёт карту мест и её обновления по SSE. Принимает команды от Ticketing по gRPC, обновляет состояние в PostgreSQL и публикует изменения мест через Kafka. Масштабирование проверяем по RPS, числу SSE-соединений и нагрузке на популярные сеансы.

```text
GET  /sessions/{sessionId}/seats
GET  /sessions/{sessionId}/seats/stream
gRPC HoldSeats(sessionId, seatIds, bookingId, ttl)
gRPC ConfirmSeats(bookingId)
gRPC ReleaseSeats(bookingId)
gRPC ReturnSeats(bookingId, seatIds, refundOperationId)
```

## 5. Ticketing Service

Ведёт брони, покупку, возврат и проверку билетов с QR. Вызывает Seat Inventory и Payment по gRPC. Хранит локальную проекцию сеансов и тарифов из событий Schedule. Получает результаты оплат и возвратов от Payment через Kafka. Публикует события броней и билетов. Реплики PostgreSQL обслуживают чтение без критичных к задержке проверок.

```text
POST /bookings
GET  /bookings/{id}
POST /bookings/{id}/cancel
GET  /users/me/tickets
GET  /tickets/{id}
POST /tickets/{id}/refund
POST /tickets/validate (контролёр)
```

## 6. Payment Service

В модели ЛР для российского рынка используем ЮKassa, для подключённых зарубежных рынков используем Stripe. Payment берёт провайдера и аккаунт из настроек кинотеатра и сохраняет их в платеже до вызова провайдера. Статус и возврат идут через тот же аккаунт и по внешнему ID платежа. Для покупки нескольких билетов доступны способы оплаты с частичным возвратом. [Stripe](https://stripe.com/global) · [Способы оплаты ЮKassa](https://yookassa.ru/developers/payment-acceptance/getting-started/payment-methods)

Envoy передаёт исходное тело и заголовки в Payment по двум маршрутам вебхуков, без пользовательского JWT. В ACL адаптер Stripe проверяет подпись по исходному телу, адаптер ЮKassa сверяет статус через API аккаунта из платежа. [ACL](diagrams/c4/c3-components/payment.png) переводит проверенный результат в `Payment` и `Refund`. Payment сопоставляет внешний ID со своим платежом, игнорирует повторы и устаревшие переходы, публикует принятую смену состояния в Kafka. Данные карт остаются у провайдеров. [Stripe webhooks](https://docs.stripe.com/webhooks) · [Уведомления ЮKassa](https://yookassa.ru/developers/using-api/webhooks)

После таймаута Payment сверяет статус у выбранного провайдера. Повтор сохраняет аккаунт и ключ операции. Circuit breaker ограничивает вызовы к каждому провайдеру.

```text
gRPC CreatePayment
gRPC GetPayment
gRPC CreateRefund
POST /webhooks/stripe
POST /webhooks/yookassa
```

## 7. Notification Service

Отправляет билеты, напоминания, сообщения о переносе или отмене и подтверждения возврата по email, SMS и push. Через Kafka получает выпуски и возвраты билетов от Ticketing, переносы и отмены сеансов от Schedule, результаты денежных возвратов от Payment. Воркеры выбирают шаблон и канал по настройкам пользователя. Масштабируем их по отставанию от Kafka. После исчерпания повторов сообщение попадает в DLQ.

- email по рынку кинотеатра · Unisender Go для РФ, у него серверы в России. SendGrid для подключённых зарубежных кинотеатров с отдельным аккаунтом и доменом отправителя [Unisender Go](https://www.unisender.com/ru/features/email/unisender-go-email-smtp-api/) · [домены SendGrid](https://www.twilio.com/docs/sendgrid/ui/account-and-settings/how-to-set-up-domain-authentication)
- SMS по стране номера · SMS Aero для российских номеров с регистрацией имени у местных операторов. Twilio для поддерживаемых зарубежных направлений. Для РФ у Twilio недоступно буквенное имя отправителя [SMS Aero](https://smsaero.ru/support/1/13/) · [география Twilio](https://www.twilio.com/docs/messaging/guides/sending-international-sms-guide) · [ограничения Twilio для РФ](https://www.twilio.com/en-us/guidelines/ru/sms)
- push · [FCM](https://firebase.google.com/docs/cloud-messaging/android/get-started) для Android, [APNs](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns) для iOS

```text
GET /users/me/notifications
GET /users/me/notification-preferences
PUT /users/me/notification-preferences
PUT /templates/{id} (admin)
```

## 8. Operation History Service

Читает из Kafka операции Ticketing и Payment. Пишет их в ClickHouse, отдаёт историю, аудит и отчёты. Параллелизм потребителей ограничен числом партиций Kafka. ClickHouse переносит подходящие части в S3 по TTL. History читает оба тома через ту же таблицу. [ADR-001](adr/ADR-001-operation-history.md#охлаждение-истории)

```text
GET /users/me/history?from=&to=
GET /admin/audit?aggregateType=&aggregateId=&from=&to=
GET /admin/reports/sales?cinemaId=&from=&to=
```
