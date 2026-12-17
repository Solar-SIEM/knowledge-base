# SQL Server — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описаны настройки аудита событий Microsoft SQL для сбора и анализа событий в Solar SIEM.

Microsoft SQL Server — это реляционная система управления базами данных, разработанная компанией Microsoft. Она широко используется в корпоративной среде благодаря своей надёжности, масштабируемости и богатому набору функций.

## Требования для подключения Microsoft SQL к Solar SIEM

Для сбора событий из Microsoft SQL необходимо выполнить:

1. Создать локальную УЗ для доступа к log-файлу;

1. Подготовить Microsoft SQL сервер для отправки логов;

1. Настроить межсетевое взаимодействие между SIEM и источником событий Microsoft SQL.

## Настройка источника

### Общая информация по источнику

В SQL существуют группы аудита, применимые:

1. Только на уроне БД (аудиты SELECT, INCERT, UPDATE, DELETE, EXECUTE, REFERENCES, RECEIVE);

1. Только на уровне сервера;

1. Как на уровне БД так и на уровне сервера. Все группы аудита, которые могут использоваться на разных уровнях, в данной инструкции помечены зеленым.

Группы аудита, используемые только на уровне БД, в параметрах содержат конкретный объект, на который применяются (вся БД, схема, таблица, хранимая процедура и т. д.), а также конкретного пользователя или роль, на которую проводится аудит (примеры ниже в описании процедуры настройки аудита).

Необходимость использования групп аудита на уровне БД или сервера обусловлена загруженностью сервера, а также фильтрацией событий, не представляющих ценности. Т.е. если, например, на критичной БД активирован аудит изменения параметров объектов БД, то события будут регистрироваться только по указанной БД. При использовании данного аудита на уровне сервера будут регистрироваться события со всех БД, находящихся на сервере, как с критичных, так и не критичных (если таковые имеются).

Создание аудита делится на 3 этапа:

1. Создание аудита сервера;

1. Создание спецификации аудита сервера;

1. Создание спецификации аудита БД.

Создание аудита сервера (CREATE SERVER AUDIT)

Указываются параметры аудита, в частности, куда писать события (внешний файл, журнал безопасности, журнал приложений), что делать в случае, если произошла ошибка (обрабатывать заново, пропустить, завершить работу) и прочие. При создании аудита сервера есть возможность установить фильтр (where), который позволит оптимизировать работу аудита. В SQL 2014 фильтр не может быть более 3000 байт. На остальных версиях необходима проверка. При превышении данного порога будет зафиксирована ошибка «failed to parse an event predicate» при включении аудита сервера, примеры фильтров далее.

```
https://support.microsoft.com/en-us/help/2897633
```

Создание спецификации аудита сервера (CREATE SERVER AUDIT SPECIFICATION)

Одна на весь инстанс SQL-сервера. Указываются группы аудита, которые будут активированы на уровне сервера, т.е. для всех объектов, на которые данная группа аудита применима, а также специфичные группы аудита, применимые только на уровне сервера.

Создание спецификации аудита БД (CREATE DATABASE AUDIT SPECIFICATION)

Данная спецификация для каждой БД своя. В ней указываются группы аудита, применимые только на уровне БД, а также группы аудита, которые будут применяться не ко всем БД на сервере, а к конкретной, в рамках которой происходит объявление спецификации.

В SQL предусмотрена возможность комбинировать спецификации аудита БД и сервера с аудитом сервера. Так, например, группа аудита SCHEMA_OBJECT_ACCESS_GROUP генерирует большое количество событий для спецификации аудита, в которой она используется, рекомендуется создавать отдельный аудит сервера с фильтрами. Так же можно зафильтровать события, регистрируемые другими группами аудита (см. Таблицу 1 «События и группы аудита, которые заносят их в журнал»).

| ID | Событие | Группа аудита | Фильтр |
| --- | --- | --- | --- |
| 1 | Определение версии SQL Server'a | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_msver%') |
| 2 | Проверка ведения аудита | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%dm_server_audit_status%' OR [object_name] like '%server_audit_specifications%' OR [object_name] like '%server_audit_specification_details%') |
| 3 | Отключение аудита | AUDIT_CHANGE_GROUP | Фильтр не нужен |
| 4 | Отключение спецификации аудита | AUDIT_CHANGE_GROUP | Фильтр не нужен |
| 5 | Изменение аудита | AUDIT_CHANGE_GROUP | Фильтр не нужен |
| 6 | Изменение спецификации аудита | AUDIT_CHANGE_GROUP | Фильтр не нужен |
| 7 | Чтение паролей (хэшей) из таблицы | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%select%' AND [statement] like '%pass%') |
| 8 | Неудачная попытка входа | FAILED_LOGIN_GROUP | Фильтр не нужен |
| 9 | Включение параметра xp_cmdshell | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sp_configure%xp_cmdshell%1%') |
| 10 | Включение параметра Ole Automation Procedures | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sp_configure%Ole Automation Procedures%1%') |
| 11 | Включение параметра Ad Hoc Distributed Queries | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sp_configure%Ad Hoc Distributed Queries%1%') |
| 12 | Включение свойства trustworthy | DATABASE_CHANGE_GROUP | ([statement] like '%SET%TRUSTWORTHY%ON%') |
| 13 | Включение параметра Cross DB Ownership Chaining | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sp_configure%Cross DB Ownership Chaining%1%') |
| 14 | Включение параметра Database Mail XPs | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sp_configure%Database Mail XPs%1%') |
| 15 | Включение параметра Scan For Startup Procs | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sp_configure%scan for startup procs%1%') |
| 16 | Отключение шифрования БД | DATABASE_CHANGE_GROUP | ([statement] like '%set%encryption%off%') |
| 17 | Проверка шифрования БД | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%dm_database_encryption_keys%' OR [object_name] like '%databases%' AND [statement] like '%is_encrypted%') |
| 18 | Выключение параметра CHECK_EXPIRATION | SERVER_PRINCIPAL_CHANGE_GROUP | Фильтр не нужен |
| 19 | Выполнение системной команды через xp_cmdshell | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_cmdshell%') |
| 20 | Выполнение системной команды через sp_oamethod | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%sp_OAMethod%' AND ([statement] like '%@shell%' OR [statement] like '%run%')) |
| 21 | Чтение файла на сервере (Windows) | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%sp_OAMethod%' AND ([statement] like '%opentextfile%' OR [statement] like '%readline%')) |
| 22 | Создание файла на сервере (Windows) | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%sp_OAMethod%' AND ([statement] like '%createtextfile%')) |
| 23 | Получение списка установленных дисков (Windows) | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_fixeddrives%') OR ([object_name] like '%xp_availablemedia%') |
| 24 | Получение списка файлов (Windows) | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_dirtree%') |
| 25 | Получение списка папок (Windows) | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_subdirs%') |
| 26 | Поиск по паттерну | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%sys.tables%' OR [statement] like '%sys.all_views%' OR [statement] like '%sys.all_columns%') |
| 27 | Получение прав администратора | SERVER_ROLE_MEMBER_CHANGE_GROUP<br>DATABASE_ROLE_MEMBER_CHANGE_GROUP | Фильтр не нужен |
| 28 | Создание резервной копии | BACKUP_RESTORE_GROUP | Фильтр не нужен |
| 29 | Выгрузка списка администраторов сервера | SCHEMA_OBJECT_ACCESS_GROUP | ([statement] like '%IS_SRVROLEMEMBER%admin%' OR [statement] like '%syslogins%admin%1%' OR [statement] like '%server_principals%admin%') |
| 30 | Изменение типа аутентификации на сервере на "смешанный" | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_instance_regwrite%' AND [statement] like '%LoginMode%REG_DWORD%2%') |
| 31 | Чтение реестра Windows | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_instance_regread%') |
| 32 | Редактирование реестра Windows | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_instance_regwrite%') |
| 33 | Отправка результата запроса на электронную почту | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%sp_send_dbmail%') |
| 34 | Запуск службы Windows | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_servicecontrol%') |
| 35 | Остановка службы Windows | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_servicecontrol%') |
| 36 | Получение сведений о пользователях и группах Windows. | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_logininfo%') |
| 37 | Получение сведений об основных участниках уровня базы данных | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%sp_helpuser%') |
| 38 | Получение сведений о разрешениях пользователя на сервере | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%fn_my_permissions%') |
| 39 | Создание резервной копии ключа/сертификата шифрования БД | TRANSACTION_GROUP | ([statement] like '%BACKUP%MASTER%KEY%' OR [statement] like '%BACKUP%CERTIFICATE%' OR [statement] like '%BACKUP%SERVICE%MASTER%KEY%') |
| 40 | Получение сведений о всех пользователях с проверкой подлинности SQL Server (Логины, парольные настройки и хэши паролей) | SCHEMA_OBJECT_ACCESS_GROUP* | ([object_name] like '%sql_logins%') |
| 41 | Получение сведений о работе службы Windows | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%xp_servicecontrol%') |
| 42 | Просмотр системных таблиц с информацией о расположении бэкапов | SCHEMA_OBJECT_ACCESS_GROUP | ([object_name] like '%backupmediafamily%') |
| «События и группы аудита, которые заносят их в журнал» |  |  |  |

