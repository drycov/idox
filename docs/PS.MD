# idox — MVP документооборот

## Структура проекта

## 1. Назначение документа

Настоящий документ фиксирует целевую структуру проекта **idox** для MVP-реализации системы электронного документооборота в архитектурном варианте **A**:

* `gateway`
* `identity-service`
* `document-service`
* `workflow-service`
* `file-service`
* `notification-service`
* `worker-service`

Документ определяет:

* структуру репозитория;
* состав сервисов;
* внутреннюю структуру каждого сервиса;
* состав общих библиотек;
* инфраструктурные каталоги;
* правила расширения проекта.

---

## 2. Общий архитектурный подход

Проект строится как **monorepo** с несколькими независимыми сервисами, общими библиотеками и единым инфраструктурным контуром.

Такой подход позволяет:

* централизованно сопровождать контракты и shared-компоненты;
* унифицировать CI/CD;
* сократить стоимость запуска MVP;
* сохранить возможность последующего выделения сервисов в полностью автономные репозитории.

---

## 3. Корневая структура репозитория

```text
idox/
├─ apps/
│  ├─ gateway/
│  ├─ identity-service/
│  ├─ document-service/
│  ├─ workflow-service/
│  ├─ file-service/
│  ├─ notification-service/
│  └─ worker-service/
├─ libs/
│  ├─ contracts/
│  ├─ shared-kernel/
│  ├─ observability/
│  ├─ auth-sdk/
│  └─ event-sdk/
├─ deploy/
│  ├─ docker/
│  ├─ compose/
│  ├─ k8s/
│  └─ helm/
├─ docs/
│  ├─ architecture/
│  ├─ api/
│  ├─ adr/
│  ├─ schemas/
│  └─ runbooks/
├─ tools/
│  ├─ scripts/
│  ├─ generators/
│  └─ dev/
├─ tests/
│  ├─ integration/
│  ├─ contract/
│  └─ e2e/
├─ .env.example
├─ .gitignore
├─ Makefile
├─ pyproject.toml
├─ README.md
└─ docker-compose.yml
```

---

## 4. Назначение корневых каталогов

### `apps/`

Каталог прикладных сервисов системы.

Каждый сервис:

* имеет собственную бизнес-логику;
* владеет собственной схемой данных;
* может независимо собираться и деплоиться;
* имеет собственный OpenAPI-контракт и тесты.

### `libs/`

Общие библиотеки, переиспользуемые несколькими сервисами.

### `deploy/`

Артефакты развертывания:

* Dockerfile;
* Compose-окружения;
* Kubernetes manifests;
* Helm charts.

### `docs/`

Проектная документация.

### `tools/`

Вспомогательные скрипты и генераторы.

### `tests/`

Сквозные, контрактные и интеграционные тесты уровня всей платформы.

---

## 5. Структура каталога `apps/`

```text
apps/
├─ gateway/
├─ identity-service/
├─ document-service/
├─ workflow-service/
├─ file-service/
├─ notification-service/
└─ worker-service/
```

---

## 6. Описание сервисов

## 6.1 `gateway`

### Назначение

Единая точка входа для frontend, внешних API-клиентов и интеграций.

### Ответственность

* маршрутизация запросов;
* проверка JWT;
* проброс служебных заголовков;
* request/correlation id;
* rate limiting;
* perimeter-level access policy.

### Не должен содержать

* бизнес-логику документооборота;
* доступ к доменным таблицам;
* состояние workflow.

---

## 6.2 `identity-service`

### Назначение

Управление аутентификацией, пользователями, ролями и правами.

### Ответственность

* login / refresh / logout;
* пользователи;
* роли;
* permissions;
* department / group membership;
* RBAC-проверки.

---

## 6.3 `document-service`

### Назначение

Основной сервис карточек документов и их жизненного цикла.

### Ответственность

* создание документа;
* редактирование карточки;
* регистрация документа;
* статусы документа;
* привязка файлов;
* история изменений;
* публикация событий.

---

## 6.4 `workflow-service`

### Назначение

Сервис маршрутов согласования и исполнения шагов.

### Ответственность

* запуск workflow;
* создание шагов;
* назначение согласующих;
* approve / reject / return for revision;
* завершение маршрута;
* SLA hooks.

---

## 6.5 `file-service`

### Назначение

Сервис хранения бинарных файлов и metadata по вложениям.

### Ответственность

* upload / download;
* checksums;
* file metadata;
* versioning;
* signed URLs;
* привязка файла к документу.

---

## 6.6 `notification-service`

### Назначение

Сервис доставки системных уведомлений.

### Ответственность

* email;
* in-app уведомления;
* шаблоны;
* retry policy;
* статусы доставки.

