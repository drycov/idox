# idox — MVP документооборот

## Архитектура системы (Вариант A)

## 1. Назначение документа

Настоящий документ фиксирует архитектурную модель MVP системы электронного документооборота **idox** в варианте **A** с выделенными сервисами:

* `gateway`
* `identity-service`
* `document-service`
* `workflow-service`
* `file-service`
* `notification-service`
* `worker-service`

Документ определяет:

* целевую архитектурную схему;
* зоны ответственности сервисов;
* правила взаимодействия;
* поток данных и событий;
* инфраструктурный контур;
* архитектурные ограничения для MVP.

---

## 2. Архитектурный принцип

Для MVP принимается **прагматичная микросервисная архитектура** с единым монорепозиторием и независимыми сервисами по основным bounded context.

Ключевой принцип:

> система проектируется как микросервисная, но без избыточной декомпозиции и без усложнений уровня enterprise-platform с первого релиза.

Это означает:

* у каждого сервиса своя ответственность;
* данные разделяются по сервисам;
* интеграция выполняется через API и события;
* инфраструктура остается управляемой для MVP;
* допускается эволюция в сторону более глубокой декомпозиции без слома архитектурной модели.

---

## 3. Целевая архитектурная схема

```text
                           +----------------------+
                           |     Web Frontend     |
                           |   Admin / User UI    |
                           +----------+-----------+
                                      |
                                      v
                           +----------------------+
                           |      API Gateway      |
                           | auth, routing, ACL    |
                           +--+----+----+----+----+
                              |    |    |    |    |
          +-------------------+    |    |    |    +------------------+
          |                        |    |    |                       |
          v                        v    v    v                       v
+------------------+   +------------------+   +------------------+   +------------------+
| Identity Service |   | Document Service |   | Workflow Service |   |   File Service   |
| users, roles     |   | document cards   |   | approvals        |   | storage, meta    |
| auth, JWT        |   | lifecycle        |   | tasks, statuses  |   | versions         |
+--------+---------+   +--------+---------+   +--------+---------+   +--------+---------+
         |                      |                      |                      |
         |                      +----------+-----------+                      |
         |                                 |                                  |
         |                                 v                                  |
         |                      +----------------------+                      |
         |                      | Notification Service |                      |
         |                      | email / in-app       |                      |
         |                      +----------+-----------+                      |
         |                                 |                                  |
         +---------------------------------+----------------------------------+
                                           |
                                           v
                                  +----------------+
                                  | Worker Service |
                                  | async jobs     |
                                  | deadlines      |
                                  | retries        |
                                  +-------+--------+
                                          |
                  +-----------------------+------------------------+
                  |                       |                        |
                  v                       v                        v
          +---------------+       +---------------+        +---------------+
          | PostgreSQL    |       | RabbitMQ      |        | MinIO / S3    |
          | tx data       |       | events/queues |        | file blobs     |
          +---------------+       +---------------+        +---------------+
                                          |
                                          v
                                     +---------+
                                     | Redis   |
                                     | cache   |
                                     +---------+
```

---

## 4. Архитектурные уровни

Система делится на пять уровней.

## 4.1 Client Layer

Содержит web frontend, административный интерфейс и потенциальные внешние API-клиенты.

## 4.2 Edge Layer

Представлен `gateway`, который является единой точкой входа.

## 4.3 Domain Services Layer

Содержит прикладные сервисы:

* `identity-service`
* `document-service`
* `workflow-service`
* `file-service`
* `notification-service`

## 4.4 Async Processing Layer

Представлен `worker-service`, который обрабатывает очереди и отложенные задачи.

## 4.5 Infrastructure Layer

Содержит технические компоненты:

* PostgreSQL
* RabbitMQ
* Redis
* MinIO
* logging / monitoring stack

---

## 5. Архитектурные роли сервисов

## 5.1 `gateway`

### Архитектурная роль

Сервис периметра и маршрутизации.

### Отвечает за

* прием входящих запросов;
* валидацию JWT;
* передачу identity context;
* request-id / correlation-id;
* rate limiting;
* базовые политики доступа на внешнем контуре.

### Не отвечает за

* хранение состояния;
* доменную логику;
* согласование;
* файловое хранение.

