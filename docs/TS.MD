
---

# Техническое задание

## Проект: idox — MVP системы электронного документооборота

---

# 1. Цель проекта

Разработать MVP системы электронного документооборота для регистрации, хранения, маршрутизации, согласования и контроля исполнения документов внутри организации.

Система должна обеспечить:

* централизованный учет документов;
* хранение карточек и вложений;
* маршруты согласования;
* контроль статусов и сроков;
* разграничение доступа;
* журналирование действий;
* уведомление участников процессов.

---

# 2. Цели MVP

В рамках MVP система должна позволять:

1. Аутентифицировать пользователей и проверять права доступа.
2. Создавать карточки документов.
3. Загружать и хранить файлы документов.
4. Привязывать файлы к карточкам.
5. Запускать маршрут согласования документа.
6. Назначать согласующих и исполнителей.
7. Менять статусы шагов маршрута.
8. Отправлять уведомления участникам.
9. Вести базовый audit trail.
10. Обеспечить API для web-интерфейса и будущих интеграций.

---

# 3. Границы MVP

## Входит в MVP

* входящие, исходящие, внутренние документы;
* карточка документа;
* вложения;
* версия файла;
* маршруты согласования;
* последовательное согласование;
* возврат на доработку;
* комментарии по шагу согласования;
* уведомления email / in-app;
* RBAC;
* аудит действий;
* REST API;
* фоновая обработка задач.

## Не входит в MVP

* ЭЦП / криптоподпись;
* OCR как обязательный контур;
* полнотекстовый поиск уровня OpenSearch;
* сложные BPMN-процессы;
* архивное дело по нормативным правилам;
* межведомственные интеграции;
* мобильное приложение;
* редактор документов внутри системы;
* конструктор маршрутов для бизнес-пользователя;
* делегирование с матрицей замещений;
* сервис отчетности BI-уровня.

---

# 4. Архитектурный состав MVP

Система состоит из следующих сервисов:

1. **API Gateway**
2. **Identity Service**
3. **Document Core Service**
4. **Workflow Service**
5. **File Storage Service**
6. **Notification Service**
7. **Worker Service**

Дополнительно используются инфраструктурные компоненты:

* PostgreSQL
* Redis
* RabbitMQ
* MinIO / S3-compatible storage
* centralized logging
* monitoring stack

---

# 5. Назначение сервисов

## 5.1 API Gateway

### Назначение

Единая точка входа для frontend, API-клиентов и интеграций.

### Функции

* прием HTTP(S)-запросов;
* маршрутизация запросов по сервисам;
* проверка JWT;
* проброс identity context;
* correlation id / request id;
* rate limiting;
* базовая защита perimeter;
* централизованный CORS / headers policy.

### Не хранит

* бизнес-логику документооборота;
* пользовательские данные;
* состояние маршрутов.

---

## 5.2 Identity Service

### Назначение

Управление пользователями, ролями и правами доступа.

### Функции

* аутентификация;
* выдача access token / refresh token;
* управление пользователями;
* управление ролями;
* membership в подразделениях и группах;
* RBAC-проверка;
* выдача identity claims для других сервисов.

### Базовые сущности

* User
* Role
* Permission
* Department
* Position
* Group
* UserRole
* UserGroupMembership

---

## 5.3 Document Core Service

### Назначение

Ядро документооборота. Хранение карточек документов и их жизненного цикла.

### Функции

* создание карточки документа;
* редактирование метаданных;
* регистрация документа;
* хранение статуса документа;
* привязка файлов;
* управление версиями карточки;
* выдача карточки документа;
* выдача списка документов;
* фильтрация по типу, статусу, автору, подразделению;
* публикация событий жизненного цикла.

### Базовые сущности

* Document
* DocumentType
* DocumentStatus
* DocumentCard
* RegistrationRecord
* DocumentVersion
* DocumentParticipant
* DocumentRelation

---

## 5.4 Workflow Service

### Назначение

Управление маршрутами согласования и исполнением шагов.

### Функции

* запуск маршрута;
* создание workflow instance;
* назначение шагов;
* последовательное согласование;
* возврат на доработку;
* фиксация решения согласующего;
* завершение маршрута;
* отмена маршрута;
* SLA timer hooks;
* публикация событий по шагам маршрута.

### Базовые сущности