Примечание: Группа аудита TRANSACTION_GROUP доступна в SQL Server 2016 и старше

Типы групп аудита.

- Аутентификация.

Для включения логирования успешных и неуспешных событий аутентификации необходимо в настройках сервера (панель Object Explorer -> в контекстном меню Properties -> в окне Server Properties в панели Select a page выбрать узел Security) включить Both failed and successful logins на странице Security.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/d17c90628d.png)

Окно «Server Properties» в Microsoft SQL Server

Неуспешные попытки аутентификации регистрируются в журнале Windows при включении указанного выше параметра. В случае необходимости, для логирования данных событий с помощью группы аудита, нужно включить аудит FAILED_LOGIN_GROUP на уровне сервера. События успешной аутентификации записываются автоматически только при входе под локальными УЗ SQL сервера. Для логирования события аутентификаций под Windows необходимо включить группу аудита SUCCESSFUL_LOGIN_GROUP, применимую только на уровне сервера, или SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP, применимую только на уровне БД. Но, при такой конфигурации, события, вызванные аутентификацией под локальными УЗ SQL-сервера будут дублироваться – одно события от группы аудита, второе, созданное стандартно. Так же, при включении данных групп аудита, будут регистрироваться события аутентификации под системным УЗ SQL сервера.

1. Управление пользователями, ролями, группами, привилегиями.

- Управление добавлением/удалением пользователей и ролей:

- SERVER_PRINCIPAL_CHANGE_GROUP – добавление/удаление пользователей сервера;

- DATABASE_PRINCIPAL_CHANGE_GROUP – добавление/удаление пользователей БД.

- Для аудита изменений прав доступа:

- SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP – изменение прав доступа на объекты схемы;

- DATABASE_OBJECT_PERMISSION_CHANGE_GROUP – изменение прав доступа на объекты базы данных;

- DATABASE_PERMISSION_CHANGE_GROUP – изменение прав доступа на базу данных;

- SERVER_OBJECT_PERMISSION_CHANGE_GROUP – изменение прав доступа на объекты сервера;

- SERVER_PERMISSION_CHANGE_GROUP – изменение прав доступа на сервер.

- Для аудита изменения владельца объектов:

- DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP – изменение владельца объекта БД;

- DATABASE_OWNERSHIP_CHANGE_GROUP – изменение владельца БД;

- SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP – изменение владельца объекта схемы;

- SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP – изменение владельца объекта сервера.

- Удаление пользователя из роли:

- SERVER_ROLE_MEMBER_CHANGE_GROUP – удаление пользователя из роли сервера;

- DATABASE_ROLE_MEMBER_CHANGE_GROUP – удаление пользователя из роли БД.

1. Изменение конфигураций.

- AUDIT_CHANGE_GROUP – изменение установленных параметров аудита сервера, спецификаций аудита сервера или БД;

- APPLICATION_ROLE_CHANGE_PASSWORD_GROUP – при изменение любой роли в application group;

- LOGIN_CHANGE_PASSWORD_GROUP - Изменение паролей УЗ SQL-сервера;

- USER_CHANGE_PASSWORD_GROUP – Изменение пароя пользователя автономной БД;

- DATABASE_OBJECT_CHANGE_GROUP - Изменение параметров объекта БД;

- DATABASE_CHANGE_GROUP - Изменение параметров БД;

- SCHEMA_OBJECT_CHANGE_GROUP - Изменение объекта схемы;

- SERVER_OBJECT_CHANGE_GROUP - Изменение параметров объекта сервера;

- SERVER_STATE_CHANGE_GROUP – изменение состояния сервера (включен/выключен/пауза).

1. Выполнение действий от имени другого пользователя.

- DATABASE_PRINCIPAL_IMPERSONATION_GROUP - от имени другого пользователя в БД;

- SERVER_PRINCIPAL_IMPERSONATION_GROUP – от имени другого пользователя сервера.

В объекты схемы (SCHEMA_OBJECT) входят кластеры, ссылки на базу данных, пакеты, хранимые процедуры, таблицы и т. д.;

```
https://www.sqlservertutorial.net/sql-server-basics/sql-server-create-schema/
```

В объекты БД (DATABASE_OBJECT) входят схемы, сертификаты, ключи

```
https://docs.microsoft.com/ru-ru/sql/relational-databases/databases/databases?view=sql-server-ver15
```

Что входит в объекты сервера не один источник не дает достоверного ответа, но исходя из названия, это ключи, креды, возможно объекты в Server Objects.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/c3b098b34a.png)

Объекты в Server Objects

В каждом отдельном случае настройки аудита баз данных необходимо анализировать критичность и количество объектов БД, технические возможности сервера, схему разграничения доступа к базам данных для пользователей и ролей.

Рекомендуемые спецификации аудита на уровне сервера:

- APPLICATION_ROLE_CHANGE_PASSWORD_GROUP.

- AUDIT_CHANGE_GROUP.

- DATABASE_CHANGE_GROUP.

- DATABASE_OBJECT_CHANGE_GROUP.

- DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP.

- DATABASE_OBJECT_PERMISSION_CHANGE_GROUP.

- DATABASE_OWNERSHIP_CHANGE_GROUP.

- DATABASE_PERMISSION_CHANGE_GROUP.

- DATABASE_PRINCIPAL_CHANGE_GROUP.

