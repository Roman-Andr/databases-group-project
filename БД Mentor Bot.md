# Проектирование реляционной базы данных системы «Mentor Bot»

**Индивидуальный проект по курсу «Конструирование баз данных»**

---

## Титульный лист

| | |
| --- | --- |
| **Тема проекта** | Проектирование и реализация реляционной базы данных системы сопровождения адаптации новых сотрудников «Mentor Bot» |
| **ФИО** | Андрусевич Роман Дмитриевич |
| **Учебная группа** | БПИ244 |
| **Предметная область** | Корпоративный онбординг и наставничество (HR-tech) |
| **Тип проекта** | БД-часть существующего прикладного проекта (микросервисная платформа Mentor Bot) |
| **Репозиторий** | <https://github.com/Roman-Andr/mentor-bot> |
| **СУБД** | PostgreSQL 18 |
| **Форма выполнения** | Индивидуально |
| **Основная AI-модель** | Claude Sonnet 4.6 – анализ требований, формализация зависимостей, проверка нормализации |
| **Модель-рецензент** | Claude Opus 4.8 – критический архитектор-рецензент |

> **Замечание о форме проекта.** Mentor Bot в продакшене – это микросервисная платформа, где каждый сервис владеет собственной физической БД (DB-per-service). Для целей данного курса мы рассматриваем **единую логическую реляционную модель предметной области**: проектируем её как одну нормализованную схему с полноценными внешними ключами между сущностями. Физическое разнесение схемы по сервисам и связанные с этим осознанные денормализации вынесены в раздел 3 «Спорные проектные решения» как инженерный компромисс. Такой подход соответствует требованию задания: «оценивается именно качество проектирования и анализа БД-части».

---

# 1. Пояснительная записка

## 1.1. Описание предметной области

**Mentor Bot** – это система, автоматизирующая процесс адаптации (онбординга) новых сотрудников компании и сопровождающего его наставничества. Система заменяет разрозненные таблицы в Excel, переписку в мессенджерах и устные договорённости единым источником данных о ходе адаптации каждого новичка.

### Кому нужна система

- **HR-специалистам** – чтобы заводить новых сотрудников, назначать им наставников, контролировать прохождение онбординга по отделам и принимать решения на основе агрегированных данных (сколько новичков отстаёт от графика, какова средняя удовлетворённость).
- **Наставникам (менторам)** – чтобы видеть закреплённых за ними новичков, их прогресс, просроченные задачи и оперативно вмешиваться.
- **Новым сотрудникам (новичкам)** – чтобы получать персональный чек-лист задач, материалы, расписание обязательных встреч и иметь возможность задать вопрос / эскалировать проблему.
- **Администраторам** – чтобы управлять справочниками (отделы, шаблоны чек-листов, шаблоны уведомлений, база знаний) и ролями пользователей.

### Кто и как использует систему

Пользователи работают через два интерфейса поверх одной БД:

1. **Telegram-бот** – основной канал для новичков и наставников: получение задач и напоминаний, отметка о выполнении, чтение статей базы знаний, запрос помощи (эскалация).
2. **Веб-панель администратора** – рабочее место HR/админа: управление пользователями, шаблонами, аналитика и дашборды.

### Ключевые пользовательские сценарии

1. **Приглашение и регистрация.** HR создаёт приглашение (по e-mail и табельному номеру), указывает отдел, должность, роль и, опционально, наставника. Новичок по ссылке/токену регистрируется, привязывает Telegram, приглашение помечается использованным.
2. **Запуск онбординга.** При регистрации (или вручную) новичку из подходящего **шаблона чек-листа** разворачивается персональный чек-лист: набор задач с категориями, сроками, зависимостями и ответственными ролями.
3. **Прохождение задач.** Новичок (или наставник/HR) отмечает задачи выполненными; система пересчитывает прогресс, при полном завершении выдаёт сертификат.
4. **Обязательные встречи.** Новичку назначаются встречи (HR, безопасность, команда, руководитель), синхронизируемые с Google Calendar; фиксируются статус, оценка и обратная связь.
5. **База знаний.** Новичок ищет и читает статьи (категории, теги, вложения), система ведёт счётчики просмотров и историю поиска.
6. **Эскалация и поддержка.** Если задача просрочена, поиск в базе знаний не дал результата или новичок явно просит помощи – создаётся эскалация наставнику/HR/IT с отслеживанием статуса.
7. **Уведомления.** Система рассылает напоминания (Telegram/e-mail) по шаблонам, в том числе отложенные и с повторами при сбоях.
8. **Обратная связь.** Сбор оценок опыта адаптации, пульс-опросов и текстовых комментариев (в т.ч. анонимных) для аналитики HR.

---

## 1.2. Функциональные требования

Ниже – обязательные функции системы, сгруппированные по подобластям. Для каждой группы явно указаны обязательные операции **создания (C)**, **чтения (R)**, **изменения (U)** и **удаления (D)** над данными.

### FR-1. Управление пользователями и оргструктурой

- **C:** завести отдел; создать пользователя; создать приглашение.
- **R:** получить профиль пользователя; список пользователей с фильтрами (роль, отдел, статус); список отделов.
- **U:** изменить профиль, роль, статус активности; привязать Telegram-аккаунт; подтвердить e-mail.
- **D:** мягкое удаление пользователя (деактивация `is_active = false`); отзыв/удаление приглашения.
- Ограничение ролей: только HR/ADMIN создают приглашения и меняют роли.

### FR-2. Наставничество

- **C:** назначить новичку наставника.
- **R:** получить список подопечных наставника; получить наставника новичка.
- **U:** деактивировать связь, сменить наставника.
- **D:** снять назначение (логически – `is_active = false`).

### FR-3. Чек-листы онбординга

- **C:** создать шаблон чек-листа и задачи шаблона; развернуть персональный чек-лист новичку из шаблона.
- **R:** получить чек-лист пользователя со всеми задачами в нужном порядке; прогресс; просроченные задачи.
- **U:** отметить задачу выполненной; изменить статус чек-листа; пересчитать прогресс; выдать сертификат при завершении.
- **D:** удалить черновик шаблона (вместе с задачами шаблона – каскад); отменить задачу/чек-лист (логически – статус `CANCELLED`).

### FR-4. Встречи

- **C:** создать шаблон встречи с материалами; назначить встречу пользователю.
- **R:** список встреч пользователя; материалы встречи; статус и оценка.
- **U:** запланировать (`scheduled_at`), отметить проведённой/пропущенной, привязать событие Google Calendar.
- **D:** отменить встречу (статус `CANCELLED`); удалить шаблон (каскад на материалы).

### FR-5. База знаний

- **C:** создать категорию (до 2 уровней), статью, тег, вложение.
- **R:** полнотекстовый поиск и фильтрация статей; чтение статьи с инкрементом просмотров; статьи по тегу/категории.
- **U:** редактировать статью, публиковать (`PUBLISHED`), закреплять; объединять теги (merge).
- **D:** архивировать/удалять статью (каскад на вложения и просмотры); удалять неиспользуемый тег.

### FR-6. Эскалации

- **C:** создать эскалацию (вручную или автоматически: просрочка, неудачный поиск, отсутствие ответа).
- **R:** список эскалаций по статусу/типу/исполнителю.
- **U:** назначить исполнителя, провести по статусной машине (`PENDING → ASSIGNED → IN_PROGRESS → RESOLVED → CLOSED` и т. д.), зафиксировать вмешательство наставника.
- **D:** отклонить эскалацию (`REJECTED`).

### FR-7. Уведомления

- **C:** создать шаблон уведомления; поставить уведомление в очередь (немедленно или отложенно).
- **R:** история уведомлений пользователя; статус доставки.
- **U:** отметить доставленным/прочитанным; повтор при сбое (экспоненциальная задержка, до `max_retries`).
- **D:** отменить отложенное уведомление до отправки.

### FR-8. Обратная связь

- **C:** оставить оценку опыта, пульс-оценку, текстовый комментарий (опц. анонимно).
- **R:** агрегаты по отделам/уровням; список комментариев.
- **U:** HR отвечает на комментарий (`reply`).
- **D:** не предусмотрено (обратная связь неизменяема для целостности аналитики).

---

## 1.3. Нефункциональные требования *(расширенный уровень)*

| Категория | Требование | Как учтено в проектировании БД |
| --- | --- | --- |
| **Производительность чтения** | Дашборды HR должны открываться < 300 мс при тысячах новичков | Индексы под фильтры (`status`, `department_id`, `user_id`); осознанная денормализация счётчиков прогресса (раздел 3); составные индексы под отчётные срезы |
| **Многопользовательский доступ** | Несколько HR/наставников меняют одни и те же чек-листы одновременно | Транзакции с блокировкой строки чек-листа (`SELECT … FOR UPDATE`) при пересчёте прогресса, чтобы избежать «потерянного обновления» (раздел 1.11) |
| **Частота изменений** | Задачи и статусы меняются часто; справочники (отделы, шаблоны) – редко | Разделение «горячих» транзакционных таблиц (`task`, `checklist`) и «холодных» справочников; версионирование шаблонов |
| **Согласованность** | Прогресс чек-листа обязан соответствовать состоянию задач; приглашение и созданный по нему пользователь – атомарны | Денормализованные счётчики поддерживаются **только внутри транзакций**; ключевые операции сгруппированы в транзакции (1.11) |
| **Журналирование (аудит)** | Все изменения статусов, ролей, назначений должны быть восстановимы | Семейство таблиц `*_history` (append-only) с составными индексами `(entity_id, changed_at)` |
| **Масштабирование** | Рост числа сотрудников и объёма статей/уведомлений | Суррогатные целочисленные ключи; партиционируемые по времени таблицы истории и уведомлений; GIN-индексы для полнотекстового поиска статей |
| **Сопровождаемость** | Чёткие границы данных, предсказуемая эволюция схемы | Нормализация до 3НФ/НФБК; миграции Alembic; справочные перечисления как ENUM-типы |
| **Конфиденциальность** | Анонимная обратная связь не должна раскрывать автора | `user_id` обнуляется при `is_anonymous = true`, но сохраняется `department_id` для аналитики без деанонимизации |

---

## 1.4. Предварительная схема БД

### Сущности (ядро предметной области)

**Идентичность и оргструктура:** `department`, `app_user`, `mentorship`, `invitation`.
**Онбординг:** `checklist_template`, `task_template`, `task_template_dependency`, `task_template_required_document`, `task_template_resource`, `checklist`, `task`, `task_dependency`, `task_attachment`, `certificate`.
**Встречи:** `meeting_template`, `meeting_material`, `user_meeting`.
**База знаний:** `knowledge_category`, `article`, `tag`, `article_tag`, `attachment`, `article_view`.
**Поддержка и вовлечённость:** `escalation`, `notification_template`, `notification`, `feedback`.

### ER-диаграмма (нотация «вороньи лапки», Mermaid)

```mermaid
erDiagram
    DEPARTMENT |o--o{ APP_USER : "employs"
    DEPARTMENT |o--o{ INVITATION : "targets"
    DEPARTMENT |o--o{ CHECKLIST_TEMPLATE : "scopes"
    DEPARTMENT |o--o{ MEETING_TEMPLATE : "scopes"

    APP_USER ||--o{ MENTORSHIP : "is mentee in"
    APP_USER ||--o{ MENTORSHIP : "is mentor in"
    APP_USER |o--o{ INVITATION : "created from"
    APP_USER ||--o{ CHECKLIST : "owns"
    APP_USER ||--o{ USER_MEETING : "attends"
    APP_USER ||--o{ ARTICLE : "authors"
    APP_USER ||--o{ ESCALATION : "raises"
    APP_USER ||--o{ NOTIFICATION : "receives"
    APP_USER ||--o{ CERTIFICATE : "earns"

    CHECKLIST_TEMPLATE ||--o{ TASK_TEMPLATE : "defines"
    CHECKLIST_TEMPLATE ||--o{ CHECKLIST : "instantiated as"
    TASK_TEMPLATE ||--o{ TASK_TEMPLATE_DEPENDENCY : "requires"
    TASK_TEMPLATE ||--o{ TASK_TEMPLATE_REQUIRED_DOCUMENT : "needs doc"
    TASK_TEMPLATE ||--o{ TASK_TEMPLATE_RESOURCE : "links"
    TASK_TEMPLATE |o--o{ TASK : "instantiated as"

    CHECKLIST ||--o{ TASK : "contains"
    CHECKLIST ||--o| CERTIFICATE : "completes into"
    TASK ||--o{ TASK_DEPENDENCY : "depends on"
    TASK ||--o{ TASK_ATTACHMENT : "has"

    MEETING_TEMPLATE ||--o{ MEETING_MATERIAL : "has"
    MEETING_TEMPLATE ||--o{ USER_MEETING : "assigned as"

    KNOWLEDGE_CATEGORY |o--o{ KNOWLEDGE_CATEGORY : "parent of"
    KNOWLEDGE_CATEGORY |o--o{ ARTICLE : "categorizes"
    ARTICLE ||--o{ ATTACHMENT : "has"
    ARTICLE ||--o{ ARTICLE_VIEW : "viewed in"
    ARTICLE }o--o{ TAG : "tagged with"
    ARTICLE_TAG }o--|| ARTICLE : ""
    ARTICLE_TAG }o--|| TAG : ""

    NOTIFICATION_TEMPLATE |o--o{ NOTIFICATION : "renders"

    APP_USER |o--o{ FEEDBACK : "submits"
    DEPARTMENT |o--o{ FEEDBACK : "scopes"
```

