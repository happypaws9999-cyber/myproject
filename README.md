# Интернет-магазин зоотоваров

Полнофункциональный интернет-магазин зоотоваров на Python (FastAPI) и React.js с развитой админ-панелью и интеграциями с украинскими сервисами доставки и платежными системами.

## Технологический стек

### Backend
- **Framework**: FastAPI 0.104+
- **Database**: PostgreSQL 14+
- **Cache**: Redis
- **Task Queue**: Celery
- **ORM**: SQLAlchemy 2.0+

### Frontend
- **Framework**: React.js 18+ с TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit
- **Build Tool**: Vite

### DevOps
- **Containerization**: Docker + Docker Compose
- **Web Server**: Nginx
- **SSL**: Let's Encrypt

## Быстрый старт

### Требования
- Docker и Docker Compose
- Node.js 18+ (для локальной разработки frontend)
- Python 3.11+ (для локальной разработки backend)

### Установка через Docker

```bash
# Клонировать репозиторий
git clone <repository-url>
cd my-dog-ecommerce

# Запустить все сервисы
docker-compose up -d

# Применить миграции
docker-compose exec backend alembic upgrade head

# Создать суперпользователя
docker-compose exec backend python -m app.scripts.create_admin
```

### Локальная разработка

#### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Настроить .env файл
alembic upgrade head
uvicorn app.main:app --reload
```

#### Frontend
```bash
cd frontend
npm install
cp .env.example .env
# Настроить .env файл
npm run dev
```

## Структура проекта

```
my-dog-ecommerce/
├── backend/              # FastAPI приложение
│   ├── app/
│   │   ├── api/         # API роуты
│   │   ├── models/      # SQLAlchemy модели
│   │   ├── schemas/     # Pydantic схемы
│   │   ├── crud/        # CRUD операции
│   │   ├── services/    # Бизнес-логика
│   │   ├── integrations/ # Интеграции
│   │   └── utils/       # Утилиты
│   ├── alembic/         # Миграции БД
│   └── requirements.txt
├── frontend/            # React приложение
│   ├── src/
│   │   ├── components/  # React компоненты
│   │   ├── pages/       # Страницы
│   │   ├── store/       # Redux store
│   │   └── services/    # API клиенты
│   └── package.json
└── docker-compose.yml   # Docker конфигурация
```

## Основной функционал

### Для клиентов
- Каталог товаров с фильтрацией и поиском
- Страница товара с галереей изображений
- Корзина и оформление заказа
- Система избранных
- Отзывы и рейтинги
- Программа лояльности

### Для администраторов
- Управление товарами и категориями
- Управление заказами
- Управление пользователями
- Система скидок и промокодов
- Аналитика и отчеты
- Импорт/экспорт товаров
- Управление контентом

## Интеграции

- **Доставка**: Новая Пошта, Укрпошта, Rozetka Delivery
- **Платежи**: LiqPay
- **Аналитика**: Google Analytics 4, Google Tag Manager
- **Маркетинг**: Google Merchant Center
- **Коммуникации**: Telegram, Viber, SMS-Fly, Email

## API Документация

После запуска сервера API документация доступна по адресу:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Лицензия

MIT