---

## 5.2 `identity-service`

### Архитектурная роль

Источник истины по пользователям, ролям и полномочиям.

### Отвечает за

* аутентификацию;
* issuance / refresh токенов;
* пользователей;
* роли;
* permissions;
* membership в подразделениях и группах.

### Не отвечает за

* документы;
* workflow;
* файлы;
* уведомления.

---

## 5.3 `document-service`

### Архитектурная роль

Главный доменный сервис документооборота.

### Отвечает за

* карточки документов;
* типы и статусы документов;
* регистрационные атрибуты;
* историю изменений карточки;
* связи документа с маршрутами и файлами.

### Не отвечает за

* физическое хранение файлов;
* доставку уведомлений;
* детальную логику шагов согласования.

---

## 5.4 `workflow-service`

### Архитектурная роль

Сервис маршрутизации согласований и управляемых шагов.

### Отвечает за

* запуск маршрута;
* экземпляры workflow;
* шаги согласования;
* решения согласующих;
* возврат на доработку;
* завершение маршрута.

### Не отвечает за

* карточку документа как источник истины;
* файловые объекты;
* учетные записи пользователей.

---

## 5.5 `file-service`

### Архитектурная роль

Сервис файлового слоя и metadata вложений.

### Отвечает за

* загрузку и скачивание файлов;
* версии файлов;
* checksums;
* file metadata;
* физическое размещение в object storage.

### Не отвечает за

* бизнес-тип документа;
* статусы согласования;
* пользовательские роли.

---

## 5.6 `notification-service`

### Архитектурная роль

Сервис доставки событийной коммуникации.

### Отвечает за

* email;
* in-app уведомления;
* шаблоны;
* retry delivery;
* журнал доставок.

### Не отвечает за

* определение бизнес-статуса документа;
* авторизацию;
* файловые операции.

---

## 5.7 `worker-service`

### Архитектурная роль

Асинхронный исполнитель системных задач.

### Отвечает за

* consume очередей;
* delayed jobs;
* retry jobs;
* deadline control;
* технические фоновые операции.

### Не отвечает за

* самостоятельное хранение бизнес-состояния как primary source of truth.

---

## 6. Инфраструктурные компоненты

## 6.1 PostgreSQL

### Назначение

Транзакционное хранение доменных данных.

### Принцип

Каждый сервис владеет своими таблицами или своей схемой.

### Рекомендуемые схемы

* `identity`
* `documents`
* `workflow`
* `files`
* `notifications`

Для MVP допускается единый кластер PostgreSQL с логическим разделением по схемам.

---

## 6.2 RabbitMQ

### Назначение

Брокер сообщений для событий и фоновых задач.

### Используется для

* событий жизненного цикла документов;
* уведомлений;
* post-processing файлов;
* deadline reminders;
* retries и DLQ.

---

## 6.3 Redis

### Назначение

Кэш и ephemeral state.

### Используется для

* rate-limit counters;
* короткоживущего кэша;
* token/session adjunct data;
* idempotency helper state.

---

## 6.4 MinIO / S3-compatible storage

### Назначение

Физическое хранение бинарных файлов.

### Используется для

* вложений документов;
* версий файлов;
* preview-файлов в будущем.

---

## 7. Основные потоки взаимодействия

## 7.1 Поток авторизации

```text
User -> Gateway -> Identity Service -> JWT/Refresh
```

### Последовательность

1. Пользователь отправляет логин и пароль.
2. `gateway` проксирует запрос в `identity-service`.
3. `identity-service` проверяет учетные данные.
4. Пользователю возвращается `access token` и `refresh token`.
5. В последующих запросах `gateway` валидирует токен и передает identity context дальше.

---

## 7.2 Поток создания документа

```text
User -> Gateway -> Document Service -> PostgreSQL
```

### Последовательность

1. Пользователь создает карточку документа.
2. `gateway` валидирует токен.
3. `document-service` проверяет права через claims.
4. Создается документ в статусе `draft`.
5. Публикуется событие `document.created`.

---

## 7.3 Поток загрузки файла

```text
User -> Gateway -> File Service -> MinIO + PostgreSQL
```