*(Связь «многие-ко-многим» `ARTICLE }o--o{ TAG` физически реализована таблицей-связкой `ARTICLE_TAG`; на диаграмме показаны обе формы для наглядности.)*

### Ключевые атрибуты сущностей (сокращённо; полный перечень – в DDL, раздел 1.9)

- **app_user**(`id` PK, `email` UQ, `employee_id` UQ, `telegram_id` UQ, `first_name`, `department_id` FK, `role`, `level`, `is_active`, …)
- **mentorship**(`id` PK, `mentee_id` FK, `mentor_id` FK, `is_active`, CHECK `mentee_id <> mentor_id`)
- **invitation**(`id` PK, `token` UQ, `email`, `employee_id`, `role`, `status`, `expires_at`, `user_id` FK, …)
- **checklist_template**(`id` PK, `name`, `department_id` FK, `level`, `duration_days`, `status`, `version`, `is_default`)
- **task_template**(`id` PK, `template_id` FK, `title`, `category`, `order`, `due_days`, `assignee_role`, …)
- **checklist**(`id` PK, `user_id` FK, `template_id` FK, `status`, `start_date`, `due_date`, `mentor_id` FK, `hr_id` FK)
- **task**(`id` PK, `checklist_id` FK, `template_task_id` FK, `title`, `category`, `status`, `due_date`, `assignee_id` FK, `completed_by` FK)
- **article**(`id` PK, `slug` UQ, `title`, `content`, `category_id` FK, `author_id` FK, `status`, …)
- **tag**(`id` PK, `name` UQ, `slug` UQ) ; **article_tag**(`article_id` FK, `tag_id` FK, PK составной)

---

## 1.5. Текстовые ограничения на данные

Ограничения предметной области, сформулированные на естественном языке (по образцу из задания):

**Идентичность и оргструктура**

1. Каждый пользователь имеет ровно один e-mail, и e-mail уникален в системе.
2. Каждый пользователь имеет ровно один табельный номер (`employee_id`), уникальный в системе.
3. Telegram-аккаунт (если привязан) принадлежит ровно одному пользователю.
4. Пользователь принадлежит **0 или 1** отделу; отдел объединяет **0 или более** пользователей.
5. Каждый пользователь имеет ровно одну роль из множества {NEWBIE, MENTOR, HR, ADMIN}.

**Наставничество**
6. Наставник и подопечный – всегда **разные** пользователи (никто не наставник самому себе).
7. У новичка в каждый момент времени **не более одной активной** связи наставничества, но исторически их может быть несколько.
8. Один наставник может вести **0 или более** подопечных.

**Приглашения**
9. Приглашение находится ровно в одном статусе из {PENDING, USED, REVOKED}.
10. В системе может существовать **не более одного PENDING-приглашения** на один e-mail.
11. Приглашение в статусе USED ссылается ровно на одного созданного пользователя; PENDING/REVOKED – ни на одного.
12. Приглашение имеет срок действия (`expires_at` > `created_at`).

**Чек-листы и задачи**
13. Персональный чек-лист порождается ровно из одного шаблона и принадлежит ровно одному пользователю.
14. Задача принадлежит ровно одному чек-листу; чек-лист содержит **0 или более** задач.
15. Задача находится ровно в одном статусе из {PENDING, IN_PROGRESS, COMPLETED, BLOCKED, CANCELLED}.
16. Задача может зависеть от **0 или более** других задач **того же чек-листа**; зависимость не циклична и не ссылается на саму задачу. *(Самоссылка запрещена CHECK; «тот же чек-лист» и ацикличность – триггером/сервисным слоем, см. 1.9.)*
17. Прогресс чек-листа равен доле задач со статусом COMPLETED среди всех его задач (исключая CANCELLED).
18. Сертификат выдаётся **не более одного** на чек-лист (UNIQUE `checklist_id`) и только когда чек-лист в статусе COMPLETED. *(Условие «только при COMPLETED» обеспечивается транзакцией T3 / сервисным слоем – не выразимо одним FK/CHECK.)*

**Встречи**
19. Назначение встречи связывает ровно одного пользователя с ровно одним шаблоном встречи; пара (пользователь, шаблон) уникальна.
20. Шаблон встречи имеет **0 или более** материалов.

**База знаний**
21. Статья принадлежит **0 или 1** категории; категория содержит **0 или более** статей.
22. Категория имеет **0 или 1** родителя; глубина вложенности – **не более одного уровня** (родитель не может сам иметь родителя).
23. Статья помечена **0 или более** тегами; тег применён к **0 или более** статьям (M:N).
24. Вложение принадлежит ровно одной статье; при удалении статьи вложения удаляются.

**Эскалации, уведомления, обратная связь**
25. Эскалация находится ровно в одном статусе и движется только по разрешённым переходам статусной машины.
26. Отправленное уведомление имеет ровно один канал {TELEGRAM, EMAIL, BOTH} и ровно один статус {PENDING, SENT, FAILED}.
27. Отложенное уведомление повторяется не более `max_retries` раз. *(Очередь отложенных уведомлений `scheduled_notification` структурно повторяет `notification`, добавляя `retry_count`/`max_retries`/`scheduled_time`; опущена из ядра DDL – как и семейство таблиц аудита.)*
28. Анонимная обратная связь не хранит ссылку на пользователя (`user_id IS NULL`), но может хранить отдел.
29. Числовая оценка (rating) лежит в диапазоне 1..5.

---

## 1.6. Формализация ограничений

### 1.6.1. Функциональные зависимости (ФЗ)

Обозначим атрибуты по схеме `таблица.атрибут`. Ниже – основные ФЗ по сущностям (нетривиальные).

**department**

- `department.id → name, description, created_at`
- `department.name → id` *(name UNIQUE ⇒ ключ-кандидат)*

**app_user**

- `app_user.id → email, employee_id, telegram_id, first_name, last_name, department_id, role, level, is_active, hire_date`
- `app_user.email → id` *(email UNIQUE)*
- `app_user.employee_id → id` *(employee_id UNIQUE)*
- `app_user.telegram_id → id` *(telegram_id UNIQUE, но NULLable ⇒ ФЗ выполняется лишь на строках с непустым telegram_id)*

⇒ ключи-кандидаты – `id`, `email`, `employee_id` (каждый UNIQUE **и** NOT NULL). `telegram_id` объявлен UNIQUE, но **NULLable**, поэтому строгим ключом-кандидатом не является (допускает несколько NULL) – это «частичный» идентификатор для строк с непустым `telegram_id`. За первичный ключ выбран суррогат `id` (обоснование в разделе 3).

**mentorship**

- `mentorship.id → mentee_id, mentor_id, is_active, created_at`
- Бизнес-ограничение (частичная уникальность): `mentee_id → mentor_id` **при `is_active = true`** (у новичка ≤ 1 активный наставник). Это не «чистая» ФЗ на всём отношении, а ФЗ на подмножестве строк – реализуется частичным уникальным индексом.

**invitation**

- `invitation.id → token, email, employee_id, role, status, expires_at, department_id, mentor_id, user_id`
- `invitation.token → id` *(token UNIQUE)*
- Ограничение: `status = 'USED' ⇒ user_id IS NOT NULL`; `status ≠ 'USED' ⇒ user_id IS NULL` (CHECK-зависимость, см. 1.9).

**checklist_template**

- `checklist_template.id → name, department_id, level, duration_days, status, version, is_default`

**task_template**

- `task_template.id → template_id, title, category, "order", due_days, assignee_role, auto_assign`

**checklist**

- `checklist.id → user_id, template_id, status, start_date, due_date, mentor_id, hr_id, completed_at`
- Производные (вычислимые) показатели `completed_tasks`, `total_tasks`, `progress_percentage` зависят **не от ключа `checklist.id`, а от множества связанных строк `task`** (агрегатные зависимости). В итоговой схеме они **исключены** и вычисляются представлением `v_checklist_progress`; денормализация допускается лишь осознанно (разделы 1.7, 3).

**task**

- `task.id → checklist_id, template_task_id, title, category, status, "order", due_date, assignee_id, completed_at, completed_by`

**article** *(ФЗ итоговой схемы)*

- `article.id → slug, title, content, category_id, author_id, status, published_at`
- `article.slug → id` *(slug UNIQUE)*

В «сырой» (донормализованной) версии у статьи были ещё два атрибута, **исключённые** из итоговой схемы:

- `view_count` – агрегатно зависит от строк `article_view` (производный счётчик, денормализация);
- `article.author_id → author_name` – имя автора дублировалось из `app_user` (транзитивная зависимость). Оба устранены при нормализации (раздел 1.8, решение D-3).

**tag / article_tag**

- `tag.id → name, slug`; `tag.name → id`; `tag.slug → id`
- `article_tag(article_id, tag_id)` – полностью ключевое отношение (оба атрибута образуют ключ), неключевых атрибутов нет.

**user_meeting**

- `user_meeting.id → user_id, meeting_id, status, scheduled_at, completed_at, rating, google_calendar_event_id`
- `(user_id, meeting_id) → id` *(пара UNIQUE ⇒ альтернативный ключ)*

**certificate**

- `certificate.id → cert_uid, user_id, checklist_id, issued_at`
- `certificate.cert_uid → id`; `certificate.checklist_id → id` *(checklist_id UNIQUE ⇒ 1:1 с чек-листом)*

### 1.6.2. Многозначные зависимости (МЗ)

Многозначные зависимости возникают там, где у сущности есть **два независимых многозначных факта**. Классический пример в нашей области – статья базы знаний:

- статья помечена многими **тегами**;
- к статье приложено много **вложений**;
- эти два факта **независимы** друг от друга.

Если поместить их в одно отношение `ARTICLE_RAW(article_id, tag_name, attachment_name)`, возникнут МЗ:

> `article_id →→ tag_name`  и  `article_id →→ attachment_name`

Наличие нетривиальных МЗ при отсутствии соответствующих ФЗ означает нарушение **4НФ** и порождает «фантомные» строки-комбинации (см. разбор в 1.8.2). Устранение – проекции `(article_id, tag)` и `(article_id, attachment)`, физически реализованные как связка `article_tag(article_id, tag_id)` (тег вынесен в сущность `tag`) и `attachment(article_id, …)`; это и заложено в итоговой схеме.

Аналогичные независимые многозначные факты:

- `task_template →→ required_document` и `task_template →→ resource` (требуемые документы и учебные ресурсы задачи независимы) ⇒ разнесены в `task_template_required_document` и `task_template_resource`;
- `meeting_template →→ material` и `meeting_template →→ user_meeting` (материалы и назначения независимы) ⇒ уже разнесены.

### 1.6.3. Зависимости включения (ссылочная целостность)

Каждая ФЗ-связь между сущностями подкреплена **зависимостью включения** (внешним ключом), например:
`task.checklist_id ⊆ checklist.id`, `checklist.user_id ⊆ app_user.id`, `article_tag.tag_id ⊆ tag.id` и т. д. Полный перечень – в DDL (раздел 1.9).

---

## 1.7. Нормализация

Проектирование велось «снизу вверх»: от черновой «широкой» таблицы к нормализованной схеме. Покажем устранение аномалий по ступеням на примере **онбординг-журнала**.

### Исходное универсальное отношение (UNF/«сырое»)

```text
ONBOARDING_RAW(
  task_id, task_title, task_category, task_status, task_completed_at,
  checklist_id, checklist_status, checklist_due_date,
  template_id, template_name, template_duration_days,
  employee_id, employee_email, employee_name, department_id, department_name,
  mentor_id, mentor_name,
  task_required_documents,   -- список через запятую: "NDA, Договор, Согласие на ПДн"
  task_tags                  -- список через запятую: "security, paperwork"
)
```