---

## 6.7 `worker-service`

### Назначение

Фоновая обработка событий и отложенных задач.

### Ответственность

* consumers RabbitMQ;
* deadline jobs;
* повторные отправки;
* генерация preview;
* checksum / maintenance tasks.

---

## 7. Базовая внутренняя структура каждого сервиса

Для унификации все прикладные сервисы должны использовать единую внутреннюю структуру.

```text
service-name/
├─ app/
│  ├─ api/
│  │  ├─ v1/
│  │  └─ dependencies/
│  ├─ core/
│  │  ├─ config.py
│  │  ├─ security.py
│  │  ├─ logging.py
│  │  └─ lifespan.py
│  ├─ domain/
│  │  ├─ entities/
│  │  ├─ value_objects/
│  │  ├─ services/
│  │  ├─ events/
│  │  └─ repositories/
│  ├─ application/
│  │  ├─ commands/
│  │  ├─ queries/
│  │  ├─ dto/
│  │  └─ handlers/
│  ├─ infrastructure/
│  │  ├─ db/
│  │  ├─ repositories/
│  │  ├─ messagebus/
│  │  ├─ cache/
│  │  ├─ storage/
│  │  └─ integrations/
│  ├─ presentation/
│  │  └─ schemas/
│  └─ main.py
├─ migrations/
├─ tests/
│  ├─ unit/
│  ├─ integration/
│  └─ contract/
├─ Dockerfile
├─ pyproject.toml
└─ README.md
```

---

## 8. Структура сервиса `gateway`

```text
gateway/
├─ app/
│  ├─ api/
│  │  └─ v1/
│  ├─ core/
│  │  ├─ config.py
│  │  ├─ security.py
│  │  ├─ logging.py
│  │  └─ lifespan.py
│  ├─ infrastructure/
│  │  ├─ http/
│  │  ├─ middlewares/
│  │  └─ routing/
│  └─ main.py
├─ tests/
├─ Dockerfile
└─ README.md
```

### Специфика

* без domain-модуля в классическом виде;
* основной фокус на proxy/middleware/policy-слое.

---

## 9. Структура сервиса `identity-service`

```text
identity-service/
├─ app/
│  ├─ api/
│  │  └─ v1/
│  │     ├─ auth.py
│  │     ├─ users.py
│  │     ├─ roles.py
│  │     └─ permissions.py
│  ├─ core/
│  ├─ domain/
│  │  ├─ entities/
│  │  │  ├─ user.py
│  │  │  ├─ role.py
│  │  │  ├─ permission.py
│  │  │  └─ department.py
│  │  ├─ value_objects/
│  │  ├─ services/
│  │  ├─ events/
│  │  └─ repositories/
│  ├─ application/
│  ├─ infrastructure/
│  │  ├─ db/
│  │  ├─ repositories/
│  │  ├─ cache/
│  │  └─ integrations/
│  ├─ presentation/
│  └─ main.py
├─ migrations/
├─ tests/
└─ README.md
```

---

## 10. Структура сервиса `document-service`

```text
document-service/
├─ app/
│  ├─ api/
│  │  └─ v1/
│  │     ├─ documents.py
│  │     ├─ registrations.py
│  │     ├─ attachments.py
│  │     └─ history.py
│  ├─ core/
│  ├─ domain/
│  │  ├─ entities/
│  │  │  ├─ document.py
│  │  │  ├─ document_version.py
│  │  │  ├─ registration_record.py
│  │  │  └─ document_relation.py
│  │  ├─ value_objects/
│  │  ├─ services/
│  │  ├─ events/
│  │  └─ repositories/
│  ├─ application/
│  ├─ infrastructure/
│  │  ├─ db/
│  │  ├─ repositories/
│  │  ├─ messagebus/
│  │  └─ integrations/
│  ├─ presentation/
│  └─ main.py
├─ migrations/
├─ tests/
└─ README.md
```

---

## 11. Структура сервиса `workflow-service`

```text
workflow-service/
├─ app/
│  ├─ api/
│  │  └─ v1/
│  │     ├─ workflows.py
│  │     ├─ workflow_steps.py
│  │     └─ my_tasks.py
│  ├─ core/
│  ├─ domain/
│  │  ├─ entities/
│  │  │  ├─ workflow_instance.py
│  │  │  ├─ workflow_step.py
│  │  │  ├─ approval_decision.py
│  │  │  └─ deadline.py
│  │  ├─ value_objects/
│  │  ├─ services/
│  │  ├─ events/
│  │  └─ repositories/
│  ├─ application/
│  ├─ infrastructure/
│  │  ├─ db/
│  │  ├─ repositories/
│  │  ├─ messagebus/
│  │  └─ integrations/
│  ├─ presentation/
│  └─ main.py
├─ migrations/
├─ tests/
└─ README.md
```

