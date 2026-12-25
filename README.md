# BPI-23Z — CRM-система

Учебный проект: CRM для автоматизации бизнес-процессов. Backend на Python/FastAPI, БД PostgreSQL, кэш/брокер Redis, миграции Alembic, запуск через Docker Compose.

## Стек

- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy, Alembic
- **БД:** PostgreSQL 15
- **Кэш/брокер:** Redis 7
- **Инфраструктура:** Docker, Docker Compose
- **Тесты:** pytest
- **Frontend:** JavaScript (папка `frontend/`)

## Что умеет

- Управление клиентами: карточка, история взаимодействий, сегментация
- Задачи и напоминания: дедлайны, уведомления
- Бизнес-логика: назначение ответственного менеджера при новой заявке, постановка задач по триггерам, уведомления при смене статусов
- Сделки: создание по заявкам, смена статусов, отчёты
- REST API + Swagger (`/docs`)

## Запуск

### Через Docker Compose (рекомендуется)

```bash
docker-compose up --build
