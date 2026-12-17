# Oracle Database — подключение к Solar SIEM и настройка аудита

## Введение

Настройте регистрацию событий на источнике «Oracle Database» и их передачу в Solar SIEM. Затем проверьте, что коллектор получает события и правильно определяет источник.

Oracle Database (обычно называемая СУБД Oracle, Oracle Autonomous Database или просто Oracle) – это собственная многомодельная система управления базами данных, производимая и продаваемая корпорацией Oracle.

## Требования для подключения к Solar SIEM

Для подключения Oracle Database к Solar SIEM необходимы:

- Права администратора СУБД на источнике Oracle Database.

- IP-адрес Oracle Database.

- Настройка сетевого взаимодействия между Oracle Database и SIEM.

## Настройка источника

### Настройка аудита Oracle Database

Чтобы настроить аудит Oracle Database:

- Запустите утилиту SQL*Plus;

- Авторизуйтесь на источнике;

- Проверьте статус аудита:

```
show parameter audit
```

На экране появятся значения параметров аудита.

Примечание: Каталог файла журнала Oracle Database (указанный для параметра audit_file_dest) вам понадобится при подготовке SIEM для сбора событий.

- Включение аудита:

```
CONN sys/password AS SYSDBA
ALTER SYSTEM SET audit_trail=db_extended SCOPE=SPFILE;
ALTER SYSTEM SET audit_sys_operations=TRUE SCOPE=SPFILE;
SHUTDOWN IMMEDIATE
STARTUP
```

- Установка уровня аудита:

```
AUDIT alter system;
AUDIT user;
AUDIT profile, role, system grant, system audit, session;
NOAUDIT role WHENEVER SUCCESSFUL;
AUDIT create role, alter any role, drop any role WHENEVER SUCCESSFUL;
AUDIT table, alter table, trigger, procedure;
AUDIT grant procedure, grant table, grant directory, grant sequence;
```

- Настройка очистки данных аудита (старше 3-х дней):

```
BEGIN
DBMS_AUDIT_MGMT.deinit_cleanup(
    audit_trail_type         => DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD);
END;
/
BEGIN
  DBMS_AUDIT_MGMT.init_cleanup(
    audit_trail_type         => DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD,
    default_cleanup_interval => 24 /* hours */);
END;
/
BEGIN
  DBMS_AUDIT_MGMT.set_last_archive_timestamp(
    audit_trail_type  => DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD,
    last_archive_time => SYSTIMESTAMP-3);
END;
/
BEGIN
  DBMS_SCHEDULER.create_job (
    job_name        => 'audit_last_archive_time',
    job_type        => 'PLSQL_BLOCK',
    job_action      => 'BEGIN DBMS_AUDIT_MGMT.SET_LAST_ARCHIVE_TIMESTAMP(DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD, TRUNC(SYSTIMESTAMP)-3); END;',
    start_date      => SYSTIMESTAMP,
    repeat_interval => 'freq=daily; byhour=0; byminute=0; bysecond=0;',
    end_date        => NULL,
    enabled         => TRUE,
    comments        => 'Automatically set audit last archive time.');
END;
/
BEGIN
  DBMS_AUDIT_MGMT.create_purge_job(
    audit_trail_type           => DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD,
    audit_trail_purge_interval => 24 /* hours */,
    audit_trail_purge_name     => 'PURGE_AUD_STD_TRAILS',
    use_last_arch_timestamp    => TRUE);
END;
/
```

- Перенос таблиц аудита в отдельное табличное пространство(опционально);

Создание табличного пространства AUDIT_AUX(путь к создаваемому файлу может быть другим, зависит от текущей конфигурации БД):

```
CREATE TABLESPACE audit_aux DATAFILE '/oradata/audit_aux01.dbf' SIZE 100M AUTOEXTEND ON NEXT 10M MAXSIZE 8G;
```

Перенос таблиц аудита в табличное пространство AUDIT_AUX:

```
BEGIN
  DBMS_AUDIT_MGMT.set_audit_trail_location(
    audit_trail_type           => DBMS_AUDIT_MGMT.AUDIT_TRAIL_AUD_STD,
    audit_trail_location_value => 'AUDIT_AUX');
     END;
/
```

- Создание и установка прав пользователя Arcsight;

Создание пользователя arcsight(вместо табличного пространства USERS можно указать любое другое табличное пространство, в котором есть свободное место, в том числе табличное пространство AUDIT_AUX):

```
CREATE USER arcsight IDENTIFIED BY password DEFAULT TABLESPACE USERS QUOTA 1000M ON USERS;
```