* WorkflowTemplate
* WorkflowInstance
* WorkflowStep
* WorkflowStepAssignee
* ApprovalDecision
* StepComment
* Deadline

---

## 5.5 File Storage Service

### Назначение

Хранение бинарных файлов, версий файлов и metadata по вложениям.

### Функции

* upload;
* download;
* metadata extraction;
* checksum calculation;
* versioning;
* выдача signed URL;
* привязка файла к document_id;
* soft delete / retention hooks.

### Базовые сущности

* FileObject
* FileVersion
* FileBinding
* FileChecksum
* FilePreview
* StorageObjectRef

---

## 5.6 Notification Service

### Назначение

Уведомление пользователей о событиях в системе.

### Функции

* отправка email;
* in-app notification;
* шаблоны уведомлений;
* retry policy;
* журнал статусов доставки;
* подписка на системные события.

### Базовые сущности

* Notification
* NotificationTemplate
* NotificationChannel
* DeliveryAttempt
* Recipient

---

## 5.7 Worker Service

### Назначение

Фоновое выполнение отложенных и асинхронных задач.

### Функции

* обработка очередей RabbitMQ;
* отправка уведомлений;
* пересчет статусов;
* SLA/deadline jobs;
* генерация preview;
* checksum tasks;
* интеграционные jobs;
* service-to-service event handling.

### Особенность

Worker не является источником истины для бизнес-сущностей, а только исполняет задачи.

---

# 6. Основные бизнес-сценарии MVP

## 6.1 Создание документа

Пользователь создает карточку документа, указывает тип, тему, описание, участников, прикладывает файл.

## 6.2 Регистрация документа

Ответственный пользователь присваивает регистрационный номер документу согласно правилам типа документа.

## 6.3 Отправка на согласование

Автор или регистратор отправляет документ по маршруту согласования.

## 6.4 Согласование

Согласующий:

* просматривает документ;
* оставляет комментарий;
* принимает решение: согласовать / вернуть на доработку / отклонить.

## 6.5 Возврат на доработку

Документ возвращается инициатору с комментариями.

## 6.6 Завершение согласования

После прохождения всех шагов маршрут завершается, документ получает итоговый статус.

## 6.7 Уведомления

Участники получают уведомления:

* о назначении шага;
* о возврате на доработку;
* о завершении маршрута;
* о приближении дедлайна.

## 6.8 Просмотр журнала действий

Уполномоченный пользователь может просмотреть историю изменений документа и действий по маршруту.

---

# 7. Роли MVP

Минимальный ролевой набор:

## 7.1 System Administrator

* управление пользователями;
* управление ролями;
* просмотр системных журналов;
* технические настройки.

## 7.2 Registrar

* регистрация документов;
* изменение регистрационных данных;
* запуск маршрутов по регламенту.

## 7.3 Author

* создание карточек;
* загрузка файлов;
* отправка на согласование;
* доработка документа.

## 7.4 Approver

* просмотр назначенных документов;
* согласование;
* отклонение;
* комментарии по шагу.

## 7.5 Viewer

* просмотр документов в рамках выданных прав.

---

# 8. Функциональные требования

---

## 8.1 Требования к API Gateway

### Обязательные функции

* проксирование запросов к backend-сервисам;
* валидация JWT;
* передача `X-Request-ID`, `X-Correlation-ID`, `X-User-ID`;
* централизованный access log;
* rate limiting по IP / token;
* health endpoint.

### Нефункционально

* отказ gateway не должен повреждать данные;
* gateway должен быть stateless.

---

## 8.2 Требования к Identity Service

### Функции

* логин по username/email + password;
* refresh token;
* CRUD пользователей;
* CRUD ролей;
* привязка ролей пользователям;
* получение профиля пользователя;
* проверка права на действие.

### API минимум

* `POST /auth/login`
* `POST /auth/refresh`
* `POST /auth/logout`
* `GET /users/me`
* `GET /users`
* `POST /users`
* `PATCH /users/{id}`
* `GET /roles`
* `POST /roles`
* `POST /users/{id}/roles`

### Ограничения

* хранение паролей только в hash;
* аудит операций администрирования обязателен.

---

## 8.3 Требования к Document Core Service

### Функции

* создание карточки документа;
* редактирование полей документа;
* смена статуса документа;
* получение списка документов;
* фильтрация;
* получение детальной карточки;
* регистрация номера;
* связь с workflow instance;
* связь с файлами.

### Обязательные поля карточки