### Шаг 1. Первая нормальная форма (1НФ)

**Проблема:** атрибуты `task_required_documents` и `task_tags` хранят **списки значений** в одной ячейке (нарушение атомарности). Нельзя по-человечески искать «все задачи, требующие NDA», нельзя сослаться на документ как на сущность.

**Решение:** вынести многозначные атрибуты в отдельные строки/таблицы.
⇒ `task_required_document(task_id, document_name)`, а теги – через связку `article_tag`/`task_tag`.

После шага все атрибуты атомарны, у отношения есть ключ `task_id` (для основной части).

### Шаг 2. Вторая нормальная форма (2НФ)

2НФ требует отсутствия зависимости неключевых атрибутов от **части** составного ключа. В исходном «журнале строк выполнения» (где каждая строка – задача, порождённая отдельной задачей-шаблоном) естественным составным ключом служит `(checklist_id, template_task_id)`. *(В итоговой схеме экземпляр задачи получает суррогатный ключ `task.id`, а `template_task_id` делается NULLable – для задач, добавленных вручную; здесь же мы рассуждаем о донормализованном журнале.)* Тогда:

- `template_task_id → task_title, task_category, template_id` – зависимость от **части** ключа (свойства задачи-шаблона не зависят от конкретного чек-листа);
- `checklist_id → checklist_status, checklist_due_date, employee_id` – тоже от части ключа.

**Аномалия:** название и категория задачи-шаблона дублируются в каждом чек-листе, где она используется; правка названия требует обновления тысяч строк.

**Решение:** разнести на `task_template` (свойства шаблона задачи) и `task` (экземпляр задачи в чек-листе со ссылкой `template_task_id`).

### Шаг 3. Третья нормальная форма (3НФ) и НФБК

Возьмём промежуточное (донормализованное) отношение строки журнала с ключом `task_id`, в которое «втянуты» атрибуты сотрудника, отдела, шаблона и наставника. Оно содержит транзитивные зависимости (имена атрибутов – из исходного широкого отношения, до декомпозиции):

- `task_id → checklist_id → employee_id → employee_email` (e-mail сотрудника зависит от задачи **транзитивно**, через чек-лист и пользователя);
- `task_id → checklist_id → employee_id → department_id → department_name`;
- `task_id → checklist_id → template_id → template_name, template_duration_days`;
- `task_id → … → mentor_id → mentor_name`.

**Аномалии 3НФ** (детально в 1.8.1):

- *обновления* – переименование отдела требует правки всех строк задач сотрудников отдела;
- *вставки* – нельзя завести отдел без сотрудника с задачей;
- *удаления* – удалив последнюю задачу сотрудника, теряем сведения о его отделе/наставнике.

**Решение:** декомпозиция в проекции, где каждый неключевой атрибут зависит **только от ключа целиком** и каждый детерминант – ключ-кандидат:

| Отношение | Ключ | Детерминанты |
| --- | --- | --- |
| `department(id, name, …)` | id | id → name |
| `app_user(id, email, employee_id, department_id, …)` | id (альт.: email, employee_id) | id → всё; email/employee_id → id (telegram_id – частичный, NULLable) |
| `checklist_template(id, name, duration_days, …)` | id | id → всё |
| `task_template(id, template_id, title, category, …)` | id | id → всё |
| `checklist(id, user_id, template_id, status, …)` | id | id → всё |
| `task(id, checklist_id, template_task_id, status, …)` | id | id → всё |
| `mentorship(id, mentee_id, mentor_id, …)` | id | id → всё |

Для перечисленных отношений каждый детерминант является ключом-кандидатом ⇒ они в **НФБК (BCNF)**. Остальные базовые отношения имеют единственный нетривиальный детерминант – суррогатный (или альтернативный UNIQUE) ключ – и потому также в НФБК. Отдельно отметим `notification_template`: версии шаблона с одинаковыми `(name, channel, language)` различаются по `version`/`is_active`, поэтому `(name, channel, language)` **не** детерминирует тело – ФЗ с неключевым детерминантом нет, НФБК сохраняется (уникальность активной версии задана частичным индексом `uq_template_active_per_key`).

### Шаг 4. Четвёртая нормальная форма (4НФ)

Как показано в 1.6.2, независимые многозначные факты (теги статьи и вложения статьи; документы и ресурсы задачи-шаблона) разнесены по отдельным таблицам-связкам, что устраняет МЗ. Декомпозиция при МЗ – **без потерь** (теорема Фейгина): `ARTICLE_RAW = π(article_id, tag) ⋈ π(article_id, attachment)` восстанавливает исходное отношение тогда и только тогда, когда выполняется `article_id →→ tag` – что и имеет место. Итоговая схема находится в **4НФ**.

### Итоговая нормализованная схема (сводно)

27 базовых отношений в 3НФ/НФБК (полный DDL – раздел 1.9). Производные счётчики (`progress_percentage`, `completed_tasks`, `total_tasks`, `view_count`, `usage_count`) **исключены** из нормализованной модели и при необходимости возвращаются как контролируемая денормализация под нагрузку чтения (раздел 3, решение D-3) с поддержкой исключительно в транзакциях/триггерах.

---

## 1.8. Анализ недонормализованной схемы *(обязательно)*

### 1.8.1. Пример нарушения 3НФ: транзитивная зависимость (отдел в журнале задач)

Рассмотрим «сырое» отношение, объединяющее задачу и сведения о сотруднике/отделе:

```text
TASK_FLAT(task_id PK, task_title, task_status,
          employee_id, employee_email, department_id, department_name)
```

ФЗ: `task_id → employee_id`, `employee_id → department_id`, `department_id → department_name`.
⇒ транзитивная зависимость `task_id → department_id → department_name`. Неключевой атрибут `department_name` зависит от неключевого `department_id` – **нарушение 3НФ**.

**Какая аномалия и когда проявляется:**

- **Аномалия обновления.** Отдел «Бэкенд» переименовали в «Платформенная разработка». В `TASK_FLAT` название отдела хранится в **каждой** строке задачи каждого сотрудника отдела – сотни-тысячи строк. Если обновить не все (сбой на середине, пропущенная партия) – в БД одновременно «Бэкенд» и «Платформенная разработка» для одного `department_id`. Данные противоречивы.

  *Сценарий:* HR на дашборде группирует просроченные задачи по названию отдела – и видит один и тот же отдел дважды с разными суммами.

- **Аномалия вставки.** Только что создали отдел «Аналитика», сотрудников и задач в нём пока нет. В `TASK_FLAT` **негде** записать факт существования отдела – строка требует `task_id`. Справочник отделов невозможно вести без задач.

- **Аномалия удаления.** У сотрудника закрыли/удалили последнюю задачу. Вместе со строкой исчезают `employee_email`, `department_name` – теряем сведения о сотруднике и его отделе, хотя сотрудник из компании не уволен.

**Почему нормализация решает проблему.** Декомпозиция в `task(…, employee_id)`, `app_user(id, email, department_id)`, `department(id, name)` устраняет дублирование: название отдела хранится **в одном месте**. Переименование – один `UPDATE` одной строки; отдел существует независимо от задач; удаление задачи не затрагивает данные сотрудника и отдела. Связи поддержаны внешними ключами.

### 1.8.2. Пример нарушения 4НФ: многозначная зависимость (теги × вложения статьи)

```text
ARTICLE_RAW(article_id, tag_name, attachment_name)
```

У статьи №7 два тега (`security`, `hr`) и два вложения (`policy.pdf`, `form.docx`). Эти факты независимы, но в одной таблице их приходится комбинировать:

| article_id | tag_name | attachment_name |
| --- | --- | --- |
| 7 | security | policy.pdf |
| 7 | security | form.docx |
| 7 | hr | policy.pdf |
| 7 | hr | form.docx |

**Аномалия:** чтобы сохранить 2 тега и 2 вложения, нужно **2 × 2 = 4** строки (декартово произведение). Добавление третьего тега требует добавить его в паре с **каждым** вложением (ещё 2 строки), иначе нарушается «независимость» и появляется ложная корреляция «тег ↔ вложение». Это нарушение **4НФ** из-за МЗ `article_id →→ tag_name | attachment_name`.

**Почему нормализация решает проблему.** Декомпозиция на `article_tag(article_id, tag_id)` и `attachment(article_id, …)` хранит 2 + 2 = 4 факта в **4 строках суммарно**, без размножения, и позволяет менять теги и вложения независимо.

### 1.8.3. Дополнительно: денормализованный счётчик и аномалия рассогласования

В исходном проекте `checklist.progress_percentage`, `completed_tasks`, `total_tasks` хранятся явно (денормализация). Это создаёт риск **рассинхронизации** счётчика с фактическим состоянием `task`: при сбое транзакции или параллельном завершении задач (lost update) счётчик «25 %» при реально завершённых 60 % задач. Нормализованная модель вычисляет прогресс агрегатом; денормализация возвращается осознанно (раздел 3) с защитой блокировкой строки (раздел 1.11).

---

## 1.9. SQL DDL

Скрипт создания БД (PostgreSQL 18). Включает перечисления, таблицы, первичные и внешние ключи, ограничения целостности, индексы и одно представление. Приведено ядро схемы (27 базовых отношений) плюс таблицы аудита, на которые опираются транзакции раздела 1.11 (`invitation_status_history`, `task_completion_history`, `escalation_status_history`); прочие `*_history` строятся по тем же шаблонам и опущены ради компактности. Скрипт самодостаточен и проверен запуском на PostgreSQL 18 (см. раздел 2.2).