Выдача привилегий для созданного пользователя:

```
grant select on sys.v_$session to arcsight;
grant select on sys.v_$instance to arcsight;
grant select on sys.dba_users  to arcsight;
grant select on sys.user$  to arcsight;
grant select on sys.dba_common_audit_trail  to arcsight;
grant select on sys.dba_audit_trail  to arcsight;
grant create session to arcsight
grant resource to arcsight
```

- Создание таблицы для фиксации входа пользователя в БД и программы, с помощью которой осуществлен вход:

```
drop table arcsight.adm_connections;
CREATE TABLE arcsight.adm_connections
 (s_id NUMBER,
 user_name VARCHAR2(30),
 host_ip VARCHAR2 (200),
 progr VARCHAR2 (200),
 begin_date DATE DEFAULT sysdate,
 end_date DATE);
```

- Создание триггера, заполняющего таблицу adm_connections:

```
CREATE OR REPLACE TRIGGER arcsight.OnLogonAC after logon on database
  declare
  pr varchar2(64);
  begin
  begin
  select program into pr from sys.v_$session t where audsid=
  sys_context('USERENV','SESSIONID');
  insert into arcsight.adm_connections(s_id,user_name,host_ip,progr)
  values (sys_context('USERENV','SESSIONID'),ora_login_user,
  ora_client_ip_address,pr);
  exception
  when no_data_found then null ;
  when others then null;
  end;
  end;
  /
```

- Настройка очистки таблицы adm_connections:

```
BEGIN
DBMS_SCHEDULER.create_job (
    job_name        => 'adm_connections_purge',
    job_type        => 'PLSQL_BLOCK',
    job_action      => 'delete from arcsight.adm_connections where begin_date<sysdate-3;',
    start_date      => SYSTIMESTAMP,
    repeat_interval => 'freq=hourly; interval=4',
    end_date        => NULL,
    enabled         => TRUE,
    comments        => 'Purge table arcsight.adm_connections.');
END;
/
```

- Создание представления фиксации событий (dba_common_audit_trail):

```
CREATE OR REPLACE FORCE VIEW ARCSIGHT.AUDIT_ALL_STD
(AUDIT_TYPE, ACTION_NAME, SID, PROXY_SESSIONID, STATEMENTID,
 ENTRYID, EXTENDED_TIMESTAMP, GLOBAL_UID, USERNAME, CLIENT_ID,
 EXT_NAME, OS_USERNAME, USERHOST, OS_PROCESS, TERMINAL,
 INSTANCE_NUMBER, OBJECT_SCHEMA, OBJECT_NAME, ACTION, RETURNCODE,
 SCN, COMMENT_TEXT, SQL_TEXT, OBJ_PRIVILEGE, ADMIN_OPTION,
 OS_PRIVILEGE, GRANTEE, PRIV_USED, SES_ACTIONS, PROGRAM,
 HOST_NAME, VERSION, INSTANCE_NAME)
AS
SELECT dba_common_audit_trail.AUDIT_TYPE,
        dba_common_audit_trail.STATEMENT_TYPE as ACTION_NAME,
        dba_common_audit_trail.SESSION_ID as SID,
        dba_common_audit_trail.PROXY_SESSIONID,
        dba_common_audit_trail.STATEMENTID,
        dba_common_audit_trail.ENTRYID,
        cast (dba_common_audit_trail.EXTENDED_TIMESTAMP as date) as EXTENDED_TIMESTAMP,
        dba_common_audit_trail.GLOBAL_UID,
        dba_common_audit_trail.DB_USER as USERNAME,
        dba_common_audit_trail.CLIENT_ID,
        dba_common_audit_trail.EXT_NAME,
        dba_common_audit_trail.OS_USER as OS_USERNAME,
        dba_common_audit_trail.USERHOST,
        dba_common_audit_trail.OS_PROCESS,
        dba_common_audit_trail.TERMINAL,
        dba_common_audit_trail.INSTANCE_NUMBER,
        dba_common_audit_trail.OBJECT_SCHEMA,
        dba_common_audit_trail.OBJECT_NAME,
        dba_common_audit_trail.ACTION,
        dba_common_audit_trail.RETURNCODE,
        dba_common_audit_trail.SCN,
        dba_common_audit_trail.COMMENT_TEXT,
        dba_common_audit_trail.SQL_TEXT,
        dba_common_audit_trail.OBJ_PRIVILEGE,
        dba_common_audit_trail.ADMIN_OPTION,
        dba_common_audit_trail.OS_PRIVILEGE,
        dba_common_audit_trail.GRANTEE,
        dba_common_audit_trail.PRIV_USED,
        dba_common_audit_trail.SES_ACTIONS,
        adm_connections.progr as PROGRAM,
        V$Instance.HOST_NAME,
        V$Instance.VERSION,
        V$Instance.INSTANCE_NAME
    FROM         dba_common_audit_trail, V$Instance, adm_connections
WHERE   adm_connections.s_id(+)=dba_common_audit_trail.SESSION_ID and dba_common_audit_trail.AUDIT_TYPE='Standard Audit'
WITH  READ ONLY;
```