- DATABASE_PRINCIPAL_IMPERSONATION_GROUP.

- DATABASE_ROLE_MEMBER_CHANGE_GROUP.

- LOGIN_CHANGE_PASSWORD_GROUP.

- SCHEMA_OBJECT_CHANGE_GROUP.

- SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP.

- SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP.

- SERVER_OBJECT_CHANGE_GROUP.

- SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP.

- SERVER_OBJECT_PERMISSION_CHANGE_GROUP.

- SERVER_PERMISSION_CHANGE_GROUP.

- SERVER_PRINCIPAL_CHANGE_GROUP.

- SERVER_PRINCIPAL_IMPERSONATION_GROUP.

- SERVER_ROLE_MEMBER_CHANGE_GROUP.

- USER_CHANGE_PASSWORD_GROUP.

Данный аудит на уровне сервера и любой БД на сервере СУБД включает логирование следующих событий:

- изменение пароля групп в Application Roles.

- изменение параметров аудита.

- изменение параметров пользователей.

- выполнение процедур от имени другого пользователя.

- добавление и удаление ролей.

- изменение паролей пользователей.

На уровне БД, объектов БД (схема, ключи, сертификаты), схемы (таблицы, хранимые процедуры), сервера:

- изменение параметров объекта.

- изменение владельца объекта.

- изменение разрешений на объекты.

На уровне БД настроить группы аудита SELECT, INCERT, UPDATE, DELETE, EXECUTE, REFERENCES, RECEIVE по событиям с критичными БД для конкретных пользователей и ролей (если необходимо «для всех», то выбрать роль PUBLIC).

### Подключение Microsoft SQL

#### Проверка и выдача полномочий

1. Запустить Microsoft SQL Management Studio и подключиться к экземпляру СУБД.

1. Зайти в <Экземпляр БД> - Security-Logins.

1. Выбрать учетную запись, под которой будет производиться настройка аудита.

1. В контекстном меню выбрать «Properties». Если на вкладке Server Roles для учетной записи предоставлены права sysadmin, то дополнительных действий по предоставлению полномочий не требуется; иначе, необходимо добавить пользователя в данную роль, либо выполнить действия описанные в п. 5 данной инструкции.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b01e4fb9c7.png)

Вкладка «Server Roles»

1. На вкладке Securables выбрать чекбокс ALTER ANY SERVER AUDIT или CONTROL SERVER в графе GRANT.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/11a4a6a981.png)

Вкладка «Securables»

1. Для создания аудита на уровне базы (далее – БД) данных необходимо предоставить привилегии ALTER ANY DATABASE AUDIT или ALTER или CONTROL на конкретную БД. Для этого необходимо:

- Зайти в <Экземпляр сервера> - <Экземпляр БД>.

- На экземпляре БД в контекстном меню выбрать «Properties».

- Перейти во вкладку «Permissions».

- Выбрать чекбокс SERVER в графе GRANT:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/d7bd7a8a16.png)

Вкладка «Permissions»

### Настройка аудита

#### Настройка аудита через T-SQL

1. В Object Explorer выбрать экземпляр Сервера и в контекстном меню выбрать New Query.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6e7843e6e8.png)

Контекстное меню экземпляра Сервера

1. Необходимо сконфигурировать SQL-запрос. Пример запроса с комментариями по каждому шагу:

```
--создаем аудит сервера
 Use master
  --создаем аудит сервера для группы аудита SCHEMA_OBJECT_ACCESS_GROUP
CREATE SERVER AUDIT SolarSiemServerAuditForSOAG
 TO APPLICATION_LOG -- События пишем в applicaction log, SECURITY_LOG для записи в журнал безопасности, FILEPATH=<Путь> - для записи в отдельный файл
    WITH ( QUEUE_DELAY = 1000,  ON_FAILURE = CONTINUE)
	--фильтр (пример).
	/*
	В SQL 2014 фильтр не может быть более 3000 байт. В остальных версиях необходима проверка.
	При превышении данного порога будет зафиксирована ошибка «failed to parse an event predicate» при включении аудита сервера.
	https://support.microsoft.com/en-us/help/2897633
	*/
	WHERE (object_name like '%xp_msver%') OR
(object_name like '%dm_server_audit_status%' OR object_name like '%serv-er_audit_specifications%' OR object_name like '%server_audit_specification_details%') OR
(statement like '%select%' AND statement like '%pass%')OR
(statement like '%sp_configure%xp_cmdshell%1%') OR
(statement like '%sp_configure%Ole Automation Procedures%1%') OR
(statement like '%sp_configure%Ad Hoc Distributed Queries%1%') OR
(statement like '%sp_configure%Cross DB Ownership Chaining%1%') OR
(statement like '%sp_configure%Database Mail XPs%1%') OR
(statement like '%sp_configure%scan for startup procs%1%') OR
(object_name like '%dm_database_encryption_keys%' OR object_name like '%databases%' AND statement like '%is_encrypted%') OR
(object_name like '%xp_cmdshell%') OR
(object_name like '%sp_OAMethod%' AND (statement like '%@shell%' OR statement like '%run%')) OR
(object_name like '%sp_OAMethod%' AND (statement like '%opentextfile%' OR statement like '%readline%')) OR
(object_name like '%sp_OAMethod%' AND (statement like '%createtextfile%')) OR
(object_name like '%xp_fixeddrives%') OR (object_name like '%xp_availablemedia%') OR
(object_name like '%xp_dirtree%') OR
(object_name like '%xp_subdirs%') OR
(statement like '%sys.tables%' OR statement like '%sys.all_views%' OR statement like '%sys.all_columns%');
 GO
--Создаем спецификацию аудита сервера для группы аудита SCHEMA_OBJECT_ACCESS_GROUP.
--Если нужно настроить для конкретной БД необходимо создать спецификацию для БД. Пример ниже, группа аудита таже.
CREATE SERVER AUDIT SPECIFICATION [SolarSiemServerAuditSpecificationForSOAG] FOR SERVER AUDIT [SolarSiemServerAuditForSOAG]
ALTER SERVER AUDIT SPECIFICATION [SolarSiemServerAuditSpecificationForSOAG] ADD (SCHEMA_OBJECT_ACCESS_GROUP); --Логирует доступ ко всему что касается схемы, все селекты ко всем записям. При использовании с аудитом SELECT записи не дублируются
-- Включаем аудит сервера и спецификацию аудита сервера
ALTER SERVER AUDIT [SolarSiemServerAuditForSOAG] WITH (STATE = ON); --на эту строку будет выдана ошибка при превышении размера WHERE
ALTER SERVER AUDIT SPECIFICATION [SolarSiemServerAuditSpecificationForSOAG] WITH (STATE = ON);
--Теперь создаем аудит сервера для остальных групп аудита
 CREATE SERVER AUDIT SolarSiemServerAudit
    TO APPLICATION_LOG -- События пишем в applicaction log, SECURITY_LOG для записи в журнал безопасности, FILEPATH=<Путь> - для записи в отдельный файл
    WITH ( QUEUE_DELAY = 1000,  ON_FAILURE = CONTINUE)
GO
/*
!!!!Ниже представлена настройка аудита БД.
Группы аудита SELECT, INCERT, UPDATE, DELETE, EXECUTE, REFERENCES и RECEIVE настраиваются для конкретного объекта БД (БД, таблицы, схемы) и для конкретного пользователя или роли.
С помощь этих групп логируются события, соответствующие одноименным действиям языка T-SQL.
*/
Use rdsdb --Подключаемая БД.
CREATE DATABASE AUDIT SPECIFICATION SolarSiemBDAudit --Аудит для БД. Ниже написаны группы аудита, события из которых мы хотим логировать.
FOR SERVER AUDIT SolarSiemServerAudit  -- Для какого аудита сервера этот аудит БД.
ADD(
SELECT, -- Когда происходит запрос данных через select
INSERT, -- Добавление строк с таблицу БД
UPDATE, -- изменение данных в строке таблицы
DELETE, -- удаление данных в строке таблицы
EXECUTE, -- Выполение хранимой процедуры, T-SQL и прочее.
REFERENCES, --использование ссылок на другие объекты
RECEIVE --извлечение элементов из очереди.
 ON DATABASE::rdsdb BY PUBLIC) --на какую БД применить аудит. Можно указать конкретную таблицу внутри БД (ON OBJECT::<Имя БД>.<Имя таблицы>), элемент схемы. Поиск объекта будет производиться в БД, указанной в USE.
  -- Public - роль - по умолчаю в нее входят все пользователи. Можно указать группу, роль или конкретного пользователя как локального так и Windows в [] (например BY [sa]).
  -- !!!Для создания аудита для другой БД нужно поменять имя БД в USE и в ON DATABASE::<Имя БД> (для таблицы - ON OBJECT::<Имя БД>.<Имя таблицы>). Т.е. в USE и в том что после "ON" должна быть одна и таже БД!!!!
/*
Остальные группы аудита настраиваются вцелом для БД, указанной в дерективе USE.
Эти же группы аудита можно настроить на уровне сервера.
При таком использовании будет производиться соответствующий группе аудит всех БД на сервере, а не одной, указанной в USE.
Например, в нашем случае:
при использовании ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (USER_CHANGE_PASSWORD_GROUP) будет производиться аудит смены паролей только для пользователей в БД rdsdb.
при использовании ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAudit ADD (USER_CHANGE_PASSWORD_GROUP) будет производиться аудит смены паролей пользователей на всех БД, существующих на сервере.
Настройка аудита на уровне сервера ниже кода по БД.
*/
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (APPLICATION_ROLE_CHANGE_PASSWORD_GROUP); -- Создается при изменении пароля любой группы в Application Roles.
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (AUDIT_CHANGE_GROUP); -- при изменении параметров аудита.
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (BACKUP_RESTORE_GROUP); -- при резервном копировании или восстановлении БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_CHANGE_GROUP); -- при изменении параметров БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_LOGOUT_GROUP); -- Когда пользователь автономной БД выходит из БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_OBJECT_ACCESS_GROUP); --Доступ ко всем объектам БД. SELECT сюда не входит.
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_OBJECT_CHANGE_GROUP); --Регистрируется при изменении объектов БД, например схемы.
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP); -- Генерируется при смене владельца в объектах БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_OBJECT_PERMISSION_CHANGE_GROUP); -- Генерируется при смене прав доступа к объектам БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_OPERATION_GROUP); -- При регистрации контрольной точки
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_OWNERSHIP_CHANGE_GROUP); -- при смене владельца БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_PERMISSION_CHANGE_GROUP); --Генерируется при смене прав доступа к БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_PRINCIPAL_CHANGE_GROUP);-- создание или удаление пользователей БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_PRINCIPAL_IMPERSONATION_GROUP); --Выполнение процедур от имени другого пользователя БД (при использовании предложения EXECUTE AS)
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DATABASE_ROLE_MEMBER_CHANGE_GROUP); --Добавление/удаление ролей в БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (DBCC_GROUP); --Использование DBCC команд внутри хранимых процедур
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (FAILED_DATABASE_AUTHENTICATION_GROUP);-- неуспешных вход в БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (SCHEMA_OBJECT_CHANGE_GROUP); --при создании, изменении или удалении объекта схемы(например, добавление таблицы)
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP); --Изменение владельца объекта схемы в т.ч. из хранимой процедуры через sp_changeobjectowner
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP); -- При изменении разрешений на объект схемы
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP); -- события успешного входа в БД
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (USER_CHANGE_PASSWORD_GROUP); -- при смене пароля для пользователя
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit ADD (USER_DEFINED_AUDIT_GROUP) --Аудит событий, создаваемых пользователем через функцию sp_audit_write
ALTER DATABASE AUDIT SPECIFICATION SolarSiemBDAudit WITH (STATE = ON) --включаем созданый аудит БД. Обязательная команда.
GO
--!!! Ниже представлена настройка аудита на уровне сервера:
Use master --т.к. дальше настраиваем аудит сервера, а не отдельной БД переходим к master
CREATE SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification FOR SERVER AUDIT SolarSiemServerAudit; --Создаем спецификацию аудита сервера
--Добавляем в спецификацию группы аудита
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (BROKER_LOGIN_GROUP); --Service Broker предоставляют встроенную поддержку для обмена сообщениями и очередей
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (DATABASE_MIRRORING_LOGIN_GROUP); -- Показывает события логинов сессий при зеркалировании БД
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (FAILED_LOGIN_GROUP); --Фиксирует неуспешные попытки аутентификации
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (FULLTEXT_GROUP);--отслеживает успехи и неудачи при подключении между демоном фильтрации полнотекстового фильтра и SQL server
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (LOGIN_CHANGE_PASSWORD_GROUP); --Изменение пароля локальных УЗ сервера SQL
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (LOGOUT_GROUP); -- При выходе пользователя (в т.ч. под системными УЗ)
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP); --изменение владельца объектов сервера
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_OBJECT_PERMISSION_CHANGE_GROUP); --смена разрешений на объектах сервера
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_OPERATION_GROUP); -- Доступ к ресурсам сервера, в т.ч. к настройкам, авторизации
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_PERMISSION_CHANGE_GROUP); -- Изменение разрешений на сервере
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_PRINCIPAL_CHANGE_GROUP); --при создании/модификации/удалении объектов сервера(входы, роли и пр)
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_PRINCIPAL_IMPERSONATION_GROUP); --Выполнение процедур от имени другой УЗ сервера
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_ROLE_MEMBER_CHANGE_GROUP); -- при удалении пользователя из ролей сервера
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SERVER_STATE_CHANGE_GROUP); --При остановке, паузе, запуске сервера
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (SUCCESSFUL_LOGIN_GROUP); --При успешном лгине на сервер
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification ADD (TRACE_CHANGE_GROUP); --Выполнение трассировок в хранимых проедурах
GO
ALTER SERVER AUDIT SPECIFICATION SolarSiemServerAuditSpecification WITH (STATE = ON); --Включаем спецификацию аудита сервера
GO
ALTER SERVER AUDIT SolarSiemServerAudit WITH (STATE = ON); --Включаем созданный аудит сервера
GO
```

В шаблоне группы аудита, доступные как на уровне сервера, так и на уровне БД, сконфигурированы на уровне БД. Краткое описание групп аудита есть в том же файле.

Более подробное описание, а также результаты применения данных групп аудита на тестовом сервере, указаны в 5 главе данной инструкции, в Tаблице 2 «Результаты применения групп аудита на тестовом сервере».