```sql
-- Расширение pgcrypto: gen_random_bytes() для генерации токенов (Q2).
-- gen_random_uuid() встроена в PostgreSQL 18, но pgcrypto не помешает.
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- =========================================================================
-- 0. ПЕРЕЧИСЛЕНИЯ (справочные домены)
-- =========================================================================
CREATE TYPE user_role          AS ENUM ('NEWBIE', 'MENTOR', 'HR', 'ADMIN');
CREATE TYPE employee_level      AS ENUM ('JUNIOR', 'MIDDLE', 'SENIOR', 'LEAD');
CREATE TYPE invitation_status   AS ENUM ('PENDING', 'USED', 'REVOKED');
CREATE TYPE template_status     AS ENUM ('DRAFT', 'ACTIVE', 'ARCHIVED', 'DEPRECATED');
CREATE TYPE progress_status     AS ENUM ('PENDING', 'IN_PROGRESS', 'COMPLETED', 'BLOCKED', 'CANCELLED');
CREATE TYPE task_category       AS ENUM ('DOCUMENTATION','INTRODUCTION','TECHNICAL','TRAINING',
                                         'MEETING','PAPERWORK','SECURITY','HR','OTHER');
CREATE TYPE article_status      AS ENUM ('DRAFT', 'PUBLISHED', 'ARCHIVED');
CREATE TYPE attachment_type     AS ENUM ('FILE', 'LINK', 'EMBED');
CREATE TYPE meeting_type        AS ENUM ('HR', 'SECURITY', 'TEAM', 'MANAGER', 'OTHER');
CREATE TYPE meeting_status      AS ENUM ('SCHEDULED', 'COMPLETED', 'MISSED', 'CANCELLED');
CREATE TYPE material_type       AS ENUM ('FILE', 'NOTE', 'URL');
CREATE TYPE escalation_type     AS ENUM ('HR', 'MENTOR', 'IT', 'GENERAL');
CREATE TYPE escalation_source   AS ENUM ('MANUAL','AUTO_OVERDUE','AUTO_SEARCH_FAILED','AUTO_NO_ANSWER');
CREATE TYPE escalation_status   AS ENUM ('PENDING','ASSIGNED','IN_PROGRESS','RESOLVED','REJECTED','CLOSED');
CREATE TYPE notification_type   AS ENUM ('TASK_REMINDER','MEETING_REMINDER','ONBOARDING_EVENT','GENERAL','ESCALATION');
CREATE TYPE notification_channel AS ENUM ('TELEGRAM', 'EMAIL', 'BOTH');
CREATE TYPE notification_status AS ENUM ('PENDING', 'SENT', 'FAILED');
CREATE TYPE feedback_kind       AS ENUM ('EXPERIENCE', 'PULSE', 'COMMENT');

-- =========================================================================
-- 1. ИДЕНТИЧНОСТЬ И ОРГСТРУКТУРА
-- =========================================================================
CREATE TABLE department (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ
);

CREATE TABLE app_user (
    id              INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    telegram_id     BIGINT UNIQUE,
    username        VARCHAR(100),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100),
    email           VARCHAR(255) NOT NULL UNIQUE,
    phone           VARCHAR(20),
    employee_id     VARCHAR(50)  NOT NULL UNIQUE,
    department_id   INT REFERENCES department(id) ON DELETE SET NULL,
    position        VARCHAR(100),
    level           employee_level,
    hire_date       TIMESTAMPTZ,
    password_hash   VARCHAR(255),
    role            user_role NOT NULL DEFAULT 'NEWBIE',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    is_verified     BOOLEAN NOT NULL DEFAULT FALSE,
    language        VARCHAR(10) NOT NULL DEFAULT 'ru',
    notification_telegram_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    notification_email_enabled    BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ,
    last_login_at   TIMESTAMPTZ,
    CONSTRAINT ck_user_email_lower CHECK (email = lower(email))
);
CREATE INDEX ix_app_user_department_id ON app_user(department_id);
CREATE INDEX ix_app_user_role          ON app_user(role);
-- Жизненный цикл: app_user и checklist НЕ удаляются физически (мягкое удаление:
-- is_active=FALSE / status=CANCELLED). Долговечные ссылки (certificate, article.author_id,
-- использованное invitation) защищены RESTRICT; CASCADE-связи на app_user (mentorship,
-- checklist, user_meeting, escalation, notification) – defense-in-depth для исключительных
-- сценариев (например GDPR-стирание) и в нормальной работе не срабатывают.

CREATE TABLE mentorship (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    mentee_id   INT NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    mentor_id   INT NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    notes       TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ,
    CONSTRAINT ck_mentorship_no_self CHECK (mentee_id <> mentor_id)
);
-- Ограничение «у новичка не более одного активного наставника»:
CREATE UNIQUE INDEX uq_mentorship_one_active_mentor
    ON mentorship(mentee_id) WHERE is_active;
-- частичный индекс выше покрывает только активные строки – нужен ещё полный
-- индекс под историю наставничества (#7) и каскад при удалении пользователя:
CREATE INDEX ix_mentorship_mentee ON mentorship(mentee_id);
CREATE INDEX ix_mentorship_mentor ON mentorship(mentor_id);

CREATE TABLE invitation (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    token         VARCHAR(64) NOT NULL UNIQUE,
    email         VARCHAR(255) NOT NULL,
    employee_id   VARCHAR(50)  NOT NULL,
    first_name    VARCHAR(100),
    last_name     VARCHAR(100),
    department_id INT REFERENCES department(id) ON DELETE SET NULL,
    position      VARCHAR(100),
    level         employee_level,
    role          user_role NOT NULL DEFAULT 'NEWBIE',
    mentor_id     INT REFERENCES app_user(id) ON DELETE SET NULL,
    status        invitation_status NOT NULL DEFAULT 'PENDING',
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at    TIMESTAMPTZ NOT NULL,
    used_at       TIMESTAMPTZ,
    -- USED-приглашение «закрепляет» созданного пользователя (ck_invitation_used_user);
    -- RESTRICT согласован с мягким удалением и не даёт «осиротить» статус USED (SET NULL
    -- нарушил бы CHECK, обнулив user_id у USED-строки):
    user_id       INT REFERENCES app_user(id) ON DELETE RESTRICT,
    CONSTRAINT ck_invitation_expiry CHECK (expires_at > created_at),
    -- согласованность статуса и ссылки на созданного пользователя:
    CONSTRAINT ck_invitation_used_user CHECK (
        (status = 'USED' AND user_id IS NOT NULL AND used_at IS NOT NULL)
        OR (status <> 'USED' AND user_id IS NULL)
    )
);
-- не более одного PENDING-приглашения на e-mail:
CREATE UNIQUE INDEX uq_invitation_pending_email
    ON invitation(lower(email)) WHERE status = 'PENDING';

-- Аудит смены статусов приглашения (шаблон *_status_history; используется в T1).
-- user_id/changed_by – без FK на app_user: журнал не должен «ломаться» при
-- эволюции справочников и фиксирует значения «как было» (см. D-6).
CREATE TABLE invitation_status_history (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    invitation_id INT NOT NULL REFERENCES invitation(id) ON DELETE CASCADE,
    user_id       INT NOT NULL,
    action        VARCHAR(50) NOT NULL,
    old_status    VARCHAR(50),
    new_status    VARCHAR(50),
    changed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    changed_by    INT,
    meta_data     JSONB
);
CREATE INDEX ix_inv_hist_inv_time ON invitation_status_history(invitation_id, changed_at);

-- =========================================================================
-- 2. ОНБОРДИНГ: ШАБЛОНЫ И ЭКЗЕМПЛЯРЫ
-- =========================================================================
CREATE TABLE checklist_template (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name          VARCHAR(200) NOT NULL,
    description   TEXT,
    department_id INT REFERENCES department(id) ON DELETE SET NULL,
    position      VARCHAR(100),
    level         employee_level,
    duration_days INT NOT NULL DEFAULT 30,
    default_assignee_role VARCHAR(50),
    status        template_status NOT NULL DEFAULT 'ACTIVE',
    version       INT NOT NULL DEFAULT 1,
    is_default    BOOLEAN NOT NULL DEFAULT FALSE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ,
    CONSTRAINT ck_template_duration CHECK (duration_days BETWEEN 1 AND 365)
);
-- не более одного шаблона «по умолчанию» на отдел:
CREATE UNIQUE INDEX uq_template_default_per_dept
    ON checklist_template(department_id) NULLS NOT DISTINCT WHERE is_default;

CREATE TABLE task_template (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    template_id   INT NOT NULL REFERENCES checklist_template(id) ON DELETE CASCADE,
    title         VARCHAR(200) NOT NULL,
    description   TEXT,
    instructions  TEXT,
    category      task_category NOT NULL DEFAULT 'DOCUMENTATION',
    "order"       INT NOT NULL DEFAULT 0,
    due_days      INT NOT NULL DEFAULT 1,
    estimated_minutes INT,
    assignee_role VARCHAR(50),
    auto_assign   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ,
    CONSTRAINT ck_tasktmpl_order CHECK ("order" >= 0),
    CONSTRAINT ck_tasktmpl_due   CHECK (due_days >= 0),
    CONSTRAINT ck_tasktmpl_estimate CHECK (estimated_minutes IS NULL OR estimated_minutes >= 1)
);
CREATE INDEX ix_task_template_template_id ON task_template(template_id);

-- Нормализация JSONB-массива depends_on в связку (1НФ + ссылочная целостность):
CREATE TABLE task_template_dependency (
    task_template_id    INT NOT NULL REFERENCES task_template(id) ON DELETE CASCADE,
    requires_task_template_id INT NOT NULL REFERENCES task_template(id) ON DELETE CASCADE,
    PRIMARY KEY (task_template_id, requires_task_template_id),
    CONSTRAINT ck_tasktmpl_dep_no_self CHECK (task_template_id <> requires_task_template_id)
);

-- Нормализация JSONB-массива required_documents и resources:
CREATE TABLE task_template_required_document (
    id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_template_id INT NOT NULL REFERENCES task_template(id) ON DELETE CASCADE,
    document_name VARCHAR(200) NOT NULL,
    UNIQUE (task_template_id, document_name)
);
CREATE TABLE task_template_resource (
    id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_template_id INT NOT NULL REFERENCES task_template(id) ON DELETE CASCADE,
    label VARCHAR(200) NOT NULL,
    url   VARCHAR(2000)
);

CREATE TABLE checklist (
    id           INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id      INT NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    template_id  INT NOT NULL REFERENCES checklist_template(id) ON DELETE RESTRICT,
    status       progress_status NOT NULL DEFAULT 'IN_PROGRESS',
    start_date   TIMESTAMPTZ NOT NULL,
    due_date     TIMESTAMPTZ NOT NULL,
    completed_at TIMESTAMPTZ,
    mentor_id    INT REFERENCES app_user(id) ON DELETE SET NULL,
    hr_id        INT REFERENCES app_user(id) ON DELETE SET NULL,
    notes        TEXT,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at   TIMESTAMPTZ,
    CONSTRAINT ck_checklist_dates CHECK (due_date >= start_date),
    CONSTRAINT ck_checklist_completed CHECK (status <> 'COMPLETED' OR completed_at IS NOT NULL)
    -- Примечание: столбец employee_id из исходной схемы УДАЛЁН как транзитивно
    -- зависимый (checklist.user_id -> app_user.employee_id). См. раздел 1.8.1.
    -- Счётчики progress_percentage/completed_tasks/total_tasks ИСКЛЮЧЕНЫ
    -- (вычислимы агрегатом). См. раздел 3, решение D-3.
);
CREATE INDEX ix_checklist_user_id  ON checklist(user_id);
CREATE INDEX ix_checklist_status   ON checklist(status);
CREATE INDEX ix_checklist_template ON checklist(template_id);  -- FK ON DELETE RESTRICT: индекс для проверки ссылок при удалении шаблона

CREATE TABLE task (
    id              INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    checklist_id    INT NOT NULL REFERENCES checklist(id) ON DELETE CASCADE,
    template_task_id INT REFERENCES task_template(id) ON DELETE SET NULL,
    title           VARCHAR(200) NOT NULL,
    description     TEXT,
    category        task_category NOT NULL,
    status          progress_status NOT NULL DEFAULT 'PENDING',
    "order"         INT NOT NULL DEFAULT 0,
    assignee_id     INT REFERENCES app_user(id) ON DELETE SET NULL,
    assignee_role   VARCHAR(50),
    due_date        TIMESTAMPTZ NOT NULL,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    completed_by    INT REFERENCES app_user(id) ON DELETE SET NULL,
    completion_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ,
    CONSTRAINT ck_task_completed_consistency CHECK (
        (status = 'COMPLETED') = (completed_at IS NOT NULL)
    )
);
-- Исправление найденной проблемы производительности: индекс на FK checklist_id
-- (в исходном проекте отсутствовал). См. раздел 2.2, замечание R-7.
CREATE INDEX ix_task_checklist_id ON task(checklist_id);
CREATE INDEX ix_task_assignee_status ON task(assignee_id, status);

-- Журнал завершения задач (событийный аудит; используется в T3):
CREATE TABLE task_completion_history (
    id           INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_id      INT NOT NULL REFERENCES task(id) ON DELETE CASCADE,
    checklist_id INT NOT NULL REFERENCES checklist(id) ON DELETE CASCADE,
    completed_by INT,
    completed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_task_compl_hist_cl ON task_completion_history(checklist_id, completed_at);

CREATE TABLE task_dependency (
    task_id          INT NOT NULL REFERENCES task(id) ON DELETE CASCADE,
    requires_task_id INT NOT NULL REFERENCES task(id) ON DELETE CASCADE,
    PRIMARY KEY (task_id, requires_task_id),
    CONSTRAINT ck_task_dep_no_self CHECK (task_id <> requires_task_id)
    -- «обе задачи одного чек-листа» (#16) и ацикличность не выразимы декларативно
    -- (зависят от других строк) – проверяются триггером/сервисным слоем.
);

CREATE TABLE task_attachment (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_id     INT NOT NULL REFERENCES task(id) ON DELETE CASCADE,
    filename    VARCHAR(500) NOT NULL,
    url         VARCHAR(2000) NOT NULL,
    uploaded_by INT REFERENCES app_user(id) ON DELETE SET NULL,
    uploaded_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_task_attachment_task ON task_attachment(task_id);  -- FK CASCADE

CREATE TABLE certificate (
    id           INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cert_uid     VARCHAR(36) NOT NULL UNIQUE,
    -- сертификат – долговечный артефакт-доказательство: RESTRICT защищает его от
    -- каскадного удаления (чек-лист/пользователя архивируют, а не удаляют физически):
    user_id      INT NOT NULL REFERENCES app_user(id) ON DELETE RESTRICT,
    checklist_id INT NOT NULL UNIQUE REFERENCES checklist(id) ON DELETE RESTRICT,
    hr_id        INT REFERENCES app_user(id) ON DELETE SET NULL,
    mentor_id    INT REFERENCES app_user(id) ON DELETE SET NULL,
    issued_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =========================================================================
-- 3. ВСТРЕЧИ
-- =========================================================================
CREATE TABLE meeting_template (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title         VARCHAR(200) NOT NULL,
    description   TEXT,
    type          meeting_type NOT NULL,
    department_id INT REFERENCES department(id) ON DELETE SET NULL,
    position      VARCHAR(100),
    level         employee_level,
    is_mandatory  BOOLEAN NOT NULL DEFAULT TRUE,
    "order"       INT NOT NULL DEFAULT 0,
    deadline_days INT NOT NULL DEFAULT 7,
    duration_minutes INT NOT NULL DEFAULT 60,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ,
    CONSTRAINT ck_meeting_duration CHECK (duration_minutes > 0)
);

CREATE TABLE meeting_material (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    meeting_id  INT NOT NULL REFERENCES meeting_template(id) ON DELETE CASCADE,
    title       VARCHAR(200) NOT NULL,
    description VARCHAR(500),
    url         VARCHAR(500),
    content     VARCHAR(5000),
    type        material_type NOT NULL,
    "order"     INT NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_meeting_material_meeting ON meeting_material(meeting_id);  -- FK CASCADE

CREATE TABLE user_meeting (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     INT NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    meeting_id  INT NOT NULL REFERENCES meeting_template(id) ON DELETE CASCADE,
    status      meeting_status NOT NULL DEFAULT 'SCHEDULED',
    scheduled_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    feedback    TEXT,
    rating      INT,
    google_calendar_event_id VARCHAR(255),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ,
    CONSTRAINT uq_user_meeting UNIQUE (user_id, meeting_id),
    CONSTRAINT ck_user_meeting_rating CHECK (rating IS NULL OR rating BETWEEN 1 AND 5),
    CONSTRAINT ck_user_meeting_completed CHECK (status <> 'COMPLETED' OR completed_at IS NOT NULL)
);
CREATE INDEX ix_user_meeting_user    ON user_meeting(user_id);
CREATE INDEX ix_user_meeting_meeting ON user_meeting(meeting_id);  -- FK CASCADE

-- =========================================================================
-- 4. БАЗА ЗНАНИЙ
-- =========================================================================
CREATE TABLE knowledge_category (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    slug        VARCHAR(200) NOT NULL UNIQUE,
    description TEXT,
    parent_id   INT REFERENCES knowledge_category(id) ON DELETE SET NULL,
    "order"     INT NOT NULL DEFAULT 0,
    department_id INT REFERENCES department(id) ON DELETE SET NULL,
    icon        VARCHAR(50),
    color       VARCHAR(20),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ,
    CONSTRAINT ck_category_no_self_parent CHECK (parent_id IS NULL OR parent_id <> id)
    -- Ограничение «не более одного уровня вложенности» (родитель не имеет
    -- родителя) не выражается чистым FK и поддерживается триггером/сервисом.
);

CREATE TABLE tag (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,
    slug        VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(500),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ
);

CREATE TABLE article (
    id           INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title        VARCHAR(500) NOT NULL,
    slug         VARCHAR(500) NOT NULL UNIQUE,
    content      TEXT NOT NULL,
    excerpt      TEXT,
    category_id  INT REFERENCES knowledge_category(id) ON DELETE SET NULL,
    author_id    INT NOT NULL REFERENCES app_user(id) ON DELETE RESTRICT,
    department_id INT REFERENCES department(id) ON DELETE SET NULL,
    position     VARCHAR(100),
    level        employee_level,
    status       article_status NOT NULL DEFAULT 'DRAFT',
    is_pinned    BOOLEAN NOT NULL DEFAULT FALSE,
    is_featured  BOOLEAN NOT NULL DEFAULT FALSE,
    meta_title   VARCHAR(200),
    meta_description VARCHAR(500),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at   TIMESTAMPTZ,
    published_at TIMESTAMPTZ,
    -- author_name УДАЛЁН (дублировал app_user; вычисляется JOIN). См. 1.8 / р.3.
    CONSTRAINT ck_article_published CHECK (
        status <> 'PUBLISHED' OR published_at IS NOT NULL
    )
);
CREATE INDEX ix_article_category ON article(category_id);
CREATE INDEX ix_article_status   ON article(status);

CREATE TABLE article_tag (
    article_id INT NOT NULL REFERENCES article(id) ON DELETE CASCADE,
    tag_id     INT NOT NULL REFERENCES tag(id)     ON DELETE CASCADE,
    PRIMARY KEY (article_id, tag_id)
);
CREATE INDEX ix_article_tag_tag ON article_tag(tag_id);

CREATE TABLE attachment (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    article_id  INT NOT NULL REFERENCES article(id) ON DELETE CASCADE,
    name        VARCHAR(500) NOT NULL,
    type        attachment_type NOT NULL,
    url         VARCHAR(2000) NOT NULL,
    file_size   INT,
    mime_type   VARCHAR(100),
    "order"     INT NOT NULL DEFAULT 0,
    is_downloadable BOOLEAN NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_attachment_article ON attachment(article_id);

CREATE TABLE article_view (
    id         INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    article_id INT NOT NULL REFERENCES article(id) ON DELETE CASCADE,
    user_id    INT REFERENCES app_user(id) ON DELETE SET NULL,
    viewed_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_article_view_article_time ON article_view(article_id, viewed_at DESC);

-- =========================================================================
-- 5. ЭСКАЛАЦИИ, УВЕДОМЛЕНИЯ, ОБРАТНАЯ СВЯЗЬ
-- =========================================================================
CREATE TABLE escalation (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     INT NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    type        escalation_type   NOT NULL,
    source      escalation_source NOT NULL DEFAULT 'MANUAL',
    reason      TEXT,
    context     JSONB NOT NULL DEFAULT '{}'::jsonb,  -- осознанно schemaless (р.3, D-5)
    status      escalation_status NOT NULL DEFAULT 'PENDING',
    assigned_to INT REFERENCES app_user(id) ON DELETE SET NULL,
    related_entity_type VARCHAR(50),
    related_entity_id   INT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ,
    resolved_at TIMESTAMPTZ
);
CREATE INDEX ix_escalation_status   ON escalation(status);
CREATE INDEX ix_escalation_assigned ON escalation(assigned_to);
CREATE INDEX ix_escalation_user     ON escalation(user_id);  -- FK CASCADE + «эскалации пользователя»

-- Аудит смены статусов эскалации (тот же шаблон *_status_history, что и invitation_status_history;
-- прочие журналы статусов строятся идентично и опущены ради компактности):
CREATE TABLE escalation_status_history (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    escalation_id INT NOT NULL REFERENCES escalation(id) ON DELETE CASCADE,
    user_id       INT NOT NULL,
    action        VARCHAR(50) NOT NULL,
    old_status    VARCHAR(50),
    new_status    VARCHAR(50),
    changed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    changed_by    INT,
    meta_data     JSONB
);
CREATE INDEX ix_esc_hist_esc_time ON escalation_status_history(escalation_id, changed_at);

CREATE TABLE notification_template (
    id        INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    channel   VARCHAR(20)  NOT NULL CHECK (channel IN ('TELEGRAM', 'EMAIL')),  -- канонические значения: шаблон рендерится под один канал
    language  VARCHAR(10)  NOT NULL DEFAULT 'en',
    subject   VARCHAR(500),
    body_html TEXT,
    body_text TEXT,
    version   INT NOT NULL DEFAULT 1,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_default BOOLEAN NOT NULL DEFAULT FALSE,
    variables JSONB NOT NULL DEFAULT '[]'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by INT REFERENCES app_user(id) ON DELETE SET NULL
);
-- не более одного АКТИВНОГО шаблона на (name, channel, language);
-- неактивных (архивных) версий допускается сколько угодно:
CREATE UNIQUE INDEX uq_template_active_per_key
    ON notification_template(name, channel, language) WHERE is_active;

CREATE TABLE notification (
    id          INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     INT NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    template_id INT REFERENCES notification_template(id) ON DELETE SET NULL,
    recipient_telegram_id BIGINT,
    recipient_email VARCHAR(255),
    type        notification_type NOT NULL,
    channel     notification_channel NOT NULL,
    subject     VARCHAR(500),
    body        TEXT NOT NULL,
    data        JSONB NOT NULL DEFAULT '{}'::jsonb,
    status      notification_status NOT NULL DEFAULT 'PENDING',
    error_message VARCHAR(1000),
    scheduled_for TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    sent_at     TIMESTAMPTZ,
    delivered_at TIMESTAMPTZ,
    read_at     TIMESTAMPTZ,
    CONSTRAINT ck_notification_channel_target CHECK (
        recipient_telegram_id IS NOT NULL OR recipient_email IS NOT NULL
    )
);
CREATE INDEX ix_notification_user     ON notification(user_id);
CREATE INDEX ix_notification_type     ON notification(type);
CREATE INDEX ix_notification_template ON notification(template_id);  -- FK

CREATE TABLE feedback (
    id            INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kind          feedback_kind NOT NULL,
    user_id       INT REFERENCES app_user(id) ON DELETE SET NULL,  -- NULL для анонимных
    is_anonymous  BOOLEAN NOT NULL DEFAULT FALSE,
    rating        INT,            -- для EXPERIENCE/PULSE
    comment       TEXT,           -- для COMMENT
    department_id INT REFERENCES department(id) ON DELETE SET NULL,
    position_level employee_level,
    reply         TEXT,
    replied_at    TIMESTAMPTZ,
    replied_by    INT REFERENCES app_user(id) ON DELETE SET NULL,
    allow_contact BOOLEAN NOT NULL DEFAULT FALSE,
    contact_email VARCHAR(255),
    submitted_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT ck_feedback_rating CHECK (rating IS NULL OR rating BETWEEN 1 AND 5),
    CONSTRAINT ck_feedback_anon CHECK (NOT is_anonymous OR user_id IS NULL),
    -- контактный e-mail – только при явном разрешении на контакт:
    CONSTRAINT ck_feedback_contact CHECK (allow_contact OR contact_email IS NULL),
    -- полезная нагрузка строго по виду: оценка ⇔ EXPERIENCE/PULSE, текст ⇔ COMMENT:
    CONSTRAINT ck_feedback_kind_payload CHECK (
        (kind IN ('EXPERIENCE','PULSE') AND rating IS NOT NULL AND comment IS NULL)
        OR (kind = 'COMMENT' AND comment IS NOT NULL AND rating IS NULL)
    )
);
CREATE INDEX ix_feedback_dept_kind ON feedback(department_id, kind);

-- =========================================================================
-- 6. ПРЕДСТАВЛЕНИЕ: актуальный прогресс чек-листов (замена денормализации)
-- =========================================================================
CREATE VIEW v_checklist_progress AS
SELECT c.id AS checklist_id,
       c.user_id,
       c.status,
       count(t.id) FILTER (WHERE t.status <> 'CANCELLED')                  AS total_tasks,
       count(t.id) FILTER (WHERE t.status = 'COMPLETED')                   AS completed_tasks,
       COALESCE(round(100.0 * count(t.id) FILTER (WHERE t.status = 'COMPLETED')
                / NULLIF(count(t.id) FILTER (WHERE t.status <> 'CANCELLED'), 0)), 0)::int
                                                                           AS progress_percentage
FROM checklist c
LEFT JOIN task t ON t.checklist_id = c.id
GROUP BY c.id;
```

