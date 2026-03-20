# Student Accounting System

## Запуск проекта

### Требования
- Docker
- Docker Compose

### Установка и запуск

1. Клонировать репозиторий:
```bash
git clone <url>
cd student-accounting
```

2. Запустить контейнеры:
```bash
docker compose up -d
```

3. Установить Laravel:
```bash
docker compose exec app composer create-project laravel/laravel .
```

4. Настроить .env:
```bash
cp src/.env.example src/.env
# Отредактировать DB_* параметры:
# DB_HOST=db
# DB_DATABASE=students
# DB_USERNAME=root
# DB_PASSWORD=root
```

5. Применить права:
```bash
docker compose exec app chmod -R 777 storage bootstrap/cache
```

6. Выполнить миграции:
```bash
docker compose exec app php artisan migrate
```

### Доступ
- Laravel: http://localhost:8000
- phpMyAdmin: http://localhost:8080 (сервер: db, логин: root, пароль: root)