### Последовательность

1. Пользователь загружает вложение.
2. `file-service` принимает поток данных.
3. Файл сохраняется в MinIO.
4. Metadata и checksum сохраняются в PostgreSQL.
5. Публикуется событие `file.uploaded`.
6. `document-service` получает команду или вызов на привязку файла к документу.

---

## 7.4 Поток отправки на согласование

```text
User -> Gateway -> Workflow Service
                      |
                      +-> Document Service
                      +-> RabbitMQ
```

### Последовательность

1. Пользователь инициирует запуск маршрута.
2. `workflow-service` создает `workflow instance`.
3. Первый шаг переводится в активное состояние.
4. `document-service` обновляет статус документа до `on_review`.
5. В RabbitMQ публикуется `workflow.step.assigned`.
6. `notification-service` или `worker-service` запускает уведомление.

---

## 7.5 Поток согласования

```text
Approver -> Gateway -> Workflow Service -> Document Service -> RabbitMQ
```

### Последовательность

1. Согласующий принимает решение.
2. `workflow-service` фиксирует решение по шагу.
3. Если есть следующий шаг — активирует его.
4. Если шаг последний — завершает workflow.
5. `document-service` обновляет итоговый статус документа.
6. Публикуются события:

   * `workflow.step.approved`
   * `workflow.completed`
   * `document.status.changed`

---

## 7.6 Поток уведомлений

```text
Domain Event -> RabbitMQ -> Notification Service / Worker -> Email / In-App
```

### Последовательность

1. Доменный сервис публикует событие.
2. Событие доставляется через RabbitMQ.
3. `notification-service` строит уведомление из шаблона.
4. `worker-service` выполняет отправку или retry.
5. Статус доставки сохраняется.

---

## 8. Межсервисное взаимодействие

## 8.1 Синхронные вызовы

Используются там, где нужен немедленный ответ.

### Примеры

* получение профиля пользователя;
* получение карточки документа;
* проверка существования объекта;
* выдача metadata по файлу.

### Формат

* REST JSON
* внутренние service credentials
* correlation headers обязательны

---

## 8.2 Асинхронные вызовы

Используются для слабосвязанных операций.

### Примеры

* уведомления;
* обработка deadline;
* генерация preview;
* интеграционные hooks;
* post-processing после загрузки файла.

### Формат

* RabbitMQ exchange / routing key
* event envelope
* retry и dead-letter queue

---

## 9. Событийная архитектура MVP

Для MVP принимается **lightweight event-driven integration**.

Это не event sourcing.
События используются только как механизм интеграции сервисов.

## 9.1 Базовые события

* `document.created`
* `document.updated`
* `document.registered`
* `document.status.changed`
* `file.uploaded`
* `file.bound`
* `workflow.started`
* `workflow.step.assigned`
* `workflow.step.approved`
* `workflow.step.rejected`
* `workflow.step.returned`
* `workflow.completed`
* `notification.requested`
* `notification.sent`
* `notification.failed`

---

## 9.2 Event envelope

```json
{
  "event_id": "uuid",
  "event_type": "workflow.step.assigned",
  "event_version": 1,
  "occurred_at": "2026-03-09T12:00:00Z",
  "producer": "workflow-service",
  "correlation_id": "uuid",
  "causation_id": "uuid",
  "payload": {}
}
```

### Обязательные требования

* все события должны иметь `event_id`;
* все события должны быть versioned;
* все события должны передавать `correlation_id`;
* consumers должны быть идемпотентными.

---

## 10. Модель данных на архитектурном уровне

## 10.1 Принципы

* один сервис — один владелец данных;
* прямой доступ к таблицам другого сервиса запрещен;
* внешние ключи между БД разных сервисов не используются;
* межсервисные ссылки хранятся как UUID-reference.

---

## 10.2 Примеры ownership

### `identity-service`

Владеет:

* users
* roles
* permissions
* departments

### `document-service`

Владеет:

* documents
* document_versions
* registration_records
* document_history

### `workflow-service`

Владеет:

* workflow_instances
* workflow_steps
* approval_decisions

### `file-service`

Владеет:

* file_objects
* file_versions
* file_bindings
* checksums