* document_id
* type
* title
* description
* author_id
* department_id
* status
* created_at
* updated_at

### Дополнительные поля

* registration_number
* registration_date
* due_date
* tags
* counterparties
* external_ref
* confidentiality_level

### API минимум

* `POST /documents`
* `GET /documents`
* `GET /documents/{id}`
* `PATCH /documents/{id}`
* `POST /documents/{id}/register`
* `POST /documents/{id}/attachments`
* `GET /documents/{id}/history`

### Статусы документа MVP

* draft
* on_review
* needs_revision
* approved
* rejected
* registered
* archived

---

## 8.4 Требования к Workflow Service

### Функции

* запуск workflow instance для документа;
* создание шага согласования;
* последовательный переход к следующему шагу;
* возврат на доработку;
* завершение маршрута;
* выдача списка моих задач согласования.

### API минимум

* `POST /workflows/start`
* `GET /workflows/{id}`
* `GET /workflows/my-tasks`
* `POST /workflow-steps/{id}/approve`
* `POST /workflow-steps/{id}/reject`
* `POST /workflow-steps/{id}/return-for-revision`
* `POST /workflow-steps/{id}/comment`

### Статусы маршрута

* created
* active
* paused
* returned
* completed
* cancelled

### Статусы шага

* pending
* in_progress
* approved
* rejected
* returned
* skipped

---

## 8.5 Требования к File Storage Service

### Функции

* загрузка файла;
* скачивание файла;
* проверка допустимого типа;
* расчет checksum;
* сохранение metadata;
* versioning вложения;
* выдача метаданных по файлу.

### Ограничения

* допустимые типы файлов конфигурируются;
* максимальный размер файла конфигурируется;
* файл не удаляется физически без отдельной политики retention.

### API минимум

* `POST /files/upload`
* `GET /files/{id}`
* `GET /files/{id}/download`
* `GET /files/{id}/versions`
* `POST /files/{id}/bind`

---

## 8.6 Требования к Notification Service

### Функции

* прием команд на отправку уведомления;
* шаблонизация;
* отправка email;
* запись результата доставки;
* повторные попытки при временной ошибке.

### API минимум

* `POST /notifications/send`
* `GET /notifications/{id}`
* `GET /notifications/templates`

### События для отправки

* назначение шага согласования;
* возврат документа;
* завершение согласования;
* приближение срока;
* просрочка шага.

---

## 8.7 Требования к Worker Service

### Функции

* consume событий;
* планировщик SLA/deadline jobs;
* повторная отправка уведомлений;
* генерация preview;
* checksum verification tasks.

### Источники задач

* RabbitMQ queues
* scheduler / cron jobs

---

# 9. Межсервисное взаимодействие

## 9.1 Синхронное взаимодействие

Используется для:

* получения данных карточки;
* проверки прав;
* получения файла;
* получения списка задач пользователя.

Протокол:

* REST JSON
* внутренние service-to-service credentials

---

## 9.2 Асинхронное взаимодействие

Используется для:

* уведомлений;
* audit fan-out;
* lifecycle hooks;
* file post-processing;
* SLA jobs.

Транспорт:

* RabbitMQ

---

# 10. Событийная модель MVP

Базовые события:

* `document.created`
* `document.updated`
* `document.registered`
* `document.sent_for_approval`
* `document.status.changed`
* `workflow.started`
* `workflow.step.assigned`
* `workflow.step.approved`
* `workflow.step.rejected`
* `workflow.step.returned`
* `workflow.completed`
* `file.uploaded`
* `file.bound`
* `notification.requested`
* `notification.sent`
* `notification.failed`

## Формат события

```json
{
  "event_id": "uuid",
  "event_type": "workflow.step.assigned",
  "event_version": 1,
  "occurred_at": "2026-03-09T12:00:00Z",
  "producer": "workflow-service",
  "correlation_id": "uuid",
  "payload": {}
}
```

---

# 11. Требования к данным

## 11.1 Общие правила

* каждый сервис владеет своей схемой данных;
* прямой доступ одного сервиса к таблицам другого запрещен;
* межсервисные связи — через API и события;
* все ключевые сущности должны иметь UUID.

## 11.2 Хранилища

* PostgreSQL — транзакционные данные;
* Redis — cache / ephemeral state;
* RabbitMQ — broker;
* MinIO — бинарные файлы.

---

