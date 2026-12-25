# CRM System — CRM-система

Учебный проект: CRM для автоматизации бизнес-процессов. Backend на Python/FastAPI, БД PostgreSQL, Redis, миграции Alembic, запуск через Docker Compose.

## Стек

- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy, Alembic
- **БД:** PostgreSQL 15
- **Кэш/брокер:** Redis 7
- **Инфраструктура:** Docker, Docker Compose
- **Тесты:** pytest
- **Frontend:** JavaScript (`frontend/`)

## Что умеет

- Управление клиентами: карточка, история взаимодействий, сегментация
- Задачи и напоминания: дедлайны, уведомления
- Бизнес-логика: назначение ответственного менеджера при новой заявке, постановка задач по триггерам, уведомления при смене статусов
- Сделки: создание по заявкам, смена статусов, отчёты
- REST API + Swagger (`/docs`)

## Запуск

### 1. Требования

- Docker Desktop (Windows/Mac) или Docker + Docker Compose (Linux)
- Свободные порты: `5432` (PostgreSQL), `6379` (Redis), `8000` (FastAPI)

### 2. Первый запуск

```bash
docker-compose up --build
```

Что происходит:
1. Скачиваются образы `postgres:15-alpine` и `redis:7-alpine`.
2. Собирается образ `backend` из `Dockerfile`.
3. Поднимается `postgres`: создаётся БД `crm_db`, пользователь `crm_user` / `crm_password`.
4. Поднимается `redis`.
5. `backend` ждёт `postgres` (healthcheck `pg_isready`), затем запускает:
   ```
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```
6. При старте приложения `lifespan` вызывает `create_tables()` — таблицы в БД создаются автоматически.

Ожидаемые логи:
```text
postgres_1  | database system is ready to accept connections
redis_1     | Ready to accept connections
backend_1   | 🚀 Starting CRM System...
backend_1   | INFO:     Uvicorn running on http://0.0.0.0:8000
```

### 3. Проверить, что API работает

- Корень: `http://127.0.0.1:8000/` → `{"message": "Добро пожаловать в CRM систему!", "version": "1.0.0"}`
- Healthcheck: `http://127.0.0.1:8000/health` → `{"status": "healthy"}`
- Swagger: `http://127.0.0.1:8000/docs`

### 4. Полезные команды

```bash
# логи backend в реальном времени
docker-compose logs -f backend

# логи всех сервисов
docker-compose logs -f

# список запущенных контейнеров
docker-compose ps

# зайти внутрь backend (bash)
docker-compose exec backend bash

# перезапустить только backend
docker-compose restart backend
```

### 5. Остановить

```bash
# остановить, данные в volumes сохраняются
docker-compose down

# остановить и удалить данные (БД, Redis)
docker-compose down -v
```

### 6. Запуск без Docker (локально)

```bash
pip install -r requirements.txt
# PostgreSQL и Redis должны быть запущены локально
# DATABASE_URL и REDIS_URL — в .env (localhost)
uvicorn main:app --reload
```

### 7. Типичные проблемы

| Проблема | Причина | Решение |
|---|---|---|
| `port is already allocated` | порт 5432/6379/8000 занят | `docker-compose down`, или поменять порт в `docker-compose.yml` |
| `backend exited with code 1` | ошибка подключения к БД / миграций | `docker-compose logs backend` — смотреть traceback |
| `relation "..." does not exist` | таблицы не созданы | проверить, что `create_tables()` вызвался (лог «Starting CRM System...»); при необходимости — `alembic upgrade head` |
| Swagger не открывается | backend не стартовал | `docker-compose ps` — проверить статус `backend` |

## Структура

```text
BPI-23Z/
├── alembic/                 # миграции БД
├── app/                     # backend: роуты, сервисы, модели
│   ├── api/v1/              # роуты API v1
│   └── core/                # config, database
├── frontend/src/services/   # JS-клиент
├── tests/                   # pytest
├── main.py                  # точка входа FastAPI
├── Dockerfile
├── docker-compose.yml       # postgres + redis + backend
├── requirements.txt
└── .env
```

## Переменные окружения

| Переменная | Значение (пример) |
|---|---|
| `PROJECT_NAME` | `CRM System` |
| `VERSION` | `1.0.0` |
| `DATABASE_URL` | `postgresql+psycopg2://crm_user:crm_password@localhost/crm_db` |
| `REDIS_URL` | `redis://localhost:6379/0` |
| `SECRET_KEY` | секретный ключ (сгенерировать: `openssl rand -hex 32`) |
| `ALGORITHM` | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` |
| `BACKEND_CORS_ORIGINS` | `["http://localhost:3000","http://127.0.0.1:3000"]` |

## Чему научился

- Проектирование БД и миграции через Alembic
- Сервисный слой и бизнес-логика на FastAPI
- Работа с PostgreSQL и Redis
- Docker Compose для многоконтейнерного запуска
- Тесты (pytest)
