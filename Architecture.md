# Архитектура приложения

На этой странице представлены диаграммы, описывающие архитектуру и логику работы сервиса рекомендаций.

## 1. Диаграмма компонентов
На диаграмме показано, как внешние системы и пользователи взаимодействуют с нашими контроллерами, а также как внутренние компоненты общаются с двумя базами данных.

```mermaid
graph TD
    %% Внешние акторы
    User[Пользователь]
    Manager[Менеджер]
    ExtSystem[Внешняя система]
    Telegram[Telegram API]

    %% Внутренние компоненты Spring Boot
    Controller[Controllers]
    Service[Services]
    Engine[DynamicRuleEngine]
    Repo[Repositories]

    %% Внешние базы данных
    DB_H2[(H2 База транзакций)]
    DB_PG[(PostgreSQL База правил)]

    %% Связи
    User -->|GET /recommendation| Controller
    User -->|Команда /recommend| Telegram
    Telegram -->|Webhook/Updates| Controller
    
    Manager -->|CRUD /rule| Controller
    ExtSystem -->|POST /management/clear-caches<br/>GET /management/info| Controller

    Controller --> Service
    Service --> Engine
    Service --> Repo
    
    Engine --> Repo
    Repo -->|JdbcTemplate| DB_H2
    Repo -->|JPA / Hibernate| DB_PG
```

## 2. Диаграмма деятельности (Activity Diagram)
Показывает алгоритм выдачи рекомендаций, включая проверку статических правил и динамических правил из базы данных с учетом флага `negate`.

```mermaid
stateDiagram-v2
    [*] --> ПолучениеID
    ПолучениеID --> ПроверкаСтарыхПравил
    
    state ПроверкаСтарыхПравил {
        [*] --> Правило1
        Правило1 --> Правило2
        Правило2 --> Правило3
        Правило3 --> [*]
    }
    
    ПроверкаСтарыхПравил --> ЗагрузкаДинамическихПравил
    ЗагрузкаДинамическихПравил --> ЦиклПоПравилам
    
    state ЦиклПоПравилам {
        [*] --> ПроверкаЗапросовПравила
        ПроверкаЗапросовПравила --> ПрименениеNegate
        ПрименениеNegate --> ПроверкаВсехУсловий
        ПроверкаВсехУсловий --> ИнкрементСчетчика: Если все true
        ИнкрементСчетчика --> [*]
    }
    
    ЦиклПоПравилам --> ФормированиеОтвета
    ФормированиеОтвета --> [*]
```