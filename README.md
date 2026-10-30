# Oracle Foreign Data Wrapper (oracle_fdw) - Русская документация

**Русская версия** | [English version](../en/)

## Добро пожаловать в Wiki oracle_fdw

Это полное руководство по PostgreSQL Foreign Data Wrapper для доступа к базам данных Oracle.

## Содержание

### Начало работы
- [Начало работы](Getting%20Started.md) - Инструкция по установке и базовой настройке
- [Обзор проекта](Project%20Overview.md) - Введение в форк и его особенности

### Основные концепции
- [Основные концепции](Core%20Concepts/Core%20Concepts.md) - Фундамент архитектуры
  - [Управление соединениями и кеширование сессий](Core%20Concepts/Connection%20Management%20and%20Session%20Caching.md)
  - [Отображение и конвертация типов данных](Core%20Concepts/Data%20Type%20Mapping%20and%20Conversion.md)
  - [Безопасность и аутентификация](Core%20Concepts/Security%20and%20Authentication.md)
  - [Модель транзакций и уровни изоляции](Core%20Concepts/Transaction%20Model%20and%20Isolation%20Levels.md)
  [Архитектура FDW и интерфейсы callback-интеграции](Core%20Concepts/FDW%20Architecture%20and%20Callback%20Interfaces.md)

### Справочник API
- [Справочник API](API%20Reference/API%20Reference.md) - Полная справка функций
  - [Динамические функции запросов](API%20Reference/Dynamic%20Query%20Functions.md) - oracle_query, oracle_scalar
  - [Функции вызова PL_SQL](API%20Reference/PL_SQL%20Call%20Functions.md) - oracle_call, oracle_exec
  - [GIS-функции и работа с пространственными данными](API%20Reference/GIS%20Spatial%20Functions.md) - поддержка SDO_GEOMETRY/PostGIS
  - [Команды SQL DDL](API%20Reference/SQL%20DDL%20Commands.md)
  - [Вспомогательные функции](API%20Reference/Utility%20Functions.md)

### Справочник конфигурации
- [Справочник конфигурации](Configuration%20Reference/Configuration%20Reference.md) - Обзор настроек
  - [Параметры на уровне столбцов](Configuration%20Reference/Column-Level%20Options.md)
  - [Параметры внешнего сервера](Configuration%20Reference/Foreign%20Server%20Options.md)
  - [Параметры внешней таблицы](Configuration%20Reference/Foreign%20Table%20Options.md)
  - [Параметры сопоставления пользователей](Configuration%20Reference/User%20Mapping%20Options.md)
  - [Рекомендации по оптимизации производительности](Configuration%20Reference/Performance%20Tuning%20Guidelines.md)

### Разработка и эксплуатация
- [Руководство разработчика](Development%20Guide/Development%20Guide.md) - Сборка и внесение вкладов
  - [Настройка сборки и окружения](Development%20Guide/Build%20Setup%20and%20Environment.md)
  - [Стандарты кодирования и соглашения](Development%20Guide/Coding%20Standards%20and%20Conventions.md)
- [Тестирование и обеспечение качества](Testing%20and%20Quality%20Assurance/Testing%20and%20Quality%20Assurance.md)
- [Обновление и обслуживание](Upgrade%20and%20Maintenance/Upgrade%20and%20Maintenance.md)
- [Руководство по миграции](Migration%20Guide/Migration%20Guide.md)

### Дополнительные темы
- [Поддержка GIS и пространственных данных](GIS%20and%20Spatial%20Support.md) - Интеграция Oracle SDO_GEOMETRY и PostGIS
- [Операции с внешними таблицами](Foreign%20Table%20Operations/Foreign%20Table%20Operations.md)
- [Функции динамических запросов](Dynamic%20Query%20Functions/Dynamic%20Query%20Functions.md)
- [Функции вызова PL/SQL](PL_SQL%20Call%20Functions/PL_SQL%20Call%20Functions.md)

## О этом форке

Этот репозиторий является форком проекта [laurenz/oracle_fdw](https://github.com/laurenz/oracle_fdw), созданным для миграции кода Oracle, использующего database links и вызовы удалённых PL/SQL функций и пакетов в PostgreSQL. В отличие от оригинала, он предоставляет дополнительные функции (`oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`) для выполнения запросов и вызова удалённых PL/SQL процедур из PostgreSQL.

## Лицензия

Код основан на оригинальном проекте oracle_fdw и следует тем же условиям лицензии.

---

*Сгенерировано Qoder Knowledge Center 2026-10-30*