---

## 1.10. SQL DML

Ниже – запросы, покрывающие ключевые функциональные требования. Для каждого указано: **(ФТ)** реализуемое требование, **(Пользователь)** потенциальный пользователь, **(Зачем)** ценность для системы.

### Базовые операции (CRUD)

**Q1 – Создание (C). Завести отдел.**
*(ФТ: FR-1; Пользователь: администратор; Зачем: основа оргструктуры, на неё ссылаются пользователи, шаблоны, статьи.)*

```sql
INSERT INTO department (name, description)
VALUES ('Платформенная разработка', 'Команды инфраструктуры и core-сервисов')
RETURNING id;
```

**Q2 – Создание (C). Выпустить приглашение новичку с предназначенным наставником.**
*(ФТ: FR-1; Пользователь: HR; Зачем: единственный легитимный способ завести нового сотрудника.)*

```sql
INSERT INTO invitation (token, email, employee_id, first_name, department_id,
                        role, level, mentor_id, expires_at)
VALUES (encode(gen_random_bytes(24), 'hex'), 'ivanov@corp.ru', 'EMP-10042',
        'Иван', 3, 'NEWBIE', 'JUNIOR', 57, now() + interval '7 days')
RETURNING id, token;
```

**Q3 – Чтение (R). Задачи чек-листа в порядке выполнения.**
*(ФТ: FR-3; Пользователь: новичок в Telegram-боте; Зачем: главный экран «что мне делать сегодня».)*

```sql
SELECT t.id, t."order", t.title, t.category, t.status, t.due_date,
       (t.due_date < now() AND t.status <> 'COMPLETED') AS is_overdue
FROM task t
WHERE t.checklist_id = :checklist_id
ORDER BY t."order", t.due_date;
```

