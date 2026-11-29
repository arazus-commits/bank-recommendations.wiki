# Deployment — инструкция по развертыванию

## 1. Требуемые сервисы

| Компонент | Версия | Назначение |
|---|---|---|
| Java (JDK/JRE) | 17+ | запуск приложения (в `pom.xml` указан `java.version=17`) |
| PostgreSQL | 14+ | база правил рекомендаций (read/write), миграции Liquibase |
| H2 | встроенная (зависимость) | база знаний о пользователях (файловая БД), отдельный сервис не нужен |

> Telegram-бот в этом сервисе не запускается: он живёт в отдельном сервисе
> (ветка `feature/sprint-3-bot`) и ему нужен `TELEGRAM_BOT_TOKEN`.

## 2. Подготовка PostgreSQL

```sql
CREATE ROLE bank_user LOGIN PASSWORD 'bank_password';
CREATE DATABASE bank_rules OWNER bank_user;
```

Таблицы создаются автоматически миграциями Liquibase при старте приложения.
Приложение использует `spring.jpa.hibernate.ddl-auto=validate`, поэтому
если миграции не применились — сервис не запустится.

## 3. Переменные среды

| Переменная | Свойство Spring | Значение по умолчанию | Описание |
|---|---|---|---|
| `SPRING_DATASOURCE_URL` | `spring.datasource.url` | `jdbc:postgresql://localhost:5432/bank_rules` | подключение к PostgreSQL |
| `SPRING_DATASOURCE_USERNAME` | `spring.datasource.username` | `bank_user` | пользователь БД |
| `SPRING_DATASOURCE_PASSWORD` | `spring.datasource.password` | `bank_password` | пароль БД |
| `SPRING_DATASOURCE_DRIVER_CLASS_NAME` | `spring.datasource.driver-class-name` | `org.postgresql.Driver` | драйвер JDBC |
| `APPLICATION_RECOMMENDATIONS_DB_URL` | `application.recommendations-db.url` | `jdbc:h2:file:./transaction` | путь к H2 базе знаний |
| `SERVER_PORT` | `server.port` | `8081` | HTTP-порт приложения |
| `SPRING_H2_CONSOLE_ENABLED` | `spring.h2.console.enabled` | `true` | включить веб-консоль H2 |
| `SPRING_H2_CONSOLE_PATH` | `spring.h2.console.path` | `/h2-console` | путь консоли H2 |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `spring.jpa.hibernate.ddl-auto` | `validate` | режим схемы Hibernate |
| `SPRING_LIQUIBASE_CHANGE_LOG` | `spring.liquibase.change-log` | `classpath:db/changelog/db.changelog-master.xml` | мастер-чейнджлог Liquibase |
| `TELEGRAM_BOT_TOKEN` | — | — | только для сервиса бота (в этом приложении не используется) |

## 4. Сборка

Windows:
```powershell
.\mvnw.cmd clean package
```

Linux / macOS:
```bash
./mvnw clean package
```

Если PostgreSQL недоступен и падает тест `contextLoads` — сборка без тестов:
```powershell
.\mvnw.cmd clean package -DskipTests
```

Результат: `target/bank-recommendations-0.0.1-SNAPSHOT.jar`

## 5. Запуск

```powershell
java -jar target\bank-recommendations-0.0.1-SNAPSHOT.jar
```

С переменными среды (PowerShell):
```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/bank_rules"
$env:SPRING_DATASOURCE_USERNAME = "bank_user"
$env:SPRING_DATASOURCE_PASSWORD = "bank_password"
$env:SERVER_PORT = "8081"
java -jar target\bank-recommendations-0.0.1-SNAPSHOT.jar
```

Linux / macOS:
```bash
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/bank_rules"
export SPRING_DATASOURCE_USERNAME="bank_user"
export SPRING_DATASOURCE_PASSWORD="bank_password"
java -jar target/bank-recommendations-0.0.1-SNAPSHOT.jar
```

Можно и без переменных — аргументами Spring Boot:
```bash
java -jar app.jar --spring.datasource.url=jdbc:postgresql://localhost:5432/bank_rules
```

## 6. Проверка после запуска

- `GET http://localhost:8081/rule` — список динамических правил
- `GET http://localhost:8081/recommendation/{user_id}` — рекомендации пользователя
- H2 Console: `http://localhost:8081/h2-console`
  (JDBC URL `jdbc:h2:file:./transaction`, пользователь `sa`, пароль пустой)

## 7. Типовые проблемы

| Ошибка | Причина / решение |
|---|---|
| `роль "bank_user" не существует` | не создан пользователь/БД — выполнить п. 2 |
| `Schema-validation: missing table` | Liquibase не применил миграции — проверить подключение к PostgreSQL и логи |
| `Table "TRANSACTIONS" not found` | нет файла базы знаний `transaction.mv.db` рядом с jar — положить файл рядом или задать `APPLICATION_RECOMMENDATIONS_DB_URL` |
| `Port 8081 already in use` | сменить `SERVER_PORT` |
| Приложение стартует, но `/recommendation` отдаёт пусто | в H2 нет данных о пользователе — проверить базу знаний |