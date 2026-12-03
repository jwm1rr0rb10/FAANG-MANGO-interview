# Подготовка к System Design интервью в FAANG/MANGA, SpaceX и Tesla (издание 2026–2027)

Это не просто каталог задач, а дорожная карта с приоритетами. Начни с **фреймворка ответа** и **основ**, затем пройди **Tier 1** (обязательный минимум). После этого выбери **домены Tier 2**, которые подходят под твою целевую компанию и роль. **Tier 3** — по желанию, он нужен только для узких инфраструктурных ролей.

**Статусы:** ⬜ не начато · 📝 материал написан · 🟨 изучаю · ✅ готово (могу объяснить от начала до конца за 45 минут) · 🎤 пройдено на mock-интервью

**Уровни сложности:** Easy · Medium · Hard · Advanced

---

## Оглавление

| Раздел | Задач | Приоритет |
|:-------|:-----:|:----------|
| [0. Фреймворк ответа](#0-фреймворк-ответа) | — | Обязательно |
| [1. Основы](#1-основы) | 16 | Обязательно |
| [2. Цифры для оценок](#2-цифры-для-оценок) | — | Обязательно |
| [3. Tier 1 Базовая классика](#3-tier-1-базовая-классика) | 20 | Обязательно |
| [4. Tier 2 Доменные треки](#4-tier-2-доменные-треки) | 66 | Под целевую компанию |
| [4A. Совместная работа и синхронизация в реальном времени](#4a-совместная-работа-и-синхронизация-в-реальном-времени) | 5 | Google, Figma, Notion, Meta |
| [4B. Соцсети и медиа массового масштаба](#4b-соцсети-и-медиа-массового-масштаба) | 6 | Meta, TikTok, Netflix |
| [4C. Распределённые хранилища и базы данных](#4c-распределённые-хранилища-и-базы-данных) | 7 | Google, Amazon, инфраструктурные роли |
| [4D. E-commerce, финтех и критичные системы](#4d-e-commerce-финтех-и-критичные-системы) | 7 | Amazon, Stripe, банки |
| [4E. AI, LLM и ML-инфраструктура](#4e-ai-llm-и-ml-инфраструктура) | 11 | Все компании в 2026–2027 |
| [4F. Обработка данных и распределённые вычисления](#4f-обработка-данных-и-распределённые-вычисления) | 6 | Data и infra роли |
| [4G. Сети, надёжность и multi-region](#4g-сети-надёжность-и-multi-region) | 9 | Infra, SRE, платформенные роли |
| [4H. Observability](#4h-observability) | 3 | Infra, SRE |
| [4I. Безопасность и приватность](#4i-безопасность-и-приватность) | 4 | Все, особенно финтех |
| [4J. Специфика SpaceX и Tesla](#4j-специфика-spacex-и-tesla) | 8 | SpaceX, Tesla, automotive, IoT |
| [5. Tier 3 Нишевые и бонусные темы](#5-tier-3-нишевые-и-бонусные-темы) | 7 | По желанию |
| [6. План подготовки на 12 недель](#6-план-подготовки-на-12-недель) | — | — |
| [7. Ресурсы](#7-ресурсы) | — | — |

---

## 0. Фреймворк ответа

Используй одну и ту же структуру для каждой задачи. Интервьюер оценивает **процесс рассуждения и trade-offs**, а не только итоговую схему.

| Шаг | Время (из 45 мин) | Что делать |
|:----|:-----------------:|:-----------|
| 1. Требования | 5 мин | Функциональные требования (3–5 ключевых фич). Нефункциональные: масштаб, latency, доступность vs консистентность, надёжность хранения. Явно скажи, что выходит за рамки задачи. |
| 2. Оценки | 3–5 мин | DAU, QPS (средний и пиковый), соотношение чтения и записи, объём хранения в год, трафик. Считай только то, что влияет на архитектурные решения. |
| 3. API | 3–5 мин | Ключевые эндпоинты или события (REST / gRPC / WebSocket), формат запросов и ответов, пагинация, idempotency keys. |
| 4. Модель данных | 3–5 мин | Сущности, паттерны доступа, выбор SQL или NoSQL с обоснованием, ключ партиционирования. |
| 5. High-level дизайн | 10 мин | Клиенты, балансировщик, сервисы, БД, кэши, очереди. Пройди основные пути чтения и записи. |
| 6. Deep dives | 10–15 мин | 2–3 самые сложные части: горячие ключи, fan-out, консистентность, обработка сбоев. Дай интервьюеру направлять разговор. |
| 7. Итоги | 2–3 мин | Узкие места, единые точки отказа, мониторинг, что изменится при росте нагрузки в 10 раз. |

**Ожидания по уровням:**
- **L4 / Middle:** рабочий дизайн от начала до конца, разумный выбор компонентов.
- **L5 / Senior:** сам ведёт разговор, проактивно объясняет trade-offs, учитывает сбои и масштабирование.
- **L6+ / Staff:** находит настоящую проблему, сравнивает несколько архитектур, учитывает эксплуатацию, стоимость, миграции и влияние на команды.

---

## 1. Основы

Разберись с этим до задач. Любой дизайн — это комбинация этих элементов.

| # | Тема | Что нужно знать | Статус |
|:-:|:-----|:----------------|:------:|
| 1 | [Основы масштабирования](01_Fundamentals/01_Scaling%20basics/README.ru.md) | Вертикальное и горизонтальное масштабирование, stateless-сервисы, балансировка нагрузки (L4 vs L7, алгоритмы) | ✅ |
| 2 | [Кэширование](01_Fundamentals/02_Caching/README.ru.md) | Cache-aside, write-through, write-back, TTL, вытеснение (LRU/LFU), инвалидация, cache stampede, горячие ключи | 📝 |
| 3 | [CDN](01_Fundamentals/03_CDN/README.ru.md) | Push и pull CDN, ключи кэша, очистка (purge), кэширование динамического контента на edge | 📝 |
| 4 | [Базы данных](01_Fundamentals/04_Databases/README.ru.md) | SQL vs NoSQL, индексы (B-tree vs LSM-tree), транзакции, уровни изоляции | 📝 |
| 5 | [Репликация](01_Fundamentals/05_Replication/README.ru.md) | Leader-follower, multi-leader, leaderless, синхронная и асинхронная, лаг репликации, read-your-writes | 📝 |
| 6 | [Партиционирование](01_Fundamentals/06_Partitioning/README.ru.md) | Шардирование по диапазону и по хэшу, consistent hashing, ребалансировка, горячие партиции | 📝 |
| 7 | [Модели консистентности](01_Fundamentals/07_Consistency%20models/README.ru.md) | Strong, eventual, causal, линеаризуемость, CAP и PACELC | 📝 |
| 8 | [Консенсус](01_Fundamentals/08_Consensus/README.ru.md) | Основы Raft/Paxos, кворумы, выбор лидера, split brain, fencing tokens | 📝 |
| 9 | [Обмен сообщениями](01_Fundamentals/09_Messaging/README.ru.md) | Очереди vs логи (SQS vs Kafka), at-most/at-least/exactly-once, порядок, DLQ, backpressure | 📝 |
| 10 | [Идемпотентность](01_Fundamentals/10_Idempotency/README.ru.md) | Idempotency keys, дедупликация, ретраи с exponential backoff и jitter | 📝 |
| 11 | [Распределённые транзакции](01_Fundamentals/11_Distributed%20transactions/README.ru.md) | 2PC, saga (хореография vs оркестрация), outbox pattern, CDC | 📝 |
| 12 | [Протоколы взаимодействия](01_Fundamentals/12_Communication/README.ru.md) | REST, gRPC, GraphQL, WebSocket, SSE, long polling, webhooks | 📝 |
| 13 | [Паттерны надёжности](01_Fundamentals/13_Reliability%20patterns/README.ru.md) | Таймауты, circuit breaker, bulkhead, rate limiting, graceful degradation | 📝 |
| 14 | [Типы хранилищ](01_Fundamentals/14_Storage%20types/README.ru.md) | Блочное, файловое и объектное хранилище, разделение blob и метаданных | 📝 |
| 15 | [Основы поиска](01_Fundamentals/15_Search%20basics/README.ru.md) | Инвертированный индекс, токенизация, ранжирование, векторный поиск (ANN, HNSW) | 📝 |
| 16 | [Основы observability](01_Fundamentals/16_Observability%20basics/README.ru.md) | Метрики, логи, трейсы, SLI/SLO/error budgets | 📝 |

---

## 2. Цифры для оценок

| Величина | Примерное значение |
|:---------|:-------------------|
| Обращение к L1-кэшу / к RAM | ~1 нс / ~100 нс |
| Последовательное чтение 1 МБ из RAM | ~10 мкс |
| Случайное чтение с SSD | ~100 мкс |
| Round trip внутри дата-центра | ~0,5 мс |
| Последовательное чтение 1 МБ с SSD | ~1 мс |
| Round trip между континентами | ~100–150 мс |
| Секунд в сутках | ~86 400 ≈ 10^5 |
| 1 млн запросов в сутки | ≈ 12 QPS |
| 100 млн запросов в сутки | ≈ 1 200 QPS (пик ≈ в 2–3 раза больше) |
| Один хорошо настроенный узел БД | ~1K–10K QPS на запись, на чтение больше |
| Один узел Redis | ~100K+ операций в секунду |
| Степени двойки | 2^10 ≈ 1K, 2^20 ≈ 1M, 2^30 ≈ 1B, 2^40 ≈ 1T |

---

## 3. Tier 1 Базовая классика

Самые частые задачи на интервью. Каждую из них нужно знать от начала до конца.

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать сокращатель ссылок (TinyURL)](02_Tier%201%20Core%20Classic/01_Design%20a%20URL%20Shortener%20%28TinyURL%29/README.ru.md) | Easy | Генерация ID (base62, счётчики, Snowflake), latency редиректа, кэширование, аналитика | 📝 |
| 2 | [Спроектировать rate limiter и защиту от злоупотреблений](02_Tier%201%20Core%20Classic/02_Design%20a%20Rate%20Limiter%20or%20Abuse%20Protection/README.ru.md) | Medium | Token bucket, sliding window, распределённые счётчики в Redis, лимиты на пользователя и IP | 📝 |
| 3 | [Спроектировать распределённый кэш](02_Tier%201%20Core%20Classic/03_Design%20a%20Distributed%20Cache/README.ru.md) | Medium | Consistent hashing, вытеснение, репликация, горячие ключи, защита от stampede | 📝 |
| 4 | [Спроектировать генератор уникальных ID](02_Tier%201%20Core%20Classic/04_Design%20a%20Unique%20ID%20Generator/README.ru.md) | Easy | Snowflake, UUID v7, упорядоченность, рассинхрон часов | 📝 |
| 5 | [Спроектировать систему уведомлений (push, email, SMS)](02_Tier%201%20Core%20Classic/05_Design%20a%20Notification%20System%20%28push%2C%20email%2C%20SMS%29/README.ru.md) | Medium | Fan-out, шаблоны, настройки пользователя, ретраи, дедупликация, переключение провайдеров | 📝 |
| 6 | [Спроектировать чат (WhatsApp / Messenger)](02_Tier%201%20Core%20Classic/06_Design%20a%20Chat%20System%20%28WhatsApp%20or%20Messenger%29/README.ru.md) | Hard | WebSocket-шлюзы, порядок сообщений, статусы доставки, офлайн-синхронизация, групповые чаты, presence | 📝 |
| 7 | [Спроектировать ленту новостей (Facebook / X)](02_Tier%201%20Core%20Classic/07_Design%20a%20News%20Feed%20%28Facebook%20or%20X%29/README.ru.md) | Hard | Fan-out on write vs on read, гибрид для знаменитостей, ранжирование, кэш ленты | 📝 |
| 8 | [Спроектировать Instagram](02_Tier%201%20Core%20Classic/08_Design%20Instagram/README.ru.md) | Medium | Загрузка медиа, объектное хранилище, CDN, лента, stories с TTL | 📝 |
| 9 | [Спроектировать YouTube / Netflix](02_Tier%201%20Core%20Classic/09_Design%20YouTube%20or%20Netflix/README.ru.md) | Hard | Пайплайн загрузки, транскодирование, adaptive bitrate (HLS/DASH), CDN, счётчики просмотров | 📝 |
| 10 | [Спроектировать Dropbox / Google Drive](02_Tier%201%20Core%20Classic/10_Design%20Dropbox%20or%20Google%20Drive/README.ru.md) | Hard | Разбиение на чанки, дедупликация, конфликты синхронизации, сервис метаданных, уведомления | 📝 |
| 11 | [Спроектировать Uber / сервис такси](02_Tier%201%20Core%20Classic/11_Design%20Uber%20or%20Ride-Sharing/README.ru.md) | Hard | Обновления геопозиции, геоиндекс (geohash, quadtree, H3), матчинг, state machine поездки | 📝 |
| 12 | [Спроектировать Yelp / поиск поблизости](02_Tier%201%20Core%20Classic/12_Design%20Yelp%20or%20Proximity%20Search/README.ru.md) | Medium | Геопространственные индексы, кэширование при read-heavy нагрузке, ранжирование по расстоянию и рейтингу | 📝 |
| 13 | [Спроектировать Ticketmaster / бронирование отелей](02_Tier%201%20Core%20Classic/13_Design%20Ticketmaster%20or%20Hotel%20Booking/README.ru.md) | Hard | Временное удержание мест, защита от двойного бронирования, виртуальная очередь, пиковые всплески трафика | 📝 |
| 14 | [Спроектировать веб-краулер](02_Tier%201%20Core%20Classic/14_Design%20a%20Web%20Crawler/README.ru.md) | Medium | URL frontier, вежливость к сайтам, дедупликация (Bloom filter, simhash), robots.txt, распределённые воркеры | 📝 |
| 15 | [Спроектировать typeahead / автодополнение поиска](02_Tier%201%20Core%20Classic/15_Design%20Typeahead%20or%20Search%20Autocomplete/README.ru.md) | Medium | Trie или префиксный индекс, top-K на префикс, офлайн-агрегация, персонализация | 📝 |
| 16 | [Спроектировать Top-K / лидерборд / тренды](02_Tier%201%20Core%20Classic/16_Design%20Top-K%20or%20Leaderboard%20or%20Trending/README.ru.md) | Medium | Count-min sketch, heavy hitters, скользящие окна, sorted sets в Redis | 📝 |
| 17 | [Спроектировать агрегатор кликов по рекламе](02_Tier%201%20Core%20Classic/17_Design%20an%20Ad%20Click%20Aggregator/README.ru.md) | Hard | Потоковая обработка, подсчёт exactly-once, запаздывающие события, сверка с batch | 📝 |
| 18 | [Спроектировать распределённую очередь сообщений (как Kafka)](02_Tier%201%20Core%20Classic/18_Design%20a%20Distributed%20Message%20Queue%20%28Kafka-like%29/README.ru.md) | Hard | Партиционированный лог, consumer groups, offsets, репликация (ISR), retention | 📝 |
| 19 | [Спроектировать распределённое key-value хранилище (как Dynamo)](02_Tier%201%20Core%20Classic/19_Design%20a%20Distributed%20Key-Value%20Store%20%28Dynamo-like%29/README.ru.md) | Hard | Consistent hashing, кворумы, vector clocks, hinted handoff, anti-entropy (деревья Меркла) | 📝 |
| 20 | [Спроектировать идемпотентную платёжную систему (как Stripe)](02_Tier%201%20Core%20Classic/20_Design%20an%20Idempotent%20Payment%20System%20%28Stripe-like%29/README.ru.md) | Hard | Idempotency keys, state machine, double-entry ledger, сверка, интеграция с PSP | 📝 |

---

## 4. Tier 2 Доменные треки

Выбери 2–4 трека под свою целевую компанию и роль.

### 4A. Совместная работа и синхронизация в реальном времени

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать Google Docs (совместное редактирование в реальном времени)](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/01_Design%20Google%20Docs%20%28real-time%20collaborative%20editing%29/README.ru.md) | Advanced | OT vs CRDT (Yjs, Automerge), курсоры и presence, офлайн-правки, снапшоты, история версий и слияние | 📝 |
| 2 | [Спроектировать совместные таблицы (Google Sheets)](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/02_Design%20a%20Collaborative%20Spreadsheet%20%28Google%20Sheets%29/README.ru.md) | Hard | Конфликты на уровне ячеек, граф зависимостей формул, пересчёт, синхронизация | 📝 |
| 3 | [Спроектировать живые комментарии и реакции](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/03_Design%20a%20Live%20Comments%20or%20Reactions%20System/README.ru.md) | Medium | Ветки ответов, push в реальном времени, fan-out для вирусных постов, сэмплирование реакций | 📝 |
| 4 | [Спроектировать бэкенд мультиплеерной игры](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/04_Design%20a%20Multiplayer%20Game%20Backend/README.ru.md) | Hard | Авторитетный сервер, tick model, компенсация лага, матчмейкинг, античит | 📝 |
| 5 | [Спроектировать сервис presence и индикатора «печатает...»](03_Tier%202%20Domain%20Tracks/A.%20Collaboration%20and%20Real-Time%20Sync/05_Design%20a%20Presence%20and%20Typing%20Indicator%20Service/README.ru.md) | Medium | Heartbeats, TTL, pub/sub fan-out, масштабирование до миллионов соединений | 📝 |

### 4B. Соцсети и медиа массового масштаба

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать видеоленту в стиле TikTok](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/01_Design%20a%20TikTok-Style%20Video%20Feed/README.ru.md) | Hard | Генерация кандидатов, ML-ранжирование, предзагрузка, cold start, CDN | 📝 |
| 2 | [Спроектировать стриминг с реакциями в реальном времени (Twitch / TikTok Live)](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/02_Design%20Live%20Streaming%20with%20Real-Time%20Reactions%20%28Twitch%20or%20TikTok%20Live%29/README.ru.md) | Hard | Ingest, доставка с низкой задержкой (<2 с), fan-out чата на миллионы зрителей, backpressure | 📝 |
| 3 | [Спроектировать хранилище социального графа (как Meta TAO)](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/03_Design%20a%20Social%20Graph%20Storage%20%28Meta%20TAO-like%29/README.ru.md) | Hard | Графовая модель поверх шардированных хранилищ, уровни кэша, запросы «друзья друзей» | 📝 |
| 4 | [Спроектировать глобальный сервис профилей пользователей](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/04_Design%20a%20Global%20User%20Profile%20Service/README.ru.md) | Medium | Multi-region репликация, read-your-writes, локализация данных | 📝 |
| 5 | [Спроектировать active-active ленту новостей в нескольких регионах](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/05_Design%20a%20Multi-Region%20Active-Active%20News%20Feed/README.ru.md) | Advanced | Расширение ленты из Tier 1: межрегиональная репликация, разрешение конфликтов, failover | 📝 |
| 6 | [Спроектировать пайплайн обработки фото и медиа](03_Tier%202%20Domain%20Tracks/B.%20Consumer-Scale%20Social%20and%20Media/06_Design%20a%20Photo%20or%20Media%20Processing%20Pipeline/README.ru.md) | Medium | Асинхронная обработка, превью, модерация контента, дедупликация | 📝 |

### 4C. Распределённые хранилища и базы данных

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать объектное хранилище (как S3)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/01_Design%20Blob%20or%20Object%20Storage%20%28S3-like%29/README.ru.md) | Hard | Разделение metadata и data plane, erasure coding, надёжность (11 девяток), гео-репликация | 📝 |
| 2 | [Спроектировать сервис распределённых блокировок и координации (Chubby / ZooKeeper)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/02_Design%20a%20Distributed%20Lock%20or%20Coordination%20Service%20%28Chubby%20or%20ZooKeeper%29/README.ru.md) | Hard | Консенсус, выбор лидера, leases, watches, fencing tokens | 📝 |
| 3 | [Спроектировать шардированную SQL-БД с онлайн-решардингом (как Vitess)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/03_Design%20a%20Sharded%20SQL%20Database%20with%20Online%20Resharding%20%28Vitess-like%29/README.ru.md) | Hard | Маршрутизация запросов, миграции без простоя, запросы между шардами | 📝 |
| 4 | [Спроектировать wide-column БД (Cassandra / Bigtable)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/04_Design%20a%20Wide-Column%20Database%20%28Cassandra%20or%20Bigtable%29/README.ru.md) | Hard | LSM-деревья, SSTables, compaction, настраиваемая консистентность | 📝 |
| 5 | [Спроектировать распределённую файловую систему (GFS / HDFS)](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/05_Design%20a%20Distributed%20File%20System%20%28GFS%20or%20HDFS%29/README.ru.md) | Hard | Chunk-серверы, мастер с метаданными, репликация, восстановление после сбоев | 📝 |
| 6 | [Спроектировать time-series хранилище на миллиарды событий в секунду](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/06_Design%20Time-Series%20Storage%20for%20Billions%20of%20Events%20or%20sec/README.ru.md) | Advanced | Сжатие (Gorilla), даунсэмплинг, уровни хранения, высокая кардинальность | 📝 |
| 7 | [Спроектировать multi-region репликацию без конфликтов](03_Tier%202%20Domain%20Tracks/C.%20Distributed%20Storage%20and%20Databases/07_Design%20a%20Multi-Region%20Conflict-Free%20Replication%20System/README.ru.md) | Advanced | CRDT, version vectors, causal consistency, сходимость | 📝 |

### 4D. E-commerce, финтех и критичные системы

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать e-commerce платформу (Amazon / Shopify)](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/01_Design%20an%20E-commerce%20Platform%20%28Amazon%20or%20Shopify%29/README.ru.md) | Medium | Каталог, корзина, оформление заказа, workflow заказа, поиск | 📝 |
| 2 | [Спроектировать сервис корзины](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/02_Design%20a%20Shopping%20Cart%20Service/README.ru.md) | Medium | Корзины гостей и авторизованных пользователей, слияние, доступность важнее консистентности | 📝 |
| 3 | [Спроектировать систему консистентности складских остатков](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/03_Design%20an%20Inventory%20Consistency%20System/README.ru.md) | Hard | Резервирование, защита от overselling, sagas, флэш-распродажи | 📝 |
| 4 | [Спроектировать double-entry ledger / кошелёк](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/04_Design%20a%20Double-Entry%20Ledger%20or%20Wallet/README.ru.md) | Hard | Неизменяемые проводки, балансы, строгая консистентность, аудит, сверка | 📝 |
| 5 | [Спроектировать систему обнаружения мошенничества в реальном времени](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/05_Design%20a%20Real-Time%20Fraud%20Detection%20System/README.ru.md) | Hard | Потоковые фичи, ML-скоринг с низкой задержкой, движок правил, обратная связь | 📝 |
| 6 | [Спроектировать аукцион (eBay)](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/06_Design%20an%20Auction%20System%20%28eBay%29/README.ru.md) | Hard | Порядок ставок, конкурентный доступ, закрытие аукциона, защита от снайпинга | 📝 |
| 7 | [Спроектировать рекламный аукцион / Real-Time Bidding](03_Tier%202%20Domain%20Tracks/D.%20E-commerce%2C%20Fintech%20and%20Mission-Critical/07_Design%20an%20Ad%20Auction%20or%20Real-Time%20Bidding%20System/README.ru.md) | Advanced | Бюджет 50–100 мс, fan-out bid-запросов, распределение бюджета (pacing) | 📝 |

### 4E. AI, LLM и ML-инфраструктура

Самая быстрорастущая категория задач на интервью в 2026–2027.

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать систему обслуживания LLM (как ChatGPT)](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/01_Design%20a%20ChatGPT-like%20LLM%20Serving%20System/README.ru.md) | Hard | Стриминг токенов, continuous batching, KV cache, планирование GPU, стоимость токена | 📝 |
| 2 | [Спроектировать LLM-шлюз / роутер](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/02_Design%20an%20LLM%20Gateway%20or%20Router/README.ru.md) | Medium | Маршрутизация между провайдерами, fallback, лимиты, семантический кэш, учёт затрат | 📝 |
| 3 | [Спроектировать RAG-пайплайн](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/03_Design%20a%20RAG%20Pipeline/README.ru.md) | Hard | Чанкинг, эмбеддинги, гибридный поиск, реранкинг, управление контекстом, актуальность данных | 📝 |
| 4 | [Спроектировать агентную AI-систему](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/04_Design%20an%20Agentic%20AI%20System/README.ru.md) | Hard | Вызов инструментов, многошаговая оркестрация, память, песочница, guardrails, observability | 📝 |
| 5 | [Спроектировать векторную БД / хранилище эмбеддингов](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/05_Design%20a%20Vector%20Database%20or%20Embedding%20Store/README.ru.md) | Advanced | Индексы HNSW / IVF, фильтрация, шардирование, гибридный поиск, обновления | 📝 |
| 6 | [Спроектировать платформу оценки LLM и guardrails](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/06_Design%20an%20LLM%20Evaluation%20and%20Guardrails%20Platform/README.ru.md) | Medium | Офлайн-evals, онлайн-мониторинг, фильтры безопасности, обнаружение регрессий | 📝 |
| 7 | [Спроектировать рекомендательную систему (Netflix / Amazon)](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/07_Design%20a%20Recommendation%20System%20%28Netflix%20or%20Amazon%29/README.ru.md) | Hard | Retrieval (two-tower), ранжирование, реранкинг, обратная связь в реальном времени, A/B-тесты | 📝 |
| 8 | [Спроектировать Feature Store](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/08_Design%20a%20Feature%20Store/README.ru.md) | Advanced | Консистентность офлайн и онлайн, point-in-time correctness, отдача с низкой задержкой | 📝 |
| 9 | [Спроектировать сервис ML-инференса в реальном времени (10M RPS, <10 мс)](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/09_Design%20a%20Real-Time%20ML%20Inference%20Service%20%2810M%20RPS%2C%20%3C10%20ms%29/README.ru.md) | Advanced | Model serving, батчинг, квантизация, автоскейлинг GPU | 📝 |
| 10 | [Спроектировать платформу обучения и дообучения LLM](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/10_Design%20an%20LLM%20Fine-Tuning%20and%20Training%20Platform/README.ru.md) | Advanced | Распределённое обучение, чекпоинты, планирование задач, версионирование датасетов | 📝 |
| 11 | [Спроектировать оркестрацию GPU-кластера](03_Tier%202%20Domain%20Tracks/E.%20AI%2C%20LLM%20and%20ML%20Infrastructure/11_Design%20a%20GPU%20Cluster%20Orchestration%20System/README.ru.md) | Advanced | Gang scheduling, multi-tenancy, вытеснение задач, утилизация | 📝 |

### 4F. Обработка данных и распределённые вычисления

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать пайплайн потоковой обработки (как Flink)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/01_Design%20a%20Stream%20Processing%20Pipeline%20%28Flink-like%29/README.ru.md) | Advanced | Окна, watermarks, состояние, чекпоинты, exactly-once | 📝 |
| 2 | [Спроектировать движок batch-вычислений (MapReduce / Spark)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/02_Design%20a%20Batch%20Compute%20Engine%20%28MapReduce%20or%20Spark%29/README.ru.md) | Advanced | Выполнение DAG, shuffle, локальность данных, восстановление после сбоев | 📝 |
| 3 | [Спроектировать распределённый планировщик задач (cron в масштабе)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/03_Design%20a%20Distributed%20Job%20Scheduler%20%28cron%20at%20scale%29/README.ru.md) | Hard | Приоритеты, справедливость, вытеснение, запуск ровно один раз, ретраи | 📝 |
| 4 | [Спроектировать систему оркестрации workflow (Airflow / Temporal)](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/04_Design%20a%20Workflow%20Orchestration%20System%20%28Airflow%20or%20Temporal%29/README.ru.md) | Medium | DAG, durable execution, ретраи, backfill | 📝 |
| 5 | [Спроектировать аналитику кликстрима в реальном времени](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/05_Design%20a%20Real-Time%20Clickstream%20Analytics%20System/README.ru.md) | Medium | Сбор событий, агрегация, OLAP-хранилище, дашборды | 📝 |
| 6 | [Спроектировать систему автоскейлинга](03_Tier%202%20Domain%20Tracks/F.%20Data%20Processing%20and%20Distributed%20Compute/06_Design%20an%20Autoscaling%20System/README.ru.md) | Hard | Масштабирование по метрикам и предиктивное, cooldown, борьба с осцилляциями | 📝 |

### 4G. Сети, надёжность и multi-region

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать API Gateway](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/01_Design%20an%20API%20Gateway/README.ru.md) | Medium | AuthN/AuthZ, rate limits, маршрутизация, квоты, observability | 📝 |
| 2 | [Спроектировать глобальную балансировку нагрузки](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/02_Design%20a%20Global%20Load%20Balancing%20System/README.ru.md) | Hard | GeoDNS, Anycast, health checks, маршрутизация по задержке, failover | 📝 |
| 3 | [Спроектировать CDN с edge-вычислениями](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/03_Design%20a%20CDN%20with%20Edge%20Compute/README.ru.md) | Hard | Иерархия кэшей, очистка, edge-функции, TLS termination | 📝 |
| 4 | [Спроектировать service discovery](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/04_Design%20a%20Service%20Discovery%20System/README.ru.md) | Medium | Реестр сервисов, health checks, client-side vs server-side discovery | 📝 |
| 5 | [Спроектировать стратегию disaster recovery](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/05_Design%20a%20Disaster%20Recovery%20Strategy/README.ru.md) | Advanced | RPO/RTO, бэкапы, active-active vs active-passive, учения по failover | 📝 |
| 6 | [Спроектировать систему деплоя без простоя](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/06_Design%20a%20Zero-Downtime%20Deployment%20System/README.ru.md) | Medium | Blue-green, canary, откат, миграции схемы БД | 📝 |
| 7 | [Спроектировать платформу feature flags и A/B-тестов](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/07_Design%20a%20Feature%20Flag%20and%20A-B%20Testing%20Platform/README.ru.md) | Medium | Таргетинг, стабильное распределение по группам, быстрая проверка флагов, статистика | 📝 |
| 8 | [Спроектировать multi-tenant SaaS платформу](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/08_Design%20a%20Multi-Tenant%20SaaS%20Platform/README.ru.md) | Advanced | Модели изоляции, noisy neighbors, квоты, данные по тенантам | 📝 |
| 9 | [Спроектировать serverless / edge compute платформу](03_Tier%202%20Domain%20Tracks/G.%20Networking%2C%20Reliability%20and%20Multi-Region/09_Design%20a%20Serverless%20or%20Edge%20Compute%20Platform/README.ru.md) | Advanced | Изоляция (V8 isolates, microVM), холодный старт, размещение | 📝 |

### 4H. Observability

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать систему метрик и алертинга](03_Tier%202%20Domain%20Tracks/H.%20Observability/01_Design%20a%20Metrics%20and%20Alerting%20System/README.ru.md) | Medium | Time-series БД, агрегация, кардинальность, маршрутизация алертов | 📝 |
| 2 | [Спроектировать пайплайн агрегации логов](03_Tier%202%20Domain%20Tracks/H.%20Observability/02_Design%20a%20Log%20Aggregation%20Pipeline/README.ru.md) | Medium | Агенты-шипперы, индексация, уровни хранения, движок запросов | 📝 |
| 3 | [Спроектировать систему распределённой трассировки](03_Tier%202%20Domain%20Tracks/H.%20Observability/03_Design%20a%20Distributed%20Tracing%20System/README.ru.md) | Medium | Передача контекста, сэмплирование, хранение спанов (OpenTelemetry) | 📝 |

### 4I. Безопасность и приватность

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать систему аутентификации и авторизации](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/01_Design%20an%20Authentication%20and%20Authorization%20System/README.ru.md) | Hard | OAuth2, OIDC, сессии vs токены, RBAC/ABAC, отзыв токенов | 📝 |
| 2 | [Спроектировать систему управления секретами (как Vault)](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/02_Design%20a%20Secrets%20Management%20System%20%28Vault-like%29/README.ru.md) | Hard | Шифрование, ротация ключей, динамические секреты, журнал аудита | 📝 |
| 3 | [Спроектировать хранилище пользовательских данных с учётом приватности](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/03_Design%20Privacy-Aware%20User%20Data%20Storage/README.ru.md) | Advanced | Шифрование at rest, журнал доступа, удаление по GDPR, локализация данных | 📝 |
| 4 | [Спроектировать пайплайн анонимизации / differential privacy](03_Tier%202%20Domain%20Tracks/I.%20Security%20and%20Privacy/04_Design%20a%20Data%20Anonymization%20or%20Differential%20Privacy%20Pipeline/README.ru.md) | Advanced | k-anonymity, бюджеты differential privacy, соответствие регуляциям | 📝 |

### 4J. Специфика SpaceX и Tesla

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать пайплайн телеметрии для миллионов датчиков](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/01_Design%20a%20Telemetry%20Pipeline%20for%20Millions%20of%20Sensors/README.ru.md) | Advanced | Высокопроизводительный ingest, сжатие, обнаружение аномалий, уровни хранения | 📝 |
| 2 | [Спроектировать систему OTA-обновлений для парка автомобилей](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/02_Design%20an%20OTA%20Update%20System%20for%20a%20Vehicle%20Fleet/README.ru.md) | Advanced | Дельта-обновления, поэтапный раскат, атомарная установка, безопасный откат | 📝 |
| 3 | [Спроектировать систему управления автопарком](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/03_Design%20a%20Fleet%20Management%20System/README.ru.md) | Hard | Отслеживание машин, маршрутизация, зарядка, удалённые команды | 📝 |
| 4 | [Спроектировать сеть зарядных станций (Superchargers)](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/04_Design%20a%20Charging%20Station%20Network%20%28Superchargers%29/README.ru.md) | Medium | Доступность, бронирование, распределение нагрузки, платежи | 📝 |
| 5 | [Спроектировать safety-critical систему управления реального времени](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/05_Design%20a%20Safety-Critical%20Real-Time%20Control%20System/README.ru.md) | Hard | Резервирование, голосование (triple modular redundancy), детерминизм, отказоустойчивость | 📝 |
| 6 | [Спроектировать edge AI инференс на машинах и спутниках](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/06_Design%20Edge%20AI%20Inference%20on%20Vehicles%20or%20Satellites/README.ru.md) | Advanced | Модели на устройстве, бюджет задержки, fallback в облако, версионирование моделей | 📝 |
| 7 | [Спроектировать обновление и версионирование моделей на edge-устройствах](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/07_Design%20a%20Model%20Update%20and%20Versioning%20System%20for%20Edge%20Devices/README.ru.md) | Advanced | Версионирование, совместимость, canary на части парка, откат | 📝 |
| 8 | [Спроектировать управление спутниковой группировкой (как Starlink)](03_Tier%202%20Domain%20Tracks/J.%20SpaceX%20and%20Tesla%20Specific/08_Design%20Satellite%20Constellation%20Management%20%28Starlink-like%29/README.ru.md) | Advanced | Динамическая маршрутизация, межспутниковые каналы, handoff, наземные станции | 📝 |

---

## 5. Tier 3 Нишевые и бонусные темы

На обычных SWE-интервью встречаются редко. Изучай их только для специализированных инфраструктурных ролей или после Tier 1–2.

| # | Задача | Уровень | Ключевые аспекты | Статус |
|:-:|:-------|:-------:|:-----------------|:------:|
| 1 | [Спроектировать Google Search (полный поисковик)](04_Tier%203%20Niche%20and%20Bonus/01_Design%20Google%20Search%20%28full%20engine%29/README.ru.md) | Advanced | Краулинг, индексация, ранжирование, отдача в масштабе всего веба | 📝 |
| 2 | [Спроектировать колоночную аналитическую БД (как BigQuery)](04_Tier%203%20Niche%20and%20Bonus/02_Design%20a%20Columnar%20Analytics%20Database%20%28BigQuery-like%29/README.ru.md) | Advanced | Колоночные форматы, векторизованное выполнение, partition pruning | 📝 |
| 3 | [Спроектировать Data Lakehouse (Iceberg / Delta Lake)](04_Tier%203%20Niche%20and%20Bonus/03_Design%20a%20Data%20Lakehouse%20%28Iceberg%20or%20Delta%20Lake%29/README.ru.md) | Advanced | ACID поверх объектного хранилища, time travel, эволюция схемы | 📝 |
| 4 | [Спроектировать архитектуру «лог как база данных»](04_Tier%203%20Niche%20and%20Bonus/04_Design%20a%20Log-as-Database%20Architecture/README.ru.md) | Advanced | Event sourcing, материализованные представления, replay | 📝 |
| 5 | [Спроектировать HPC-кластер](04_Tier%203%20Niche%20and%20Bonus/05_Design%20a%20High-Performance%20Computing%20Cluster/README.ru.md) | Advanced | MPI, интерконнекты с низкой задержкой, размещение задач | 📝 |
| 6 | [Спроектировать систему виртуализации](04_Tier%203%20Niche%20and%20Bonus/06_Design%20a%20Virtualization%20System/README.ru.md) | Advanced | Гипервизоры, планирование VM, живая миграция | 📝 |
| 7 | [Спроектировать гибридную облачную инфраструктуру](04_Tier%203%20Niche%20and%20Bonus/07_Design%20a%20Hybrid%20Cloud%20Infrastructure/README.ru.md) | Advanced | Синхронизация on-prem и облака, сети, федерация идентичности | 📝 |

---

## 6. План подготовки на 12 недель

| Недели | Фокус | Результат |
|:------:|:------|:----------|
| 1–2 | Фреймворк ответа + основы 1–8 | Конспект по каждой теме, практика оценок |
| 3 | Основы 9–16 | Конспект, 2 простые задачи (сокращатель ссылок, генератор ID) |
| 4–6 | Задачи Tier 1, №2–12 | 3–4 задачи в неделю, 1 mock-интервью в неделю |
| 7–8 | Задачи Tier 1, №13–20 | 4 задачи в неделю, 1–2 mock-интервью в неделю |
| 9–10 | Треки Tier 2 под целевую компанию | 2 трека, 4–6 задач, 2 mock-интервью в неделю |
| 11 | Трек AI/LLM (4E) | Обслуживание LLM, RAG, агентные системы, рекомендации |
| 12 | Повторение и mock-интервью | 3–4 полных mock-интервью, проработка слабых тем |

**Шаблон разбора задачи.** Для каждой задачи заведи отдельный файл со разделами: требования, оценки, API, модель данных, схема, 2–3 deep dive, trade-offs, сценарии сбоев, что изменится при росте в 10 раз.

**Правило:** задача считается ✅, только если ты можешь объяснить её вслух за 45 минут без подсказок.

---

## 7. Ресурсы

**Книги**
- *Designing Data-Intensive Applications*, Martin Kleppmann (на русском: «Высоконагруженные приложения»)
- *System Design Interview*, том 1 и 2, Alex Xu
- *Machine Learning System Design Interview*, Ali Aminian и Alex Xu
- *Database Internals*, Alex Petrov

**Курсы и практика**
- ByteByteGo
- Hello Interview (гайды и mock-интервью)
- Grokking the System Design Interview
- Mock-интервью с другими людьми (Pramp, interviewing.io, друзья)

**Классические статьи**
- Google: GFS, MapReduce, Bigtable, Chubby, Spanner
- Amazon: Dynamo
- Raft (*In Search of an Understandable Consensus Algorithm*)
- Kafka (LinkedIn)
- Facebook: TAO, Memcache at scale

**Инженерные блоги**
- Инженерные блоги Meta, Netflix, Uber, Discord, Stripe, Cloudflare, Airbnb, Pinterest, LinkedIn