Информацию по параметрам фильтров аудита сервера (указаны в Where) можно найти в Таблице 1 данной инструкции, а также по ссылке:

```
https://docs.microsoft.com/ru-ru/sql/relational-databases/databases/databases?view=sql-server-ver15
```

1. Нажать Execute или F5.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/630daf5e94.png)

Кнопка «Execute»

1. Если выведено информационное сообщение «Command(s) completed successfilly.», то аудит создан и запущен успешно.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/4ffc50143a.png)

Сообщение об успешно запущенном аудите

#### Настройка аудита через GUI SQL Server

Создание аудита сервера

1. Зайти в <Имя сервера> - Security – Audits.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/e7c815707a.png)

Переход к «Audits» в SQL Server

1. В контекстном меню выбрать New Audit.

1. Указать необходимые настройки аудита сервера:

- Действие при ошибке аудита (Продолжить, записать сообщение об ошибке, выключить сервер).

- Необходимый дестинейш для событий (журнал безопасности, журнал приложения, отдельный файл).

- Размер файла.

1. В пункте «Filter» указать фильтр для оптимизации работы аудита (чтобы применить фильтр по нескольким событиям, напишите между ними OR).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ebb4c5fe2d.png)

Пример фильтра для оптимизации работы аудита

1. Включить созданный аудит

Создание спецификации аудита БД

1. Зайти в <Имя сервера> - <имя БД> - Security-Database Audit Specifications.

1. В контекстном меню выбрать New Database Audit Specifications.

1. В строке Аудит выбрать созданный аудит сервера.

1. В строке Audit Action Type выбрать нужную группу аудита, применимую на уровне БД. При использовании групп аудита SELECT, INCERT, UPDATE, DELETE, EXECUTE, REFERENCES, RECEIVE необходимо указывать объект, к которому он будет применен и пользователя/роль. Подсказки в заголовке окна указывают на информацию, которую необходимо указать.

При использовании групп аудита, которые применимы как на уровне БД, так и на уровне сервера достаточно только указания имени группы аудита.

Таким образом необходимо выбрать группы аудита, которые необходимо применить только в рамках БД, в структуре которой этот аудит создается.

1. После выбора всех необходимых групп аудита необходимо нажать OK и включить созданную спецификацию из контекстного меню

Создание спецификации аудита сервера

1. Зайти в <Имя сервера> - Security - Server Audit Specifications.

1. В контекстном меню выбрать New Server Audit Specifications.

1. Указать имя спецификации аудита.

1. Указать аудит сервера.

1. Выберите группы аудита для действий, которые необходимо регистрировать.

1. Нажать OK, включить созданный аудит через контекстное меню.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между коллектором SIEM и источником событий сервером Microsoft SQL необходимо разрешить доступ по портам TCP 135, TCP 49152 – 65535 от коллектора SIEM к источнику событий Microsoft SQL.

- Хост источник: Сервер коллектора SIEM.

- Протокол\порт: TCP 135, TCP 49152 – 65535.

- Целевой хост: Microsoft SQL сервер.

- В виде таблицы:

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP адрес коллектора SIEM | IP адрес Microsoft SQL сервера. | 135(TCP), 49152—65535 (TCP) | Разрешить | Разрешить сетевое взаимодействие от коллектора SIEM  до источника событий Microsoft SQL сервера. |

## Подготовка Solar SIEM

### Сбор из Windows

Выберите журнал Windows, выбранный при настройке SQL Server Audit. Если нужные события уже поступают с этих хостов, проверьте действующий коллектор перед добавлением нового.

- **Локальный сбор.** Установите агент на источник. В коллекторе «Журнал событий Windows» укажите нужные каналы.
- **Через WEF.** Проверьте подписку на сервере WEC. Агент установите на этом сервере и направьте коллектор на журнал `Forwarded Events`.
- **Удалённый сбор.** На промежуточном сервере установите агент удалённого сбора и выберите «Журнал событий Windows (RPC)».

Выполните одно аудируемое действие и сравните идентификатор события, исходный компьютер и время в Windows и Solar SIEM.

### Опрос базы данных

1. Для «SQL Server» определите таблицу или представление аудита в Microsoft SQL Server. Применяйте этот способ только для доступных через SQL записей аудита. Предоставьте учётной записи коллектора доступ на чтение этого объекта.
2. В параметрах коллектора задайте подключение и периодический SQL-запрос. Если подключение и запрос уже описаны в интеграции, выберите «База данных (интеграция)».
3. Для интеграции выберите уникальный возрастающий ключ. Отбирайте строки с ключом больше `{{cursor_last_value}}`, сортируйте по возрастанию и ограничивайте размер порции через `{{batch_size}}`.
4. Добавьте тестовое событие штатным действием в приложении. После двух циклов опроса убедитесь, что запись поступила один раз.

**Документация Heftech**

[Журналы Windows](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/windows/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/) · [Базы данных](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/db/) · [Интеграции](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/integration/)

## Результаты применения групп аудита на тестовом сервере