- Создание представления фиксации изменений учетных записей:

```
CREATE OR REPLACE FORCE VIEW ARCSIGHT.AUDIT_USER
(USERNAME, USER_ID, STATUS, ACTION_DATE, HOST_NAME,
 VERSION, INSTANCE_NAME, NAME)
AS
select
d.username as USERNAME,
d.user_id as USER_ID,
d.account_status as STATUS,
d.lock_date as ACTION_DATE,
v.HOST_NAME,
v.VERSION,
v.INSTANCE_NAME,
'UserAudit - User Locked' as NAME
from sys.dba_users d, V$Instance v
where d.account_status <> 'OPEN'
union
select
d.username as USERNAME,
d.user_id as USER_ID,
d.account_status as STATUS,
d.created as ACTION_DATE,
v.HOST_NAME,
v.VERSION,
v.INSTANCE_NAME,
'UserAudit - User Created' as NAME
from sys.dba_users d, V$Instance v
union
select
d.username as USERNAME,
d.user_id as USER_ID,
d.account_status as STATUS,
u.ptime as ACTION_DATE,
v.HOST_NAME,
v.VERSION,
v.INSTANCE_NAME,
'UserAudit - Password Changed' as NAME
from sys.dba_users d, V$Instance v, sys.user$ u where d.user_id = u.user#
order by ACTION_DATE DESC;
```

### Создание учетной записи Oracle Database

Чтобы создать учетную запись пользователя СУБД:

- Запустите утилиту SQL*Plus;

- Авторизуйтесь на источнике;

- Создайте учетную запись:

```
create user <Логин> identified by <Пароль>;
```

- Создайте роль:

```
create role <Роль>;
```

- Предоставьте роли привилегию на подключение к СУБД:

```
grant create session to <Роль>;
```

- Предоставьте роли привилегию на чтение таблицы аудита:

```
grant select on sys.dba_audit_trail to <Роль>;
```

- Назначьте роль учетной записи:

```
grant <Роль> to <Логин>;
```

Учетная запись создана.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Oracle DB и агентом\коллектором SIEM необходимо разрешить доступ по 1521 TC{. От источника событий к агенту\коллектору SIEM.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес агент\коллектор SIEM | IP-адрес Oracle DB | 1521 (TCP) | Разрешить | Разрешить сетевое взаимодействие IP-адрес агент\коллектор SIEM  IP-адрес Oracle DB. |

## Подготовка Solar SIEM

### Чтение файлов журналов

1. Для файлового аудита «Oracle Database» установите агент сбора на машину, где создаются журналы. Убедитесь, что служба агента может читать текущий файл.
2. В Solar SIEM выберите «Произвольный файл журнала». Укажите фактический путь из настроек журналирования. Для передачи событий от агента к системе или брокеру проверьте доступность 5041/TCP.
3. Создайте новую запись и сравните её с событием в системе. После ротации убедитесь, что агент читает новый файл.

### Опрос базы данных

1. Для «Oracle Database» определите таблицу или представление аудита в Oracle. Для файлов XML используйте файловый сбор. Предоставьте учётной записи коллектора доступ на чтение этого объекта.
2. В параметрах коллектора задайте подключение и периодический SQL-запрос. Если подключение и запрос уже описаны в интеграции, выберите «База данных (интеграция)».
3. Для интеграции выберите уникальный возрастающий ключ. Отбирайте строки с ключом больше `{{cursor_last_value}}`, сортируйте по возрастанию и ограничивайте размер порции через `{{batch_size}}`.
4. Добавьте тестовое событие штатным действием в приложении. После двух циклов опроса убедитесь, что запись поступила один раз.

**Документация Heftech**

[Файлы журналов](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/file/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/) · [Базы данных](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/db/) · [Интеграции](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/integration/)

## Дополнительная документация

- <https://docs.oracle.com/en/database/oracle/oracle-database/>
