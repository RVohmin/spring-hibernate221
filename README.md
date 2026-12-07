# spring-hibernate221

Интеграция Hibernate со Spring на Java Config: сущности, DAO и консольное демо.

## Стек

- Java 8
- Spring 5.3 (context, orm)
- Hibernate 5
- PostgreSQL

## Что внутри

- `model` — сущности `User`, `Car`;
- `dao` — `UserDao` / `UserDaoImp` (CRUD над пользователями);
- `service` — `UserService` / `UserServiceImp`;
- `config` — `AppConfig` (источник данных, `SessionFactory`, менеджер транзакций);
- `MainApp` — точка входа (консольное демо).

## Запуск

1. Создайте базу данных и настройте источник данных в
   `src/main/java/hiber/config/AppConfig.java`.
2. Запустите `src/main/java/hiber/MainApp.java`.