**Q4 – Изменение (U). Отметить задачу выполненной.**
*(ФТ: FR-3; Пользователь: новичок/наставник; Зачем: фиксирует факт выполнения – основа прогресса.)*

```sql
UPDATE task
SET status = 'COMPLETED',
    completed_at = now(),
    completed_by = :actor_id,
    completion_notes = :notes,
    updated_at = now()
WHERE id = :task_id AND status <> 'COMPLETED';
```

**Q5 – Изменение (U). Мягкое удаление (деактивация) пользователя.**
*(ФТ: FR-1; Пользователь: HR; Зачем: сотрудник ушёл, но историю и аудит нужно сохранить – физическое удаление недопустимо.)*

```sql
UPDATE app_user
SET is_active = FALSE, updated_at = now()
WHERE id = :user_id;
```

**Q6 – Удаление (D). Отозвать неиспользованное приглашение.**
*(ФТ: FR-1; Пользователь: HR; Зачем: ошибочно созданное PENDING-приглашение нужно убрать, освободив e-mail.)*

```sql
DELETE FROM invitation
WHERE id = :invitation_id AND status = 'PENDING';
```

**Q7 – Чтение (R). Активные подопечные наставника с их прогрессом.**
*(ФТ: FR-2, FR-3; Пользователь: наставник; Зачем: рабочий экран наставника – кого вести и кто отстаёт.)*

```sql
SELECT u.id, u.first_name, u.last_name, p.progress_percentage, cl.status, cl.due_date
FROM mentorship m
JOIN app_user u ON u.id = m.mentee_id
LEFT JOIN LATERAL (                        -- текущий (последний) чек-лист новичка – одна строка на подопечного
    SELECT id, status, due_date FROM checklist
    WHERE user_id = u.id ORDER BY created_at DESC LIMIT 1
) cl ON TRUE
LEFT JOIN v_checklist_progress p ON p.checklist_id = cl.id
WHERE m.mentor_id = :mentor_id AND m.is_active
ORDER BY p.progress_percentage NULLS LAST;
```

### Сложные запросы (ценность схемы)

**Q8 – Дашборд адаптации по отделам.** `JOIN` + `GROUP BY` + агрегаты + фильтрация по нескольким связанным таблицам.
*(ФТ: FR-1/FR-3 (НФТ: производительность чтения); Пользователь: HR-руководитель; Зачем: за один запрос видно, где онбординг буксует.)*

```sql
SELECT d.name AS department,
       count(DISTINCT c.id)                                   AS checklists_total,
       count(DISTINCT c.id) FILTER (WHERE c.status = 'COMPLETED') AS completed,
       count(DISTINCT c.id) FILTER (
            WHERE c.status <> 'COMPLETED' AND c.due_date < now()) AS overdue,
       round(avg(p.progress_percentage), 1)                   AS avg_progress
FROM department d
JOIN app_user u   ON u.department_id = d.id AND u.role = 'NEWBIE'
JOIN checklist c  ON c.user_id = u.id
JOIN v_checklist_progress p ON p.checklist_id = c.id
GROUP BY d.id, d.name
ORDER BY avg_progress ASC;
```

**Q9 – Рейтинг наставников по успешности.** Оконная функция `RANK()` + подзапрос + агрегаты.
*(ФТ: FR-2; Пользователь: HR; Зачем: объективно сравнить наставников по доле подопечных, завершивших онбординг в срок – для премирования и подбора.)*

```sql
SELECT mentor_id, mentor_name, mentees, on_time_mentees,
       round(100.0 * on_time_mentees / NULLIF(mentees, 0), 1) AS success_rate,
       RANK() OVER (ORDER BY 1.0 * on_time_mentees / NULLIF(mentees, 0) DESC NULLS LAST) AS rank
FROM (
    SELECT m.mentor_id,
           mu.first_name || ' ' || COALESCE(mu.last_name, '') AS mentor_name,
           count(DISTINCT m.mentee_id) AS mentees,
           -- доля ПОДОПЕЧНЫХ (а не чек-листов), завершивших онбординг в срок: ≤ 100 %
           count(DISTINCT m.mentee_id) FILTER (
               WHERE c.status = 'COMPLETED' AND c.completed_at <= c.due_date
           ) AS on_time_mentees
    FROM mentorship m
    JOIN app_user mu       ON mu.id = m.mentor_id
    LEFT JOIN checklist c  ON c.user_id = m.mentee_id
    GROUP BY m.mentor_id, mentor_name
) s
ORDER BY rank;
```

**Q10 – Топ-3 самых читаемых статьи в каждой категории.** Оконная `ROW_NUMBER()` с разбиением (`PARTITION BY`) + `JOIN` + агрегат.
*(ФТ: FR-5; Пользователь: контент-менеджер базы знаний; Зачем: понять, что реально полезно новичкам, и что продвигать/обновлять.)*

```sql
SELECT category, title, views FROM (
    SELECT kc.name AS category, a.title,
           count(av.id) AS views,
           ROW_NUMBER() OVER (PARTITION BY a.category_id
                              ORDER BY count(av.id) DESC) AS rn
    FROM article a
    JOIN knowledge_category kc ON kc.id = a.category_id
    LEFT JOIN article_view av  ON av.article_id = a.id
    WHERE a.status = 'PUBLISHED'
    GROUP BY kc.name, a.id, a.title, a.category_id
) ranked
WHERE rn <= 3
ORDER BY category, views DESC;
```

**Q11 – Просроченные задачи с ответственным наставником.** Многотабличный `JOIN` + вычисление + фильтр.
*(ФТ: FR-3, FR-6; Пользователь: HR/система автоэскалации; Зачем: источник для автоматической эскалации `AUTO_OVERDUE` и контроля рисков.)*

```sql
SELECT u.first_name AS newbie, t.title AS task, t.due_date,
       (now()::date - t.due_date::date) AS days_overdue,
       mu.first_name AS mentor
FROM task t
JOIN checklist c   ON c.id = t.checklist_id
JOIN app_user u    ON u.id = c.user_id
LEFT JOIN mentorship m ON m.mentee_id = u.id AND m.is_active
LEFT JOIN app_user mu  ON mu.id = m.mentor_id
WHERE t.status NOT IN ('COMPLETED', 'CANCELLED')
  AND t.due_date < now()
ORDER BY days_overdue DESC;
```

**Q12 – Динамика удовлетворённости по отделам (агрегат с подзапросом-сравнением).** `GROUP BY` + агрегат + коррелированный контекст.
*(ФТ: FR-8; Пользователь: HR-аналитик; Зачем: выявить отделы с оценкой ниже общей средней – точки внимания.)*

```sql
SELECT d.name, round(avg(f.rating), 2) AS dept_avg, count(*) AS responses
FROM feedback f
JOIN department d ON d.id = f.department_id
WHERE f.kind = 'PULSE' AND f.rating IS NOT NULL
GROUP BY d.id, d.name
HAVING avg(f.rating) < (SELECT avg(rating) FROM feedback
                        WHERE kind = 'PULSE' AND department_id IS NOT NULL)
ORDER BY dept_avg ASC;
```

---

## 1.11. Транзакции

Ниже – операции, которые обязаны выполняться атомарно: указаны объединяемые действия, обоснование границ и проблемы при их отсутствии. Транзакции показаны как иллюстративные блоки PL/pgSQL (`DO $$…$$`); плейсхолдеры `:param` – это аргументы соответствующей функции/запроса приложения.

### T1. Принятие приглашения и регистрация пользователя

**Действия в одной транзакции:**

1. `INSERT` в `app_user` (создание учётной записи);
2. `UPDATE invitation SET status='USED', used_at=now(), user_id=<new>`;
3. `INSERT` в `mentorship` (если в приглашении был предназначен наставник);
4. `INSERT` в `invitation_status_history` (аудит).

**Почему такие границы.** Все четыре действия – единый бизнес-факт «новичок присоединился». CHECK-ограничение `ck_invitation_used_user` требует, чтобы `USED`-приглашение **всегда** ссылалось на пользователя.

**Проблемы без транзакции:** созданный пользователь при всё ещё `PENDING`-приглашении (повторная регистрация задвоит сотрудника) либо `USED`-приглашение без пользователя (нарушение CHECK, «висячая» ссылка). Уникальные индексы на `email`/`employee_id` дополнительно защищают от гонки двух одновременных регистраций.

```sql
DO $$
DECLARE
    inv       invitation%ROWTYPE;
    v_user_id INT;
BEGIN
    -- читаем и блокируем приглашение; недействительный токен – явная ошибка (а не «тихий» no-op)
    SELECT * INTO inv FROM invitation
    WHERE token = :token AND status = 'PENDING' AND expires_at > now()
    FOR UPDATE;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Приглашение не найдено, использовано или просрочено';
    END IF;

    INSERT INTO app_user (first_name, email, employee_id, department_id, role, level)
    VALUES (COALESCE(inv.first_name, 'Сотрудник'),
            lower(inv.email),                 -- нормализуем регистр под ck_user_email_lower
            inv.employee_id, inv.department_id, inv.role, inv.level)
    RETURNING id INTO v_user_id;

    UPDATE invitation SET status = 'USED', used_at = now(), user_id = v_user_id
    WHERE id = inv.id;                         -- status и user_id ставятся вместе ⇒ ck_invitation_used_user ОК

    IF inv.mentor_id IS NOT NULL THEN
        INSERT INTO mentorship (mentee_id, mentor_id) VALUES (v_user_id, inv.mentor_id);
    END IF;

    INSERT INTO invitation_status_history (invitation_id, user_id, action, old_status, new_status, changed_by)
    VALUES (inv.id, v_user_id, 'ACCEPTED', 'PENDING', 'USED', v_user_id);
END $$;
```

### T2. Разворачивание персонального чек-листа из шаблона

**Действия:** `INSERT checklist` → массовый `INSERT` всех `task` из `task_template` выбранного шаблона (с пересчётом абсолютных `due_date = start_date + due_days`) → перенос зависимостей в `task_dependency`.

**Почему атомарно.** Чек-лист без задач (или с частью задач) даёт неверный прогресс и вводит новичка в заблуждение. Либо разворачивается **весь** чек-лист, либо ничего.

```sql
DO $$
DECLARE v_cl_id INT;
BEGIN
    INSERT INTO checklist (user_id, template_id, status, start_date, due_date)
    SELECT :user_id, ct.id, 'IN_PROGRESS', :start,
           :start + make_interval(days => ct.duration_days)
    FROM checklist_template ct WHERE ct.id = :tmpl_id
    RETURNING id INTO v_cl_id;

    -- все задачи шаблона с абсолютными сроками
    INSERT INTO task (checklist_id, template_task_id, title, category, "order", assignee_role, due_date)
    SELECT v_cl_id, tt.id, tt.title, tt.category, tt."order", tt.assignee_role,
           :start + make_interval(days => tt.due_days)
    FROM task_template tt WHERE tt.template_id = :tmpl_id;

    -- перенос зависимостей: сопоставляем шаблонные рёбра с новыми задачами по template_task_id
    INSERT INTO task_dependency (task_id, requires_task_id)
    SELECT t1.id, t2.id
    FROM task_template_dependency d
    JOIN task t1 ON t1.checklist_id = v_cl_id AND t1.template_task_id = d.task_template_id
    JOIN task t2 ON t2.checklist_id = v_cl_id AND t2.template_task_id = d.requires_task_template_id;
END $$;
```

### T3. Завершение задачи с пересчётом прогресса и выдачей сертификата

**Действия:** `UPDATE task` (статус COMPLETED) → запись в `task_completion_history` → если все задачи чек-листа завершены: `UPDATE checklist SET status='COMPLETED', completed_at=now()` и `INSERT certificate` → `INSERT notification` новичку.

