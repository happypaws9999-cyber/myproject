# Инструкция по установке

## Требования

- Docker и Docker Compose
- Git

## Быстрая установка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd my-dog-ecommerce
```

2. Настройте переменные окружения:

Создайте файл `backend/.env` на основе `backend/.env.example`:
```bash
cp backend/.env.example backend/.env
```

Отредактируйте `backend/.env` и укажите необходимые значения:
- `SECRET_KEY` - секретный ключ для JWT (сгенерируйте случайную строку)
- `DATABASE_URL` - URL базы данных (по умолчанию используется из docker-compose)
- API ключи для интеграций (LiqPay, Новая Пошта и т.д.)

3. Запустите все сервисы:
```bash
docker-compose up -d
```

4. Примените миграции базы данных:
```bash
docker-compose exec backend alembic upgrade head
```

5. Создайте администратора:
```bash
docker-compose exec backend python -m app.scripts.create_admin admin admin@example.com password123
```

6. Откройте в браузере:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Документация: http://localhost:8000/docs

## Локальная разработка (без Docker)

### Backend

1. Установите Python 3.11+
2. Создайте виртуальное окружение:
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```

4. Настройте PostgreSQL и Redis локально

5. Создайте файл `.env` с настройками

6. Примените миграции:
```bash
alembic upgrade head
```

7. Запустите сервер:
```bash
uvicorn app.main:app --reload
```

### Frontend

1. Установите Node.js 18+
2. Установите зависимости:
```bash
cd frontend
npm install
```

3. Создайте файл `.env` с настройками

4. Запустите dev сервер:
```bash
npm run dev
```

## Структура проекта

```
my-dog-ecommerce/
├── backend/          # FastAPI приложение
├── frontend/         # React приложение
├── nginx/            # Конфигурация Nginx
└── docker-compose.yml
```

## Полезные команды

- Просмотр логов: `docker-compose logs -f [service_name]`
- Остановка сервисов: `docker-compose down`
- Перезапуск: `docker-compose restart [service_name]`
- Создание новой миграции: `docker-compose exec backend alembic revision --autogenerate -m "description"`