---

## 12. Структура сервиса `file-service`

```text
file-service/
├─ app/
│  ├─ api/
│  │  └─ v1/
│  │     ├─ files.py
│  │     ├─ bindings.py
│  │     └─ versions.py
│  ├─ core/
│  ├─ domain/
│  │  ├─ entities/
│  │  │  ├─ file_object.py
│  │  │  ├─ file_version.py
│  │  │  ├─ file_binding.py
│  │  │  └─ checksum.py
│  │  ├─ value_objects/
│  │  ├─ services/
│  │  ├─ events/
│  │  └─ repositories/
│  ├─ application/
│  ├─ infrastructure/
│  │  ├─ db/
│  │  ├─ repositories/
│  │  ├─ storage/
│  │  └─ integrations/
│  ├─ presentation/
│  └─ main.py
├─ migrations/
├─ tests/
└─ README.md
```

---

## 13. Структура сервиса `notification-service`

```text
notification-service/
├─ app/
│  ├─ api/
│  │  └─ v1/
│  │     ├─ notifications.py
│  │     ├─ templates.py
│  │     └─ delivery.py
│  ├─ core/
│  ├─ domain/
│  │  ├─ entities/
│  │  │  ├─ notification.py
│  │  │  ├─ template.py
│  │  │  ├─ recipient.py
│  │  │  └─ delivery_attempt.py
│  │  ├─ value_objects/
│  │  ├─ services/
│  │  ├─ events/
│  │  └─ repositories/
│  ├─ application/
│  ├─ infrastructure/
│  │  ├─ db/
│  │  ├─ repositories/
│  │  ├─ messagebus/
│  │  └─ integrations/
│  ├─ presentation/
│  └─ main.py
├─ migrations/
├─ tests/
└─ README.md
```

---

## 14. Структура сервиса `worker-service`

```text
worker-service/
├─ app/
│  ├─ core/
│  │  ├─ config.py
│  │  ├─ logging.py
│  │  └─ lifespan.py
│  ├─ consumers/
│  │  ├─ documents.py
│  │  ├─ workflows.py
│  │  ├─ files.py
│  │  └─ notifications.py
│  ├─ jobs/
│  │  ├─ deadlines.py
│  │  ├─ previews.py
│  │  ├─ retries.py
│  │  └─ housekeeping.py
│  ├─ infrastructure/
│  │  ├─ broker/
│  │  ├─ schedulers/
│  │  ├─ cache/
│  │  └─ integrations/
│  └─ main.py
├─ tests/
├─ Dockerfile
└─ README.md
```

### Специфика

* worker не предоставляет внешний REST API как основной контракт;
* допускается только технический health/readiness endpoint.

---

## 15. Структура каталога `libs/`

```text
libs/
├─ contracts/
├─ shared-kernel/
├─ observability/
├─ auth-sdk/
└─ event-sdk/
```

---

## 16. Назначение общих библиотек

## 16.1 `contracts/`

Общие контракты между сервисами.

### Содержимое

* pydantic DTO;
* event schemas;
* error response models;
* enum-определения;
* общие OpenAPI fragments.

Пример:

```text
contracts/
├─ api/
├─ events/
├─ enums/
└─ errors/
```

---

## 16.2 `shared-kernel/`

Минимальный набор общих технических примитивов.

### Содержимое

* base entity;
* uuid helpers;
* datetime helpers;
* common exceptions;
* pagination primitives;
* common types.

Важно: сюда не должна попадать доменная логика конкретного сервиса.

---

## 16.3 `observability/`

Общие средства наблюдаемости.

### Содержимое

* logging config;
* correlation-id middleware helpers;
* tracing helpers;
* metrics adapters;
* structured log schemas.

---

## 16.4 `auth-sdk/`

SDK для проверки токенов и извлечения identity context.

### Содержимое

* JWT validation helpers;
* current-user resolver;
* RBAC decorators / dependencies;
* claim parsing.

---

## 16.5 `event-sdk/`

Общие механизмы событийного взаимодействия.

### Содержимое

* envelope schema;
* publisher abstractions;
* consumer abstractions;
* idempotency helpers;
* retry / DLQ primitives.

---

## 17. Структура каталога `deploy/`

