# TradeSync / tAIres — Платформа автоматизации B2B-закупок шин

Единый корневой репозиторий, объединяющий клиентскую часть (**TradeSync**) и серверную часть (**tAIres Server**) через Git Submodules и единый `docker-compose.yml` для запуска одной командой.

Система автоматизирует цикл закупок автомобильных шин: загрузку прайс-листов поставщиков (`.xlsx`/`.csv`), ML-сопоставление позиций с эталонным каталогом, ручную валидацию (Active Learning), оптимизацию распределения заказов по поставщикам (**SplitOptimizer**) и экспорт спецификаций в **1С / ERP** (CommerceML 2.08 / Webhook).

---

## Структура репозитория

```text
full_progekt/
├── Server/                 # Submodule: Backend + ML-воркеры (FastAPI, Celery, PyTorch)
├── TradeSync_project/      # Submodule: Frontend SPA (Vue 3, TypeScript, Nginx)
├── docker-compose.yml      # Единая оркестрация всех сервисов
├── .gitmodules             # Конфигурация подмодулей Git
└── README.md               # Документация проекта
```

---

## Стек технологий

### Frontend (`TradeSync_project`)
- **Фреймворк и язык:** Vue 3 (`3.5+`, Composition API, `<script setup>`), TypeScript (`~6.0`)
- **Сборка:** Vite (`8.x`), `vue-tsc`
- **Маршрутизация и состояние:** Vue Router (`5.x`), Pinia (`4.x`)
- **Стилизация и иконки:** Tailwind CSS v4 (`@tailwindcss/postcss`), `@lucide/vue`
- **Утилиты и сеть:** `@vueuse/core`, Axios (`1.x`, JWT-интерцепторы), нативный WebSocket API (живой прогресс ML-обработки)
- **Production-раздача:** Nginx (`nginx:1.27-alpine`) с поддержкой SPA-роутинга и проксированием `/auth` и `/api` (включая WebSocket) на `server:8000`

### Backend & ML (`Server`)
- **Ядро и язык:** Python `3.14`, пакетный менеджер `uv`, FastAPI (`0.141+`, REST API + WebSocket)
- **База данных и миграции:** PostgreSQL 15 + расширение **pgvector** (`HNSW`-индекс по косинусному расстоянию), SQLAlchemy 2.0 (`asyncpg`), Alembic
- **Асинхронные очереди:** Celery (`5.6+`) + Redis (`7-alpine`) — очереди `celery_tasks` и `ml`
- **ML и эмбеддинги:** PyTorch (`2.6+`), Sentence-Transformers (`3.4+`, модель `intfloat/multilingual-e5-large`, размерность `1024`), контур дообучения **tAIres-Trainer**
- **Оптимизация и данные:** SciPy (`scipy.optimize.milp` для сплита заказов), Pandas, OpenPyXL
- **Безопасность и интеграции:** JWT (`PyJWT`), Argon2 (`pwdlib`), `httpx` (Webhook с подписью `HMAC-SHA256`), `boto3` (S3 / MinIO для весов моделей и телеметрии)

### Инфраструктура (Docker Compose)
- **`db`** (`pgvector/pgvector:pg15`) — PostgreSQL + pgvector
- **`redis`** (`redis:7-alpine`) — брокер задач Celery и Pub/Sub для WebSocket-прогресса
- **`minio`** (`pgsty/silo:latest`) — S3-совместимое хранилище обученных моделей
- **`migrate`** — одноразовый контейнер применения миграций Alembic (`alembic upgrade head`)
- **`server`** — FastAPI API и WebSocket-сервер
- **`celery_worker`** — обработчик фоновых задач (`celery_tasks`)
- **`ml_worker`** — обработчик ML-задач (`ml`, `--concurrency=1`)
- **`frontend`** — собранный Vue-клиент на базе Nginx

---

## Быстрый старт

### Требования
- **Git**
- **Docker** и **Docker Compose** (v2+)

### 1. Скачивание проекта

Клонируйте репозиторий **вместе с подмодулями** (`Server` и `TradeSync_project`):

```bash
git clone --recurse-submodules <URL_корневого_репозитория>
cd full_progekt
```

Если репозиторий уже был склонирован без флага `--recurse-submodules`, подтяните подмодули вручную:

```bash
git submodule update --init --recursive
```

### 2. Настройка окружения (опционально)

Все сервисы в `docker-compose.yml` уже имеют рабочие значения по умолчанию для локального запуска. При необходимости можно создать свой `.env` в корне или в `Server/.env` (на основе `Server/.env.example`), например, чтобы переопределить порт фронтенда (`FRONTEND_PORT=5173`), секреты или параметры модели.

### 3. Запуск одной командой

Из корневой папки выполните:

```bash
docker compose up --build -d
```

Docker автоматически поднимет базы данных, дождётся их готовности, применит миграции Alembic и запустит бэкенд, воркеры и фронтенд.

### 4. Первичное наполнение БД и расчёт эмбеддингов (при первом запуске)

Загрузите тестовых пользователей (`fulladmin@taires.com` / `fulladmin123` (`full_admin`), `admin@taires.com` / `admin123` (`admin`), `manager@taires.com` / `manager123` (`manager`), `buyer@taires.com` / `buyer123` (`manager`), `user@taires.com` / `user123` (`user` — ожидает подтверждения)), поставщиков и справочник шин, а затем сгенерируйте векторы каталога:

```bash
docker compose exec server uv run --no-dev python scripts/seed_db.py
docker compose exec ml_worker uv run --no-dev python scripts/build_tire_embeddings.py
```

---

## Доступные адреса

После запуска сервисы доступны по следующим адресам:

| Сервис | Адрес | Примечание |
|---|---|---|
| **Web-интерфейс (TradeSync)** | http://localhost:5173 | Порт задаётся переменной `FRONTEND_PORT` |
| **API / Swagger UI** | http://localhost:8000/docs | Документация OpenAPI и тестирование эндпоинтов |
| **MinIO Console** | http://localhost:9001 | Логин/пароль по умолчанию: `minioadmin` / `minioadmin123` |

---

## Полезные команды

```bash
# Посмотреть статус контейнеров
docker compose ps

# Посмотреть логи (всех сервисов или конкретного)
docker compose logs -f
docker compose logs -f server ml_worker

# Остановить проект
docker compose down

# Остановить проект и удалить тома (БД, кэш моделей, MinIO)
docker compose down -v

# Обновить оба подмодуля до последних коммитов из удалённых веток
git submodule update --remote
```