### `notification-service`

Владеет:

* notifications
* notification_templates
* delivery_attempts

---

## 11. Контур безопасности

## 11.1 Аутентификация

* JWT access token;
* refresh token;
* password hashing;
* rotation policy для refresh tokens.

## 11.2 Авторизация

* RBAC на уровне сервисов;
* object-level checks в `document-service` и `workflow-service`;
* служебные сервисные токены для internal communication.

## 11.3 Защита файлов

* ограничение по mime/type;
* лимиты размера;
* checksum;
* отдельные правила доступа на download.

## 11.4 Трассировка действий

* request-id;
* correlation-id;
* audit logging на критичных операциях.

---

## 12. Наблюдаемость и эксплуатация

## 12.1 Логи

Все сервисы обязаны писать structured logs.

### Обязательные поля

* timestamp
* service_name
* level
* request_id
* correlation_id
* actor_id
* action
* result

---

## 12.2 Метрики

Минимальный набор:

* HTTP latency;
* error rate;
* queue depth;
* job retry count;
* DB connection pool metrics.

---

## 12.3 Health endpoints

Каждый сервис обязан иметь:

* `/health/live`
* `/health/ready`

---

## 13. Отказоустойчивость и идемпотентность

## 13.1 Принципы

* worker-операции должны быть идемпотентными;
* публикация событий должна выдерживать повторную доставку;
* временные ошибки доставки уведомлений не должны ломать бизнес-сценарий;
* недоступность notification-контура не должна блокировать создание документа.

## 13.2 Поведение при отказах

### Если недоступен `notification-service`

* бизнес-операция завершается;
* событие уходит в retry/DLQ pipeline.

### Если недоступен `file-service`

* загрузка файла завершается ошибкой;
* карточка документа может сохраняться отдельно как draft без вложения.

### Если недоступен `workflow-service`

* документ не может быть отправлен на согласование;
* карточка документа остается доступной для редактирования.

---

## 14. Архитектурные ограничения MVP

Для MVP сознательно НЕ внедряются:

* service mesh;
* event sourcing;
* BPMN engine;
* distributed saga orchestration platform;
* CQRS в полном виде;
* отдельный search-cluster на первом этапе;
* multi-region / multi-datacenter deployment.

Причина: эти механизмы увеличивают стоимость владения и сложность поддержки раньше времени.

---

## 15. Архитектурные решения, обязательные для проекта

## 15.1 Обязательные решения

* единый API edge через `gateway`;
* versioned REST API;
* event envelope стандартизирован;
* хранение файлов только через `file-service`;
* background jobs только через broker + worker;
* identity как отдельный источник истины;
* object storage вместо хранения файлов в БД.

---

## 15.2 Запрещенные практики

* прямой доступ одного сервиса к таблицам другого;
* дублирование файлов по сервисам;
* бизнес-логика в gateway;
* shared database без ownership boundaries;
* неверсируемые события;
* отсутствие correlation-id в межсервисном взаимодействии.

---

## 16. Эволюция архитектуры после MVP

После прохождения MVP и пилотной эксплуатации архитектура может развиваться в следующие стороны:

### Этап расширения 1

* audit-service как отдельный сервис;
* search-service;
* preview/OCR pipeline;
* advanced notification channels.

### Этап расширения 2

* reference-data service;
* integration service;
* signature service;
* archive / retention service.

### Этап расширения 3

* policy engine;
* advanced SLA engine;
* analytics / reporting layer.

---

## 17. Итог

Архитектура **idox MVP Variant A** строится на следующих опорах:

* понятные bounded context;
* отдельные прикладные сервисы по ключевым зонам ответственности;
* единый edge-контур;
* синхронные REST-вызовы для критичных операций;
* RabbitMQ для асинхронных интеграций;
* PostgreSQL как транзакционное ядро;
* MinIO как файловое хранилище;
* worker как механизм фоновой обработки.

Такая архитектура дает:

* управляемую сложность на старте;
* чистые границы между доменами;
* пригодность к промышленному росту;
* предсказуемое масштабирование без архитектурного тупика.

Данный документ является базовым архитектурным описанием проекта до фиксации отдельных ADR по конкретным техническим решениям.