# 12. Audit и журналирование

## Обязательная фиксация

* вход в систему;
* создание документа;
* изменение карточки;
* регистрация документа;
* загрузка / скачивание файла;
* запуск маршрута;
* решение по шагу согласования;
* изменение ролей и прав;
* ошибки доступа.

## Требования

* audit trail append-only;
* фиксировать actor, action, object_type, object_id, timestamp, result;
* все сервисы обязаны писать структурированные логи;
* во все логи должен передаваться correlation_id.

---

# 13. Нефункциональные требования

## 13.1 Производительность

Для MVP целевой профиль:

* до 200 одновременных пользователей;
* до 50 000 документов;
* до 500 000 файловых объектов;
* отклик типовых API до 500 мс при штатной нагрузке;
* тяжелые операции должны уходить в background jobs.

## 13.2 Надежность

* сервисы должны иметь healthcheck endpoints;
* ошибки одного сервиса не должны каскадно разрушать остальные;
* фоновые задачи должны быть идемпотентными.

## 13.3 Безопасность

* только HTTPS;
* JWT access tokens;
* refresh token rotation;
* password hashing;
* RBAC;
* object-level access checks;
* безопасная загрузка файлов;
* ограничение mime/type/size;
* антивирусный hook — как расширение.

## 13.4 Наблюдаемость

* structured logs;
* metrics;
* healthchecks;
* tracing-ready headers;
* audit separation from operational logs.

---

# 14. Требования к развертыванию

## Контур MVP

* Docker Compose для dev/stage;
* контейнеризация каждого сервиса;
* отдельные environment variables per service;
* reverse proxy перед gateway;
* persistent volumes для PostgreSQL и MinIO.

## Минимальный состав контейнеров

* gateway
* identity-service
* document-service
* workflow-service
* file-service
* notification-service
* worker
* postgres
* redis
* rabbitmq
* minio

---

# 15. Требования к конфигурации

Каждый сервис должен поддерживать конфигурацию через env vars.

Минимальный набор:

* service name
* environment
* log level
* db dsn
* redis dsn
* rabbitmq dsn
* jwt secret / public key
* token ttl
* storage endpoint
* storage access key / secret key
* allowed file types
* max file size

---

# 16. Ограничения реализации

* backend: FastAPI / Python;
* БД: PostgreSQL;
* object storage: MinIO;
* брокер: RabbitMQ;
* cache: Redis;
* все новые интеграции — только через explicit adapter layer;
* внутренние контракты API должны быть versioned;
* миграции БД обязательны;
* никакой общей бизнес-БД “для удобства” между сервисами.

---

# 17. Критерии приемки MVP

MVP считается пригодным к демонстрации и пилоту, если:

1. Пользователь может авторизоваться.
2. Пользователь с правами автора может создать документ.
3. Пользователь может прикрепить файл к документу.
4. Регистратор может зарегистрировать документ.
5. Автор может отправить документ на согласование.
6. Согласующий получает задачу.
7. Согласующий может согласовать или вернуть документ.
8. Статус документа меняется в соответствии с ходом маршрута.
9. Участники получают уведомления.
10. В системе сохраняется история действий.
11. Все сервисы поднимаются в dev/stage контуре.
12. Ключевые API покрыты OpenAPI-спецификацией.
13. Ключевые сценарии покрыты интеграционными тестами.

---

# 18. Риски

## Архитектурные

* слишком ранняя микросервисная декомпозиция усложнит поддержку;
* дублирование identity context между сервисами;
* несогласованность статусов документа и маршрута.

## Операционные

* рост сложности CI/CD;
* отладка распределенных ошибок;
* необходимость идемпотентности worker-задач.

## Бизнесовые

* отсутствие четкого регламента маршрутов;
* конфликт ролевой модели и оргструктуры;
* быстрый рост исключений из процесса.

---

# 19. Рекомендации по реализации очередности

## Фаза 1

* identity
* document-core
* file-storage
* gateway

## Фаза 2

* workflow
* notification
* worker

## Фаза 3

* audit hardening
* SLA timers
* preview generation
* role model refinement

---

# 20. Предлагаемая структура backlog epics

1. **Identity and Access**
2. **Document Registry**
3. **File Management**
4. **Workflow and Approvals**
5. **Notifications**
6. **Audit and Logging**
7. **Infrastructure and Deployment**
8. **Testing and API Contracts**

---
