# FastAPI CRUD Application

![FastAPI](https://img.shields.io/badge/FastAPI-005571?logo=fastapi)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)

Простое CRUD-приложение с REST API и веб-интерфейсом, реализованное на FastAPI.

## 🚀 Возможности

- **REST API** — для интеграции с фронтендом, мобильными приложениями и т.д.
- **Веб-интерфейс** — простой UI через Jinja2-шаблоны (без JavaScript)
- **Автоматическая генерация ID**
- **Полная очистка базы** одним запросом
- **Встроенная документация** (Swagger UI / ReDoc)

## 📂 Структура проекта

```
fastapi-web-crud/
├── crud.py # Основной файл приложения
├── static/
│ └── style.css # Стили для веб-интерфейса
├── templates/
│ ├── create.html # Форма создания сообщения
│ ├── detail.html # Страница деталей
│ └── index.html # Главная страница со списком
├── requirements.txt # Зависимости
└── README.md # Эта документация
```


## ⚙️ Установка и запуск

### 1. Создайте виртуальное окружение

```bash
python -m venv venv
source venv/bin/activate  # Linux/MacOS
venv\Scripts\activate   # Windows
```

### 2. Установите зависимости

```bash
pip install -r requirements.txt
```

### 3. Запустите приложение

```bash
uvicorn crud:app --reload
```

### 4. Откройте в браузере

- Веб-интерфейс: `http://localhost:8000/web/messages`
- API документация: `http://localhost:8000/docs`
- Альтернативная документация: `http://localhost:8000/redoc`

## 🌐 Основные API-эндпоинты

| Метод  | Эндпоинт             | Описание                        |
|--------|----------------------|---------------------------------|
| GET    | /messages            | Получить все сообщения          |
| POST   | /messages            | Создать новое сообщение         |
| GET    | /messages/{id}       | Получить сообщение по ID        |
| PUT    | /messages/{id}       | Обновить сообщение              |
| DELETE | /messages/{id}       | Удалить сообщение               |
| DELETE | /messages            | Удалить все сообщения           |
| GET    | /web/messagese       | Веб: главная страница           |
| GET    | /web/messages        | Веб: страница создания          |
| POST   | /web/messages/create | Веб: обработка формы создания   |
| GET    | /web/messages/{id}   | Веб: страница деталей сообщения |