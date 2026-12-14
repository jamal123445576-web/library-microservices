# Информационная система библиотеки

Учебный проект по теме микросервисной архитектуры. Система позволяет просматривать книги, регистрировать читателей, выдавать и возвращать книги.

## Архитектура

```text
Client (браузер / curl)
        |
        v
API Gateway (Nginx, localhost:8080)
   |          |          |
   v          v          v
Books       Members     Loans
Service     Service     Service
   |          |          |  HTTP: проверяет книгу и читателя
   +----------+----------+
              |
              v
       PostgreSQL 16
       volume: db_data
```

### C4 — Context
Читатель взаимодействует с информационной системой библиотеки через API Gateway. Система использует PostgreSQL для хранения книг, читателей и выдач.

### C4 — Container
Контейнеры: API Gateway (Nginx), Books Service (.NET 8), Members Service (.NET 8), Loans Service (.NET 8), PostgreSQL 16.

### C4 — Component
- Books Service: получение списка/одной книги и добавление книги.
- Members Service: регистрация и просмотр читателей.
- Loans Service: создание выдачи и возврат книги. Перед созданием выдачи обращается по HTTP к Books Service и Members Service.
- PostgreSQL: таблицы `books`, `members`, `loans`.

## Технологии
C# / ASP.NET Core .NET 8, Npgsql, PostgreSQL 16, Docker, Docker Compose, Nginx.

## Запуск

Из корневой папки проекта:

```bash
docker compose up --build -d
docker compose ps
```

Gateway доступен по адресу `http://localhost:8080`.

## Проверка API

Получить книги:
```bash
curl http://localhost:8080/books
```

Добавить читателя:
```bash
curl -X POST http://localhost:8080/members -H "Content-Type: application/json" -d '{"name":"Иван Иванов","email":"ivan@example.com"}'
```

Создать выдачу (используйте реальные `id` из ответов; пример предполагает bookId=1 и memberId=1):
```bash
curl -X POST http://localhost:8080/loans -H "Content-Type: application/json" -d '{"bookId":1,"memberId":1}'
```

Посмотреть выдачи:
```bash
curl http://localhost:8080/loans
```

Вернуть книгу (подставьте ID выдачи из ответа):
```bash
curl -X POST http://localhost:8080/loans/1/return
```

Добавить книгу:
```bash
curl -X POST http://localhost:8080/books -H "Content-Type: application/json" -d '{"title":"Мастер и Маргарита","author":"Михаил Булгаков"}'
```

## Логи и остановка

```bash
docker compose logs
docker compose logs -f books
docker compose down
```

Данные PostgreSQL сохраняются в Docker volume `db_data`. Для обычного повторного запуска используйте `docker compose down`, затем `docker compose up --build -d`. Не используйте `docker compose down -v`, если хотите сохранить данные.

## Настройки

Параметры подключения и адреса сервисов передаются через `environment` в `docker-compose.yml`. Учебный пароль PostgreSQL указан в соответствии с заданием; не используйте такие значения для реальных систем.

## Источник кода

Исходный код сервисов подготовлен для данного учебного проекта, не скопирован из готового репозитория.