| Server-Level Audit Action Group | Description | Additional description | Описание | Уровень | Генерируется на (на тестовом серере) | Нагрузка на сервер ( на тестовом сервере) | Процесс sqlservr | флуд в логах (на тестовом сервере) | примечание | Включать в основном аудите | Включать в расширенном аудите |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| APPLICATION_ROLE_CHANGE_PASSWORD_GROUP | This event is raised whenever a password is changed for an application role. | This group tracks both successful and failed attempts to change the password of application roles.<br>Application roles are a database principle used to grant a given application-specific access to the database. Although called roles they have no members; they're really closer to a type of user. To track other changes to application roles such as creation and deletion see DATABASE_PRINCIPAL_CHANGE_GROUP.<br>If you enable this group on a given database you will audit password change attempts on all application roles on just that database; if you enable this group at the server level you'll track password change attempts on all application roles in all databases on the server. | Создается при изменении пароля любой группы в Application Roles. | Сервер и БД | Изменение пароля для роли приложения в Databases - <Database name>-Security-Roles-Application Roles | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям | Походие события генерируюстя и без включения этого аудита | да | - |
| AUDIT_CHANGE_GROUP | This event is raised whenever any audit is created, modified or deleted. This event is raised whenever any audit specification is created, modified, or deleted. Any change to an audit is audited in that audit. | This important group allows you to track changes to audit and audit specification objects which have an impact of course on the audit trail within SQL Server. This group also tracks audit failures and audit session changes. If any auditing is enabled at all on a given server it follows then that this group should certainly be enabled in the server audit specification so that audit trail integrity can be insured.<br>If you enable this group at the server level, you will track changes to both audit objects and server audit specifications. It will also track changes to all database audit specifications.<br>If you enable this group in a database it will track changes to database audit specifications within that database. | Создается при изменении аудита | Сервер и БД | Изменение настроек аудита в Security-Audits и  Security-Server Audits Specificarions | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| BACKUP_RESTORE_GROUP | This event is raised whenever a backup or restore command is issued. Equivalent to the Audit Backup/Restore Event Class. | This group tracks the backup and restore of databases and transaction logs. This group is important to enable so that you have an audit trail of database backups which could be used to steal entire copies of a confidential database. And of course an inappropriate restore of a database could have disastrous effects.<br>If you enable this group on the server it will track backup and restore operations on all database and send transaction logs. To only track such operations on one database enable this group in a database audit specification on that database. | при резервном копировании или восстановлении | Сервер и БД | На Back Up и Restore БД(БД-Task-Back UP/Restore) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям | События бэкапа и восстановления записываются в логи и без данного аудита | нет | нет |
| BROKER_LOGIN_GROUP | This event is raised to report audit messages related to Service Broker transport security. | This group tracks login sessions associated with transport security connections between service broker end points.<br>This action group is server level only. | Service Broker предоставляют встроенную поддержку для обмена сообщениями и очередей в Компонент SQL Server Database Engine и управляемом экземпляре Базы данных SQL Azure. Это облегчает разработчикам создание сложных, надежных распределенных приложений, использующих компоненты Компонент Database Engine для связи между разнородными базами данных. | сервер | Не удалось воспроизвести данное событие на тетсовом сервере | не поменялась | не поменялся | событий нет | Исходя из описания собятия генерируюся при синхронизации с SQL Azure и разработке БД | нет | нет |
| DATABASE_CHANGE_GROUP | This event is raised when a database is created, altered, or dropped. This event is raised whenever any database is created, altered or dropped. | This action group tracks the creation, modification, and deletion of databases themselves. (This applies to the modification of attributes on the database itself, not objects within the database such as tables.) If you enable this group in a server audit specification, that will track the creation deletion, or modification of attributes on all databases in the instance. If you enable this group in one database, you'll only be able to track the modification and deletion of that database itself. |  | Сервер и БД | Генеририруется событие при зменении параметров БД | не поменялась | не поменялся | Если есть событие, которое пишется независимо от аудита(создание БД, изменеие параметров), то события двоятся(одно стандартное, одня от аудита) | Регистрируется при создании(ID 33205, action_id:CR), удалении(ID 33205, action_id:DR) или модификации(ID 33205, action_id:AL)  БД. При создании БД автоматически генерятся события независимо от аудита (получается что двоятся с событиями аудита), при удалении не генерятся, при модификации в зависимости от модификации(при включении Broker событие ID 5084 зарегистрировалось вместе с  ID 33205, action_id:AL). | да | - |
| DATABASE_MIRRORING_LOGIN_GROUP | This event is raised to report audit messages related to database mirroring transport security. | This group tracks login sessions associated with transport security connections between database mirroring end points.<br>This action group is server level only. | События о безопасности зеркального отражения БД. Показывает события логинов сессий при зеркалирвоании БД |  | Не удалось воспроизвести данное событие на тетсовом сервере | не поменялась | не поменялся | событий не зарегистрировано | Необходимо проверить нагрузку на сервер и логи на зеркалируемых базах и сделать вывод о применимости |  |  |
| DATABASE_OBJECT_ACCESS_GROUP | This event is raised whenever database objects such as message type, assembly, contract are accessed.<br>This event is raised for any access to any database. | We are unclear as to exactly what this action group audits. Microsoft documentation states "This event is raised whenever database objects such as message type, assembly, contract are accessed. This event is raised for any access to any database. Note this could potentially lead to large audit records."<br>At this time we recommend NOT enabling this group. | Доступ ко всем объектам БД. Генерируется много событий при открытии любой таблицы, выполнении любого запроса | Сервер и БД | Доступ к любому объекту БД | не поменялась | Вырос объем потребляемой памяти | доступ к любому объекту БД | Необходимо проверить нагрузку на боевых ерверах, но сокрее всего будет много флуда | нет | нет |
| DATABASE_OBJECT_CHANGE_GROUP | This event is raised when a CREATE, ALTER, or DROP statement is executed on database objects, such as schemas. This event is raised whenever any database object is created, altered or dropped. | This group tracks creation, changes and deletions of database objects including certificates, database master keys, database encryption keys, symmetric and asymmetric keys, assemblies and schemas.<br>If you enable this group in a database audit specification, it will track changes to database objects within that database only. If you enable this group in a server audit specification, it will track changes to database objects in all databases within that SQL Server instance. | Регистрируется при изменении объектов БД, например схемы. | Сервер и БД | Изменение объекта БД | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP | This event is raised when a change of owner for objects within database scope. This event is raised for any object ownership change in any database on the server. | This group tracks changes of ownership on database objects including certificates, symmetric and asymmetric keys, assemblies and schemas.<br>This is an important audit action group because ownership changes are significant to the security of the system.<br>If you enable this group in a database audit specification, it will track ownership changes on database objects within that database only. If you enable this group in a server audit specification, it will track ownership changes on database objects in all databases within that SQL Server instance. | При изменении владельца объекта БД, сертификатов, ключей и схемы | Сервер и БД | Изменение владельца объекта БД (БД-Security-schemas-<object>-Properties-General-Schema owner) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_OBJECT_PERMISSION_CHANGE_GROUP | This event is raised when a GRANT, REVOKE, or DENY has been issued for database objects, such as assemblies and schemas. This event is raised for any object permission change for any database on the server. | This group tracks attempts to grant, deny or revoke permissions on database objects including certificates, database master keys, database encryption keys, symmetric and asymmetric keys, assemblies and schemas.<br>This is an important audit action group because permission changes are critical to the security of the server and the information on it.<br>If you enable this group in a database audit specification, it will track permission changes to database objects within that database only. If you enable this group in a server audit specification, it will track permission changes to database objects in all databases within that SQL Server instance. | Изменения разрешений на объект БД | Сервер и БД | Изменение разрешений объекта БД (БД-Security-schemas-<object>-Properties-Permissions) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_OPERATION_GROUP | This event is raised when operations in a database, such as checkpoint or subscribe query notification, occur. This event is raised on any database operation on any database. | This group tracks the execution of certain database operations involving database impersonation, checkpoints and the use of SHOWPLAN. |  | Сервер и БД | Создание контрольной точки |  |  |  |  | нет | - |
| DATABASE_OWNERSHIP_CHANGE_GROUP | This event is raised when you use the ALTER AUTHORIZATION statement to change the owner of a database, and the permissions that are required to do that are checked. This event is raised for any database ownership change on any database on the server. | This group tracks ownership changes on the actual database. If you enable this group in a server audit specification that will track ownership changes on all databases within that SQL Server instance. If you enable this group in a database audit specification it will track ownership changes to that database only.<br>Since ownership is important to the database and information with it, this is an important group to audit. | При изменении владельца БД | Сервер и БД | Смена владельца БД (БД-Properties-Files-Owner) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_PERMISSION_CHANGE_GROUP | This event is raised whenever a GRANT, REVOKE, or DENY is issued for a statement permission by any principal in SQL Server (This applies to database-only events, such as granting permissions on a database).<br>This event is raised for any database permission change (GDR) for any database in the server. | This group tracks permission changes on a database itself as opposed to permission changes on objects within that database. If you enable this group in a server audit specification, it will track permission changes on all databases within that SQL Server instance. If you enable this group in a database audit specification, it will only check permission changes on that particular database. | При изменении разрешений в БД | Сервер и БД | Смена разрешений БД (БД-Properties-Permission) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_PRINCIPAL_CHANGE_GROUP | This event is raised when principals, such as users, are created, altered, or dropped from a database.<br>This event is raised whenever a database role is added to or removed by using the sp_addrole, sp_droprole stored procedures. This event is raised whenever any database principals are created, altered, or dropped from any database. | This group tracks the creation, modification or deletion of database principles which include database users, database roles and application roles.<br>If you enable this group in a server audit specification, it will track changes to principles in all databases within that SQL Server instance. If you enable this group inside a database audit specification, it will only track changes to principles within that particular database. | создание или удаление пользователей БД | Сервер и БД | (БД-Security-Users) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_PRINCIPAL_IMPERSONATION_GROUP | This event is raised when there is an impersonation operation in the database scope such as EXECUTE AS <principal> or SETPRINCIPAL. This event is raised for impersonations done in any database. | This group tracks impersonation operations within a database such as EXECUTE AS <principal> or SETPRINCIPAL. It does not track impersonation at the server level; for those events see SERVER_PRINCIPAL_IMPERSONATION_GROUP. | Выполнение процедур от имени другого пользователя БД ( при использовании предложения EXECUTE AS) | Сервер и БД | Если в хранимых процедурах (БД-Programmability- сценарий EXECUTE AS) используется выполнение действия от имени другой УЗ) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DATABASE_ROLE_MEMBER_CHANGE_GROUP | This event is raised whenever a login is added to or removed from a database role. This event class is raised for the sp_addrolemember, sp_changegroup, and sp_droprolemember stored procedures. This event is raised on any Database role member change in any database. | This group tracks membership additions and removals on database roles.<br>If you enable this group in a server audit specification, that will track all new and remove members and database roles in all databases throughout the entire SQL Server instance. If you enable this group in a database audit specification, it will only track membership changes on database roles within that particular database. | Добавление/удаление ролей в БД | Сервер и БД | БД-Security-Roles | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| DBCC_GROUP | This event is raised whenever a principal issues any DBCC command. | This tracks the execution of database console commands (DBCC). If enabled within a server audit specification, it will track all DBCC commands across the entire SQL Server instance. If you enable this group in a database audit specification, it will only track DBCC commands executed within that database. | Использование BDCC команд внетри хранимых процедур | Сервер и БД | Если в хранимых процедурах (БД-Programmability) используются DBCC команды | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям | Есть команда, которая копирует БД, что может использоваться для компроментации, очищает таблицу и т.д. но DBCC команды использутся довольно часто, так что возможен флуд | нет | да |
| FAILED_LOGIN_GROUP | Indicates that a principal tried to log on to SQL Server and failed. Events in this class are raised by new connections or by connections that are reused from a connection pool. | This group allows you to track logon attempts to the server that fail. To track successful logon attempts see SUCCESSFUL_LOGIN_GROUP.<br>This is a server level audit action group only. It is not available in database audit specifications. Неудачные логины пишутся в журнал Application и без включения данной опции. |  | Сервер |  |  |  |  | неуспешные попытки логина записываются и без ключения этого аудита |  |  |
| FULLTEXT_GROUP | Indicates a fulltext event occurred. | This group tracks when there is a named pipe connection between the SQL Full-text Filter Daemon Launcher/Filter Daemon and the instance of SQL Server. Events in this group are fired by success or failure of new connections. | отслеживает успехи и неудачи при подключении между демоном фильтрации полнотекстового фильтра и SQL server | Сервер | на тестовом сервере отсутствует SQL Full-text Filter Daemon Launcher | - | - | - | - | - | - |
| LOGIN_CHANGE_PASSWORD_GROUP | This event is raised whenever a login password is changed by way of ALTER LOGIN statement or sp_password stored procedure. | This group tracks password changes and password resets of SQL Server logins. This group does not track password changes for Windows or Active Directory user accounts.<br>This is a server level audit action group only it cannot be included in database specifications. | Изменение пароля локальных УЗ | Сервер | Security-Logins-<УЗ>-Properties-General | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| LOGOUT_GROUP | Indicates that a principal has logged out of SQL Server. Events in this class are raised by new connections or by connections that are reused from a connection pool. | This group tracks whenever a user logs out from SQL Server. This group is a server level audit action group; it is not available in database audit specifications. Прикладные сервисы работают под учетной записью sa, и в связи с этим генерируется огромное количество событий успешных логинов под этой учетной записью. | Выход лозователя | Сервер | При выходе из БД, Management studio и пр | не поменялась | не поменялся | Много(5-10 в минуту) событий логаута | На боевых серверах событий будет еще больше, но события могут помочь в расследовании инцидентов - можно определить окончание вредоносной активности. Необходимо тестировать на конкретном сервере | нет | да |
| SCHEMA_OBJECT_ACCESS_GROUP | This event is raised whenever an object permission has been used in the schema. | This group tracks whenever permissions are checked on a schema objects such as a table, view or stored procedure. This group could consequently generate large amounts of the events. Аудит всех действий с объектами схемы (select, insert, delete и т.д.) генерирует огромное количество событий. | Логирует доступ ко всему что касается схемы, все селекты ко всем записям | Сервер и БД |  | увеличивается при select | увеличивается при select | много событий. Очень много | События нужные при расследованиях, но сильно флудят | нет | нет |
| SCHEMA_OBJECT_CHANGE_GROUP | This event is raised when a CREATE, ALTER, or DROP operation is performed on a schema.<br>This event is raised on schema objects.<br>This event is raised whenever any schema of any database changes. | This group tracks whenever create, alter or drop is executed on a schema object such as a table, view or stored procedure.<br>If you enable this group in a server audit specification, it will track changes to schema objects in all of the databases of this instance of SQL Server. If you enable the group in a database audit specification, it will track changes to schema objects within that database only. | при создании, изменении или удалении объекта схемы(например, добавление таблицы) | Сервер и БД | БД-Tables-New | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP | This event is raised when the permissions to change the owner of schema object (such as a table, procedure, or function) is checked. This occurs when the ALTER AUTHORIZATION statement is used to assign an owner to an object. This event is raised for any schema ownership change for any database on the server. | This group tracks changes of ownership on schema objects such as a table, view or stored procedure.<br>This is an important audit action group because ownership changes are significant to the security of the system.<br>If you enable this group in a database audit specification, it will track ownership changes on schema objects within that database only. If you enable this group in a server audit specification, it will track ownership changes on schema objects in all databases within that SQL Server instance. | Изменение владельца объекта схемы в т.ч. Из хранимой процедуры через sp_changeobjectowner | Сервер и БД |  | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP | This event is raised whenever a grant, deny, revoke is performed against a schema object. Equivalent to the Audit Schema Object GDR Event Class. | This group tracks attempts to grant, deny or revoke permissions on schema objects such as a table, view or stored procedure.<br>This is an important audit action group because permission changes are critical to the security of the server and the information on it.<br>If you enable this group in a database audit specification, it will track permission changes to schema objects within that database only. If you enable this group in a server audit specification, it will track permission changes to schema objects in all databases within that SQL Server instance. | Изменение разрешений схемы | Сервер и БД | Любой объект схемы(таблица, хранимая процедура и тд)-Properties-permission | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SERVER_OBJECT_CHANGE_GROUP | This event is raised for CREATE, ALTER, or DROP operations on server objects. | This group tracks creation, changes and deletions of "server objects". We are unsure of what constitutes a "server object", but apparently this includes server master keys, server credentials and cryptographic providers. | Изменение объектров сервера. | Сервер | Не удалось воспроизвести данное событие на тестовом сервере. Предположительно относится к ключам, кредам, возможно к объектам в Server Objects. Предположительно, важное | - | - | - | - | да | - |
| SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP | This event is raised when the owner is changed for objects in server scope. | This group tracks changes of ownership on "server objects". We are unsure of what constitutes a "server object", but apparently this includes server master keys, server credentials and cryptographic providers.<br>This would seem to be an important audit action group because ownership changes are significant to the security of the system. | Изменение владельца объектров  сервера. | Сервер | Не удалось воспроизвести данное событие на тестовом сервере. Предположительно относится к ключам, кредам, возможно к объектам в Server Objects. Предположительно, важное | - | - | - | - | да | - |
| SERVER_OBJECT_PERMISSION_CHANGE_GROUP | This event is raised whenever a GRANT, REVOKE, or DENY is issued for a server object permission by any principal in SQL Server. | This group tracks changes of permissions on "server objects". We are unsure of what constitutes a "server object", but apparently this includes server master keys, server credentials and cryptographic providers.<br>This would seem to be an important audit action group because ownership changes are significant to the security of the system. | Изменение прав объектров сервера. | Сервер | Не удалось воспроизвести данное событие на тестовом сервере. Предположительно относится к ключам, кредам, возможно к объектам в Server Objects. Предположительно, важное | - | - | - | - | да | - |
| SERVER_OPERATION_GROUP | This event is raised when Security Audit operations such as altering settings, resources, external access, or authorization are used. | This group tracks server operations such as those involving: bulk administration, alter connection, alter resources, alter server state, alter server settings, view server state, external access assembly, unsafe assembly, alter resource governor. Генерирует огромное количество событий VIEW SERVER STATE. |  | Сервер | на тестовом сервере не зафиксировано не одного события при этом аудите | - | - | - | - | - | - |
| SERVER_PERMISSION_CHANGE_GROUP | This event is raised when a GRANT, REVOKE, or DENY is issued for permissions in the server scope, such as creating a login. | This group tracks permission changes to the server ("instance") itself. | Изменение разрешений на инстансе сервера | Сервер | (Сервер-Properties-Permission) | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SERVER_PRINCIPAL_CHANGE_GROUP | This event is raised when server principals are created, altered, or dropped.<br>This event is raised when a principal issues the sp_defaultdb or sp_defaultlanguage stored procedures or ALTER LOGIN statements.<br>This event is raised on the sp_addlogin and sp_droplogin stored procedures.<br>This event is raised for the sp_grantlogin, sp_revokelogin, or sp_denylogin stored procedures. | This group tracks the creation, modification or deletion of server principles which include logins and server roles. | при создании/модификации/удалении объектов сервера(входы, роли и пр) | Сервер | Security-Logins-new Login, так же роли пр | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SERVER_PRINCIPAL_IMPERSONATION_GROUP | This event is raised when there is an impersonation within server scope, such as EXECUTE AS <login>. | This group tracks impersonation operations at the server level such as EXECUTE AS <principal> or SETPRINCIPAL. It does not track impersonation at the database level; for those events see DATABASE_PRINCIPAL_IMPERSONATION_GROUP. | Выполнение процедур от имени другой УЗ сервера | Сервер |  | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SERVER_ROLE_MEMBER_CHANGE_GROUP | This event is raised whenever a login is added or removed from a fixed server role. This event is raised for the sp_addsrvrolemember and sp_dropsrvrolemember stored procedures. | This group tracks membership additions and removals on server roles.<br>This group is only available in server audit specifications since it applies to server level objects only. | при удалении пользователя из ролей сервера | Сервер | Security-Server Roles-<Роль>-Properties-Members | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SERVER_STATE_CHANGE_GROUP | This event is raised when the SQL Server service state is modified. | This group tracks state changes (start, pause, stop, resume) on the SQL Server service in Windows. | При остановке, паузе, запуске сервера | Сервер | не проверял |  |  |  |  | нет | да |
| SUCCESSFUL_LOGIN_GROUP | Indicates that a principal has successfully logged in to SQL Server. Events in this class are raised by new connections or by connections that are reused from a connection pool. | This group tracks successful logins to SQL Server. To track failed logon attempts see FAILED_LOGIN_GROUP. Прикладные сервисы работают под учетной записью sa, и в связи с этим генерируется огромное количество событий логаутов под этой учетной записью. | если аудит включен то при логине генерится несколько событий на один вход, но при выключенном аудит при логине под аутентификацией windows ничего не генерится, под локальной аутентификацией генерится 7 событий | сервер |  | не поменялась | не поменялся | События двоятся с создаваемыми по умолчанию, но без него не логируются лобытия логина под аутентификацией Windows |  | нет | да |
| TRACE_CHANGE_GROUP | This event is raised for all statements that check for the ALTER TRACE permission. | This group tracks the execution of TRACE commands. | Выполнение трассировок в хранимых проедурах | Сервер |  | не поменялась | не поменялся | отсутсвтует, события записываются прогнозируемо действиям | Нужно анализировать на конкретном сервере. Трассировки собирают информацию о сервере в фоновом режиме | нет | да |
| USER_CHANGE_PASSWORD_GROUP |  | Успешные и неуспешные попытки смены и сброса пароля для локальных УЗ SQL БД |  | Сервер и БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | да | - |
| SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP | события успешного входа в БД |  | Сервер и БД |  |  |  |  |  |  |  |  |
| SELECT | Группа аудита, котора регистрирует события при генерации Select запроса к БД или объекту БД | Требует точной настройки. Имеет возможность выбрать в качестве объекта аудита как непосредственно БД, так и отдельный объект (в частности таблицу), а так же пользователей и роли, на которые будет регистрироваться событие в журнале аудита. Т.е., например, если в БД TEST есть таблица table и пользователи с ролью untrasted, которые при нормальной работе не должны иметь к ней доступ и генерировать запросы данных из нее, то в настройке аудита это должно быть указано, иначе будет регистрироваться много событий. Необходимо оценивать нагрузку на сервер. В качестве пользователя указывать роль PUBLIC(по умолчанию все пользователи) рекомендуется только после взвешивания всех условий. | Выполнение запроса Select | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| INSERT | Группа аудита, котора регистрирует события при генерации INCERT запроса (добавления строк в таблицу) к БД или объекту БД |  | при генерации INCERT запроса | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| UPDATE | Группа аудита, котора регистрирует события при генерации UPDATE запроса (изменение данных в строке таблицы) к БД или объекту БД |  | генерации UPDATE запроса | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| DELETE | Группа аудита, котора регистрирует события при генерации DELETE (удаление данных в строке таблицы) запроса к БД или объекту БД |  | при генерации DELETE запроса | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| EXECUTE | При выполнени хранимой процедуры, T-SQL и пр. |  |  | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| REFERENCES | При использовании ссылок на другие объекты |  |  | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| RECEIVE | При извлечении элементов из очеереди |  |  | БД |  | не поменялась | не поменялась | отсутсвтует, события записываются прогнозируемо действиям |  | нет | да |
| «Результаты применения групп аудита на тестовом сервере» |  |  |  |  |  |  |  |  |  |  |  |

## Дополнительная документация

- <https://learn.microsoft.com/ru-ru/sql/?view=sql-server-ver16>