```text
deploy/
├─ docker/
│  ├─ gateway.Dockerfile
│  ├─ identity-service.Dockerfile
│  ├─ document-service.Dockerfile
│  ├─ workflow-service.Dockerfile
│  ├─ file-service.Dockerfile
│  ├─ notification-service.Dockerfile
│  └─ worker-service.Dockerfile
├─ compose/
│  ├─ docker-compose.dev.yml
│  ├─ docker-compose.stage.yml
│  └─ docker-compose.obs.yml
├─ k8s/
│  ├─ base/
│  ├─ overlays/dev/
│  ├─ overlays/stage/
│  └─ overlays/prod/
└─ helm/
   └─ idox/
```

### Назначение

* `docker/` — Dockerfile и вспомогательные build-артефакты;
* `compose/` — локальные и stage-окружения;
* `k8s/` — Kubernetes manifests / kustomize;
* `helm/` — Helm chart для полноценных сред.

---

## 18. Структура каталога `docs/`

```text
docs/
├─ architecture/
│  ├─ context.md
│  ├─ containers.md
│  ├─ components.md
│  └─ event-flow.md
├─ api/
│  ├─ gateway.md
│  ├─ identity.md
│  ├─ documents.md
│  ├─ workflow.md
│  ├─ files.md
│  └─ notifications.md
├─ adr/
│  ├─ ADR-001-monorepo.md
│  ├─ ADR-002-rabbitmq.md
│  ├─ ADR-003-minio.md
│  └─ ADR-004-auth-model.md
├─ schemas/
│  ├─ document-statuses.md
│  ├─ workflow-statuses.md
│  └─ event-envelope.md
└─ runbooks/
   ├─ local-start.md
   ├─ migrations.md
   ├─ backup-restore.md
   └─ incident-handling.md
```

---

## 19. Структура каталога `tools/`

```text
tools/
├─ scripts/
│  ├─ bootstrap.sh
│  ├─ wait-for-it.sh
│  └─ init-dev-data.py
├─ generators/
│  ├─ create-service.py
│  └─ create-module.py
└─ dev/
   ├─ seed_users.py
   ├─ seed_roles.py
   └─ seed_documents.py
```

### Назначение

* автоматизация разработки;
* генерация каркасов;
* инициализация dev/stage-данных;
* служебные операции инженеров.

---

## 20. Структура каталога `tests/`

```text
tests/
├─ integration/
│  ├─ test_document_flow.py
│  ├─ test_workflow_flow.py
│  └─ test_file_binding.py
├─ contract/
│  ├─ test_identity_contract.py
│  ├─ test_document_contract.py
│  └─ test_workflow_contract.py
└─ e2e/
   └─ test_mvp_approval_scenario.py
```

### Назначение

* `integration/` — проверка взаимодействия сервисов;
* `contract/` — проверка API и event-контрактов;
* `e2e/` — проверка ключевых сквозных сценариев.

---

## 21. Рекомендуемые правила именования

## Каталоги

* kebab-case для сервисов и инфраструктурных каталогов;
* snake_case для python-модулей.

## Python-модули

* сущности: `document.py`, `workflow_step.py`;
* обработчики: `create_document.py`, `approve_step.py`;
* схемы: `document_create.py`, `document_response.py`.

## События

* `document.created`
* `document.registered`
* `workflow.started`
* `workflow.step.assigned`
* `workflow.step.approved`
* `file.uploaded`
* `notification.requested`

---

## 22. Рекомендуемые правила расширения проекта

### Разрешается

* добавлять новые сервисы только при наличии самостоятельного bounded context;
* выносить технические библиотеки в `libs/`;
* наращивать API только через versioned endpoints.

### Не рекомендуется

* складывать бизнес-логику в `shared-kernel`;
* давать одному сервису доступ к таблицам другого;
* создавать «общую БД для удобства»;
* смешивать REST-контракты и внутренние ORM-модели.

---

## 23. Минимальный стартовый roadmap по структуре

### Этап 1

* создать monorepo;
* развернуть `gateway`, `identity-service`, `document-service`, `file-service`;
* подготовить `libs/contracts`, `libs/shared-kernel`, `libs/observability`;
* поднять `postgres`, `redis`, `rabbitmq`, `minio`.

### Этап 2

* подключить `workflow-service`;
* подключить `notification-service`;
* добавить `worker-service`;
* ввести базовую событийную модель.

### Этап 3

* укрепить observability;
* добавить contract tests;
* подготовить k8s/helm контур.

---

## 24. Итог

Предлагаемая структура проекта обеспечивает:

* управляемый старт MVP;
* прозрачные границы между сервисами;
* единый стандарт внутренней организации кода;
* пригодность к дальнейшему масштабированию;
* предсказуемую эволюцию от стартового микросервисного контура к зрелой платформе документооборота.

Данная структура должна использоваться как базовый стандарт проекта **idox** до утверждения отдельных ADR, изменяющих архитектурные решения.