**Почему атомарно и с блокировкой.** При параллельном завершении двух задач одного чек-листа двумя людьми возможен **потерянный пересчёт** (lost update) и «двойная» выдача сертификата. Строка чек-листа блокируется `FOR UPDATE` **в начале** транзакции – это сериализует завершение и пересмотр (по соглашению все переходы статусов задач чек-листа берут ту же блокировку); чек-лист переводится в COMPLETED **до** вставки сертификата (инвариант #18), а уникальный индекс `certificate.checklist_id` дополнительно страхует от второго сертификата.

```sql
DO $$
DECLARE v_cl_id INT := :cl_id;
BEGIN
    -- 1) блокируем строку чек-листа ПЕРВОЙ – сериализует параллельные завершения
    PERFORM 1 FROM checklist WHERE id = v_cl_id FOR UPDATE;

    -- 2) завершаем задачу (идемпотентно: только если ещё не завершена)
    UPDATE task SET status='COMPLETED', completed_at=now(), completed_by=:actor
    WHERE id = :task_id AND status <> 'COMPLETED';
    IF NOT FOUND THEN
        RETURN;  -- задача уже была завершена (повтор/гонка): не дублируем аудит и пересчёт
    END IF;

    -- 3) аудит завершения задачи (только при реальном переходе)
    INSERT INTO task_completion_history (task_id, checklist_id, completed_by, completed_at)
    VALUES (:task_id, v_cl_id, :actor, now());

    -- 4) если завершены ВСЕ задачи и есть хотя бы одна выполненная (не all-CANCELLED):
    --    закрываем чек-лист, ЗАТЕМ выдаём сертификат и уведомляем
    IF NOT EXISTS (SELECT 1 FROM task
                   WHERE checklist_id = v_cl_id AND status NOT IN ('COMPLETED','CANCELLED'))
       AND EXISTS (SELECT 1 FROM task
                   WHERE checklist_id = v_cl_id AND status = 'COMPLETED') THEN

        UPDATE checklist SET status='COMPLETED', completed_at=now() WHERE id = v_cl_id;

        INSERT INTO certificate (cert_uid, user_id, checklist_id, hr_id, mentor_id)
        SELECT gen_random_uuid()::text, user_id, id, hr_id, mentor_id
        FROM checklist WHERE id = v_cl_id
        ON CONFLICT (checklist_id) DO NOTHING;     -- защита от повторной выдачи

        -- канал зависит от наличия Telegram (избегаем BOTH с пустым telegram_id)
        INSERT INTO notification (user_id, type, channel, body, recipient_telegram_id, recipient_email)
        SELECT u.id, 'ONBOARDING_EVENT',
               (CASE WHEN u.telegram_id IS NOT NULL THEN 'BOTH' ELSE 'EMAIL' END)::notification_channel,
               'Онбординг завершён – сертификат выдан', u.telegram_id, u.email
        FROM checklist c JOIN app_user u ON u.id = c.user_id
        WHERE c.id = v_cl_id;
    END IF;
END $$;
```

### T4. Слияние тегов (merge)

**Действия:** перенос всех связей `article_tag` с тега-источника на тег-приёмник (с устранением дублей) → удаление тега-источника.

**Почему атомарно.** Между переносом и удалением не должно быть состояния, где часть статей уже указывает на приёмник, а тег-источник ещё существует и виден в поиске; иначе пользователи увидят «расщеплённый» тег.

```sql
BEGIN;
  INSERT INTO article_tag (article_id, tag_id)
  SELECT article_id, :target_tag FROM article_tag
  WHERE tag_id = :source_tag
  ON CONFLICT DO NOTHING;

  -- условие :source_tag <> :target_tag делает слияние тега с самим собой безопасным no-op
  DELETE FROM article_tag WHERE tag_id = :source_tag AND :source_tag <> :target_tag;
  DELETE FROM tag         WHERE id     = :source_tag AND :source_tag <> :target_tag;
COMMIT;
```

## 1.12. Пользовательский интерфейс *(необязательно)*

Реализован двумя клиентами поверх описанной БД: **Telegram-бот** (aiogram) для новичков/наставников и **веб-панель администратора** (Next.js) для HR/админов. Отдельной оценке в рамках задания не подлежит; приведён для полноты картины использования данных.

---

# 2. Приложение по использованию AI

Основная модель – **Claude Sonnet 4.6** – использовалась как **инструмент анализа и верификации**, а не как генератор готовой схемы: мы формулировали гипотезы о предметной области, просили модель их проверить/оспорить, и принимали решение сами. Ниже – репрезентативные фрагменты (сокращённо, не полный журнал).

## 2.1. Репрезентативные фрагменты работы с основной AI-моделью

### Фрагмент 1 – Кардинальность связи «наставник ↔ новичок»

> **Наш запрос:** «В системе онбординга есть наставники и новички. Какова кардинальность связи: 1:1, 1:N или M:N? Какие данные предметной области надо проверить, чтобы решить?»
>
> **Ответ Sonnet 4.6 (сжато):** Чаще всего наставничество – это 1:N (один наставник ведёт многих новичков, у новичка один наставник). Но стоит проверить три факта: (а) может ли у новичка быть несколько наставников одновременно (например, технический и HR-buddy); (б) меняется ли наставник со временем (нужна ли история); (в) ведётся ли наставник сам как сотрудник. Если важна история смены – связь стоит вынести в отдельную таблицу, а не в FK `mentor_id` на пользователе.
>
> **Наш уточняющий/критический запрос:** «История смены нужна, и теоретически возможен второй наставник, но в каждый момент активен один. Тогда FK `mentor_id` на пользователе недостаточно. Предложи структуру и докажи, что она не позволит двум активным наставникам у одного новичка.»
>
> **Итог:** пришли к таблице `mentorship(mentee_id, mentor_id, is_active)` + **частичный уникальный индекс** `UNIQUE(mentee_id) WHERE is_active`. Это и хранит историю, и гарантирует ≤ 1 активного наставника.

*Комментарий.* Проверяли гипотезу о кардинальности и о необходимости истории. Полезным было указание на три проверочных факта – это перевело вопрос из «как нарисовать» в «что узнать о предметной области». Поверхностным был исходный дефолт «просто FK `mentor_id`»: он терял историю и не выражал ограничение «один активный». Решение про частичный индекс мы нашли сами, подтвердив у модели его корректность.

### Фрагмент 2 – Хранить или вычислять прогресс чек-листа

> **Наш запрос:** «В исходной схеме у чек-листа есть столбцы `progress_percentage`, `completed_tasks`, `total_tasks`. Это нарушение нормализации? Удалять ли их?»
>
> **Ответ Sonnet 4.6 (сжато):** Да, это вычислимые (производные) значения – они дублируют информацию, выводимую из таблицы задач, и могут рассинхронизироваться. С точки зрения чистой нормализации их следует удалить и вычислять агрегатом/представлением.
>
> **Наш уточняющий/критический запрос:** «Согласны по теории. Но дашборд HR агрегирует прогресс по тысячам чек-листов на каждый рендер (НФТ: < 300 мс). Пересчёт агрегатом по `task` на каждый запрос – дорого. Это не повод оставить денормализацию под защитой транзакции? Сравни оба варианта по рискам.»
>
> **Ответ Sonnet 4.6 (сжато):** Допустимо оставить как осознанную денормализацию, если поддерживать значения **только внутри транзакции завершения задачи** и под блокировкой строки, либо триггером. Тогда риск рассинхронизации контролируем. Альтернатива – материализованное представление с периодическим обновлением.

*Комментарий.* Проверяли гипотезу «производные столбцы = безусловное зло». Полезно: модель чётко назвала это денормализацией и риск рассинхронизации. Спорно/поверхностно: первый ответ игнорировал нагрузочный профиль – теория без контекста. В **нормализованной** модели (1.7) мы столбцы убрали и сделали представление `v_checklist_progress`; в разделе 3 (D-3) зафиксировали условие, при котором денормализация оправдана.

### Фрагмент 3 – JSONB-массив зависимостей задач против таблицы-связки

> **Наш запрос:** «Зависимости между задачами в исходном коде хранятся как JSONB-массив `depends_on: [12, 15]` прямо в строке задачи. Это нормально для реляционной модели?»
>
> **Ответ Sonnet 4.6 (сжато):** Для простоты чтения – да, но это нарушает 1НФ (неатомарный массив идентификаторов), лишает ссылочной целостности (можно сослаться на несуществующую задачу) и мешает запросам «какие задачи зависят от X». Рекомендуется таблица-связка `task_dependency(task_id, requires_task_id)`.
>
> **Наш уточняющий/критический запрос:** «Принимаем связку. Но как на уровне БД защититься от (а) самозависимости и (б) дублирующих рёбер? И достаточно ли этого, чтобы запретить циклы?»
>
> **Ответ Sonnet 4.6 (сжато):** Самозависимость – CHECK `task_id <> requires_task_id`; дубли – составной первичный ключ `(task_id, requires_task_id)`. Циклы длиной > 1 одним декларативным ограничением не выражаются – нужен триггер с обходом графа или проверка в приложении.

*Комментарий.* Гипотеза: «JSONB-массив – приемлемая замена связи». Модель верно квалифицировала это как нарушение 1НФ и потерю целостности – ценно. Честно признала **границу** декларативных ограничений (циклы), не приукрасив. Мы приняли связки `task_dependency`/`task_template_dependency` с PK и CHECK, а контроль циклов оставили на сервисном слое (зафиксировано как известное ограничение).

### Фрагмент 4 – Единая БД против разнесения по сервисам

> **Наш запрос:** «Реальная система – 8 микросервисов, у каждого своя БД, поэтому внешних ключей между, например, `task` и `app_user` нет (ссылки «мягкие», по id). Для курсовой по реляционной БД это нормально или дефект проектирования?»
>
> **Ответ Sonnet 4.6 (сжато):** Это сознательный архитектурный компромисс (изоляция сервисов, независимый деплой), а не дефект; но он жертвует ссылочной целостностью на стыках. Для учебной реляционной модели корректно показать **единую логическую схему с настоящими FK**, а разнесение описать как осознанное решение с его издержками (рассинхронизация, отсутствие каскадов между БД).
>
> **Наш уточняющий/критический запрос:** «Тогда зафиксируй: какие именно гарантии теряются при «мягких» FK и чем их компенсируют в проде?»
>
> **Ответ Sonnet 4.6 (сжато):** Теряются: каскадное удаление, проверка существования при вставке, согласованные JOIN. Компенсация: проверка в сервисном слое перед записью, фоновые сверки/«уборщики» висячих ссылок, идемпотентные обработчики и нумерация событий.

*Комментарий.* Гипотеза: «мягкие FK обесценивают модель». Модель помогла развести **логический** и **физический** уровни – это стало основой нашего раздела 3 (D-1). Полезно перечисление теряемых гарантий и способов компенсации. Эти тезисы мы перенесли в спорные решения, а в учебной схеме сознательно реализовали полноценные FK.

## 2.2. Независимая верификация второй моделью

Перед финальной сборкой материалы (описание области, логическая модель, DDL, запросы) были переданы **Claude Opus 4.8** в роли критического рецензента (использован каркас запроса из задания). Ниже – её ключевые замечания (отобраны конкретные и проверяемые) и наша реакция.

| # | Замечание рецензента | Где проявляется | Предложенная альтернатива | Наша реакция |
| --- | --- | --- | --- | --- |
| **R-1** | «Только один уровень вложенности категорий» не выражается внешним ключом – `parent_id` допускает дерево любой глубины. | `knowledge_category` | Триггер `BEFORE INSERT/UPDATE`, проверяющий `parent.parent_id IS NULL`; либо отдельные таблицы «раздел/подраздел». | **Принято частично.** Добавили CHECK против самоссылки и явно описали ограничение как поддерживаемое триггером/сервисом (комментарий в DDL). Полную смену модели на две таблицы отклонили – теряется гибкость. |
| **R-2** | Диапазон оценок (`rating`) нигде не ограничен на уровне БД; в исходных таблицах фидбэка CHECK отсутствует. | `feedback.rating`, `user_meeting.rating` | `CHECK (rating BETWEEN 1 AND 5)`. | **Принято.** Добавлены `ck_feedback_rating` и `ck_user_meeting_rating`. Текстовое ограничение №29 теперь подкреплено. |
| **R-3** | Производные счётчики (`view_count`, `usage_count`, прогресс) рассинхронизируются. | `article`, `tag`, `checklist` | Удалить и вычислять; либо триггеры. | **Принято.** В нормализованной модели счётчики удалены, заведены `article_view`, связка `article_tag` и представление `v_checklist_progress`. Денормализация – лишь при доказанной потребности (D-3). |
| **R-4** | `is_default` шаблона не ограничен – можно сделать несколько шаблонов «по умолчанию» на отдел. | `checklist_template` | Частичный уникальный индекс. | **Принято.** Добавлен `uq_template_default_per_dept ... WHERE is_default`. |
| **R-5** | Статус-перечисления в основных таблицах – native ENUM, а в таблицах истории те же значения хранятся как `VARCHAR(50)`. Несогласованность типов. | `*_history` | Привести к ENUM или явно обосновать. | **Отклонено осознанно.** В аудите намеренно `VARCHAR`: история должна пережить переименование/удаление значения ENUM (аудит фиксирует строку «как было»). Зафиксировали как решение D-6. |
| **R-6** | Анонимная обратная связь: запрет на `user_id` при `is_anonymous` нигде не форсируется. | `feedback` | CHECK-ограничение. | **Принято.** Добавлен `ck_feedback_anon (NOT is_anonymous OR user_id IS NULL)`. |
| **R-7** | На FK `task.checklist_id` нет индекса – выборка задач чек-листа и каскадные удаления деградируют при росте. | `task` | Индекс по `checklist_id`. | **Принято (важно).** Реальное узкое место исходного проекта. Добавлен `ix_task_checklist_id`. |
| **R-8** | `feedback.submitted_at` в исходных таблицах – `TIMESTAMP WITHOUT TIME ZONE`, тогда как везде `TIMESTAMPTZ`. Риск путаницы часовых поясов в аналитике. | `feedback` | Унифицировать на `TIMESTAMPTZ`. | **Принято.** В единой модели все временные метки – `TIMESTAMPTZ`. |
| **R-9** | Связь приглашения и созданного пользователя ничем не гарантируется: `USED` без `user_id` или наоборот. | `invitation` | CHECK на согласованность статуса. | **Принято.** Добавлен `ck_invitation_used_user`. |

### Второй раунд верификации (углублённый)

Повторный критический проход (Opus 4.8) выявил и устранил ещё ряд дефектов, не замеченных в первом раунде:

- **Транзакции T1–T3 переписаны как PL/pgSQL** с реальными гарантиями: явная ошибка на недействительный/просроченный токен (вместо «тихого» no-op), нормализация регистра e-mail под `ck_user_email_lower`, `COALESCE` для nullable `first_name`, фактический **перенос зависимостей задач** в `task_dependency` (через сопоставление по `template_task_id`), запись аудита и уведомления, и корректный порядок «чек-лист → COMPLETED → **затем** сертификат» с блокировкой строки `FOR UPDATE` в начале T3.
- **Индексы на FK-столбцах** под каскады/RESTRICT: `checklist.template_id`, `user_meeting.meeting_id`, `meeting_material.meeting_id`, `task_attachment.task_id`, `escalation.user_id`, `notification.template_id`, полный `mentorship.mentee_id`.
- **`certificate` переведён на `ON DELETE RESTRICT`** – долговечный артефакт-доказательство защищён от каскадного удаления.
- **Активный шаблон уведомления** – частичный уникальный индекс `WHERE is_active` вместо ключа с `is_active` (не блокирует архивные версии и снимает мнимое подозрение на нарушение НФБК).
- **Усилены CHECK**: строгое соответствие нагрузки виду фидбэка (оценка ⇔ EXPERIENCE/PULSE, текст ⇔ COMMENT), контактный e-mail только при `allow_contact`, согласованность `user_meeting.status`/`completed_at`.
- **Уточнена теория**: `telegram_id` – частичный (NULLable) идентификатор, а не ключ-кандидат; ограничена область вывода о НФБК с явным разбором `notification_template`; добавлена ссылка на теорему о соединении без потерь для 4НФ; донормализационные атрибуты (`view_count`, `author_name`) явно помечены как исключённые.
- **ER-диаграмма**: исправлены кардинальности `||`→`|o` над nullable-FK (department, category, template-связи, invitation, feedback), добавлены сущности `task_template_required_document`/`task_template_resource`.

Замечания, **отклонённые** во втором раунде с обоснованием: анонимный фидбэк с `contact_email` – это намеренная возможность связаться без раскрытия личности (рассинхрон с #28 отсутствует); каскад на `escalation_status_history` корректен (аудит – дочерняя сущность своей эскалации); `ck_invitation_used_user` для REVOKED соответствует ограничению #11.

### Третий раунд: прогон SQL и согласованность ON DELETE

Финальный проход сопровождался **фактическим запуском DDL и транзакций на PostgreSQL 18** (DDL + сквозной сценарий T1→T2→T3 на тестовых данных). Это вскрыло дефект, который статический разбор пропустил, и ещё ряд улучшений:

- **Реальный баг (только из прогона):** `CASE … END` для канала уведомления в T3 имеет тип `text` и **не** приводится неявно к enum `notification_channel` – добавлен явный `::notification_channel`.
- **T1:** в аудит-вставку добавлены обязательные (`NOT NULL`) поля `user_id`/`action` по шаблону таблиц `*_status_history`.
- **T3:** идемпотентность (`IF NOT FOUND` → выход без дублирования аудита/пересчёта); канал уведомления зависит от наличия Telegram; исключена выдача сертификата для чек-листа со всеми задачами `CANCELLED`.
- **Согласованность жизненного цикла:** `invitation.user_id` переведён на `ON DELETE RESTRICT` (`SET NULL` нарушал бы `ck_invitation_used_user`); добавлен явный инвариант «`app_user`/`checklist` не удаляются физически, CASCADE-связи – defense-in-depth».
- **Целостность:** `checklist` получил CHECK согласованности `status`/`completed_at`; `knowledge_category.department_id` и `article.department_id` получили реальные FK (были «мягкими» вопреки §1.6.3); `notification_template.channel` – CHECK на канонические значения; T4 защищён от слияния тега с самим собой.

Проверено запуском: блокировка hard-delete пользователя с сертификатом (RESTRICT), идемпотентность T3, корректная подстановка канала, отклонение неверного `channel` шаблона.

## 2.3. Комментарий по работе с AI

**Что было действительно полезно.**

- Перевод вопросов проектирования из «как нарисовать» в «что узнать о предметной области» (Фрагмент 1) – это улучшило качество требований.
- Рецензент (Opus 4.8) нашёл **проверяемые** упущения целостности (R-2, R-4, R-6, R-7, R-9), которые мы реально внесли в DDL. Особенно ценно R-7 – отсутствие индекса на FK задачи: это совпало с реальной точкой деградации в коде проекта.
- Чёткое разделение логического и физического уровней (Фрагмент 4) дало каркас для раздела «спорные решения».

**Где AI ошибался или был поверхностным.**

- Первый ответ про производные счётчики (Фрагмент 2) был теоретически верен, но игнорировал нагрузочный профиль – «нормализуй всё» без учёта НФТ. Контекст пришлось внести нам.
- Дефолтные предложения (FK `mentor_id`, JSONB-массивы «для простоты») склонялись к удобству записи в ущерб целостности; их приходилось оспаривать.
- Рецензент предложил по R-1 радикально переразбить категории на две таблицы – избыточно жёстко для нашей предметной области; мы это отклонили.

**Что изменено после проверки.** Внесены ограничения R-2, R-4, R-6, R-7, R-8, R-9; нормализованы зависимости задач и теги; удалены производные столбцы; добавлено представление прогресса; уточнены текстовые ограничения 16/17/22/29.

**Что сохранили вопреки AI и почему.** (1) `VARCHAR` вместо ENUM в таблицах аудита (R-5) – аудит обязан хранить историческое значение, не привязанное к текущему домену ENUM. (2) Сохранили `JSONB` для полей `escalation.context`, `notification.data`, `notification_template.variables` – это действительно неструктурированные/расширяемые данные без ссылочной семантики, нормализовывать их преждевременно (D-5). (3) Не стали дробить базу `knowledge_category` на две таблицы (R-1).

---

# 3. Спорные проектные решения

Ниже – решения, где был реальный выбор; для каждого указаны альтернатива и причина отказа от неё.

### D-1. Единая логическая схема (с FK) против физического разнесения по сервисам

**Решение.** Для проектирования и оценки представляем **единую нормализованную схему с настоящими внешними ключами**.
**Альтернатива.** Сохранить продакшен-реальность: 8 независимых БД с «мягкими» (без FK) ссылками между сервисами.
**Почему не выбрана для модели.** Без FK теряются каскады, проверка существования и согласованные JOIN – именно те свойства, ради которых курс изучает реляционную целостность. Микросервисное разнесение даёт изоляцию и независимый деплой сервисов, но это **физический** компромисс; на **логическом** уровне предметная область – единая связная схема. Поэтому единая модель – корректное представление БД-части, а разнесение задокументировано как сознательная инженерная уступка с её издержками (рассинхронизация, фоновая сверка висячих ссылок).

### D-2. Суррогатные ключи против естественных

**Решение.** Первичные ключи – суррогатные `INT IDENTITY`; естественные ключи (`email`, `employee_id`, `telegram_id`, `slug`, `token`) объявлены как `UNIQUE` (ключи-кандидаты).
**Альтернатива.** Сделать `email`/`employee_id` первичным ключом.
**Почему не выбрана.** Естественные ключи изменчивы (сотрудник меняет e-mail, ребрендинг табельных номеров) – это потянуло бы каскадные обновления PK по всем ссылающимся таблицам. Суррогат стабилен, компактен в FK и индексах. Уникальность бизнес-идентификаторов при этом не теряется (объявлена через `UNIQUE`).

### D-3. Денормализация счётчиков прогресса: убрать или сохранить

**Решение.** В нормализованной модели счётчики **убраны**, прогресс отдаётся представлением `v_checklist_progress`. Возврат денормализации допускается только под защитой транзакции/блокировки строки (T3) при доказанной потребности в производительности.
**Альтернатива.** Хранить `progress_percentage`/`completed_tasks`/`total_tasks` в `checklist` (как в исходном проекте).
**Почему денормализация по умолчанию не выбрана.** Производные столбцы рассинхронизируются при сбоях и параллельных завершениях (раздел 1.8.3). Чистая модель безопаснее и проще в сопровождении. Денормализация – это **оптимизация под измеренную нагрузку**, а не стартовое решение; её цена (риск рассогласования) принимается явно и локализуется в одной транзакции.

### D-4. Единая таблица `feedback` против трёх отдельных

**Решение.** Объединили `experience_rating`, `pulse_survey`, `comment` в одну таблицу `feedback` с дискриминатором `kind` и CHECK на согласованность полезной нагрузки.
**Альтернатива.** Три отдельные таблицы (как в исходном проекте).
**Почему так.** Три таблицы имели почти идентичную структуру (rating/комментарий + отдел + анонимность), а аналитика по ним всё равно объединяется `UNION`. Единая таблица упрощает агрегаты (Q12) и аудит. Риск – «разреженные» NULL-поля для разных видов; купирован CHECK `ck_feedback_kind_payload`. Это сознательный отход от исходной схемы в пользу удобства аналитики; при сильном расхождении атрибутов видов решение пришлось бы пересмотреть.

### D-5. JSONB для неструктурированных данных против полной нормализации

**Решение.** Сохранили `JSONB` для `escalation.context`, `notification.data`, `notification_template.variables`.
**Альтернатива.** Нормализовать всё в таблицы «ключ-значение».
**Почему так.** В отличие от `depends_on`/`tags` (которые мы **нормализовали**, т.к. это ссылки и многозначные факты со ссылочной семантикой), эти поля – действительно произвольный контекст без связей и без потребности в JOIN/целостности. Нормализация дала бы громоздкую EAV-таблицу без выгоды. Граница проведена по критерию: **есть ссылочная семантика и многозначность → таблица; произвольный бесструктурный контекст → JSONB.**

### D-6. Тип статусов в таблицах аудита: ENUM против VARCHAR

**Решение.** В основных таблицах статусы – native `ENUM`; в `*_history` те же значения хранятся как `VARCHAR(50)`.
**Альтернатива.** Везде ENUM (ради согласованности типов, как предлагал рецензент, R-5).
**Почему так.** Аудит обязан фиксировать историческое значение «как было» и переживать эволюцию домена: если из `ENUM` удалят/переименуют значение, старые записи истории не должны сломаться или измениться задним числом. `VARCHAR` развязывает аудит от текущего набора допустимых значений. Цена – отсутствие проверки значения в истории – для журналов приемлема.

---

## Заключение

Спроектирована единая нормализованная (3НФ/НФБК, с устранением МЗ до 4НФ) реляционная схема предметной области корпоративного онбординга на основе реальной системы Mentor Bot: 27 базовых отношений, перечисления-домены, полный набор ограничений целостности (PK, FK с политиками `ON DELETE`, UNIQUE, частичные уникальные индексы, CHECK), индексы под отчётные сценарии и представление взамен денормализации. Требования предметной области переведены в текстовые ограничения, затем формализованы как функциональные, многозначные зависимости и зависимости включения; показаны устранение аномалий по ступеням нормализации и конкретные примеры проблем недонормализованной схемы (3НФ – транзитивная зависимость отдела; 4НФ – независимые многозначные факты статьи). AI применялся как инструмент анализа и независимой верификации: его замечания, поддающиеся проверке, внесены в схему, а спорные – аргументированно отклонены с обоснованием.
