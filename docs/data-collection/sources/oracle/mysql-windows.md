# MySQL — Windows — подключение к Solar SIEM и настройка аудита

## Введение

Данный документ описывает настройку подсистемы аудита базы данных (БД) MySQL на базе операционной системы Windows и содержит рекомендованные настройки аудита для мониторинга, регистрации событий и расследования инцидентов ИБ.

БД MySQL имеет встроенный механизм регистрации событий, но он включен в состав Enterprise-версии БД. Встроенная возможность регистрировать события аудита в Community-версии отсутствует.

Для настройки регистрации событий аудита в Community-версии можно воспользоваться плагином “Audit MariaDB Plugin”, который поставляется в составе БД MariaDB. Данный плагин позволяет регистрировать события аудита в БД MySQL Community server.

Важно: Предложенный способ настройки аудита работает для версий MySQL 5.7 и младше. Для версий 8.0.х и старше возможность настройки аудита сторонним ПО на ОС Windows отсутствует.

## Требования для подключения MySQL к Solar SIEM

Для подключения MySQL к Solar SIEM необходимо выполнить следующие шаги:

- Установить Audit log plugin из состава MariaDB.

- Подготовить конфигурационный файл MySQL.

- Проверить настройки аудита в MySQL.

- Настроить сетевое взаимодействие между MySQL и SIEM.

- Подготовить SIEM для сбора событий от MySQL.

Настройка источника

### Общая информация по MySQL

MySQL – реляционная система управления базами данных. Разработку и поддержку MySQL осуществляет корпорация Oracle. MySQL имеет двойное лицензирование, то есть может распространяться как свободно, так и по коммерческой лицензии, которая включает в себя расширенную техническую поддержку и некоторые дополнительные возможности (в частности, встроенную подсистему аудита).

Для настройки подсистемы аудита можно использовать «Audit MariaDB Plugin», который поставляется в составе БД MariaDB.

Важно отметить, что данный метод настройки аудита работает не со всеми версиями MySQL. В следующей таблице описана совместимость отдельных версий MySQL и MariaDB.

| Версия MySQL | Версия MariaDB | Совместимость версий |
| --- | --- | --- |
| 5.7 | 10.2<br>10.3<br>10.4 | Ограниченная совместимость |
| 5.6 | 10.1<br>10.0 | Ограниченная совместимость |
| 5.5 | 5.5 | Полная совместимость |
| 5.1<br>5.2<br>5.3 | 5.1 | Полная совместимость |
| >=8.0 | - | Совместимость отсутствует, настройка аудита данным плагином невозможна |

Совместимость версий MariaDB и MySQL

В таблице 2 представлены версии плагина Audit MariaDB Plugin, поставляемого в составе MariaDB.

| Версия плагина | Версия MariaDB |
| --- | --- |
| 1.4.13 | MariaDB 10.2.38, MariaDB 10.3.29, MariaDB 10.4.19, MariaDB 10.5.10 |
| 1.4.10 | MariaDB 10.2.35, MariaDB 10.3.26, MariaDB 10.5.7 |
| 1.4.7 | MariaDB 10.1.41, MariaDB 10.2.26, MariaDB 10.3.17, MariaDB 10.4.7 |
| 1.4.5 | MariaDB 10.2.24, MariaDB 10.3.15, MariaDB 10.4.5 |
| 1.4.4 | MariaDB 5.5.61, MariaDB 10.0.36, MariaDB 10.1.34, MariaDB 10.2.15, MariaDB 10.3.7, MariaDB 10.4.0 |
| 1.4.0 | MariaDB 5.5.48, MariaDB 10.0.24, MariaDB 10.1.11 |
| 1.3.0 | MariaDB 5.5.43, MariaDB 10.0.18, MariaDB 10.1.5 |
| 1.2.0 | MariaDB 5.5.42, MariaDB 10.0.17, MariaDB 10.1.4 |
| 1.1.7 | MariaDB 5.5.38, MariaDB 10.0.11, MariaDB 10.1.0 |
| 1.1.6 | MariaDB 5.5.37, MariaDB 10.0.10 |
| 1.1.5 | MariaDB 10.0.09 |
| 1.1.4 | MariaDB 5.5.36 |
| 1.1.3 | MariaDB 5.5.34, MariaDB 10.0.7 |
| Версии Audit MariaDB Plugin. |  |

#### Подсистема аудита

В Audit MariaDB Plugin выделяют следующие группы аудита:

- CONNECT

- QUERY (все запросы)

- TABLE

- QUERY_DDL (запросы CREATE, ALTER, DROP, RENAME and TRUNCATE)

- QUERY_DML (запросы DO, CALL, LOAD DATA/XML, DELETE, INSERT, SELECT, UPDATE, HANDLER и REPLACE)

События CONNECT. В данном типе аудита логируются подключения, отключения и неудачные попытки входа в БД.  При неудачном входе логируются также коды ошибок.

События QUERY. Данный тип аудита логирует запросы QUERY, QUERY_DDL, QUERY_DML, QUERY_DML_NO_SELECT, and/or QUERY_DCL. Запросы будут сохранены так, как они выполняются в БД в открытом виде. Логирование будет производиться даже в том случае, если запрос завершился неуспешно, например в результате синтаксической ошибки или отсутствия привилегий у пользователя.

События TABLE. События TABLE хранят в себе информация о таблицах, к которым пользователь обращался во время сессии. Без данного аудита, лог запроса показывает использованное представление,  сохранённую процедуру или функцию без названия таблицы.

В Audit MariaDB Plugin предусмотрена функция избирательного аудита пользователей для событий QUERY и TABLE. Для событий CONNECT регистрируется активность всех пользователей.

В таблице 3 представлены основные конфигурационные настройки плагина, являющимися глобальными переменными в среде MySQL.

| Имя переменной | Назначение | Доступные значения | Значение по умолчанию |
| --- | --- | --- | --- |
| server_audit_events | Перечисление аудируемых типов событий | CONNECT, QUERY, TABLE (MariaDB Audit Plugin < 1.2.0)<br>CONNECT, QUERY, TABLE, QUERY_DDL, QUERY_DML (MariaDB Audit Plugin >= 1.2.0)<br>CONNECT, QUERY, TABLE, QUERY_DDL, QUERY_DML, QUERY_DCL (MariaDB Audit Plugin >=1.3.0)<br>CONNECT, QUERY, TABLE, QUERY_DDL, QUERY_DML, QUERY_DCL, QUERY_DML_NO_SELECT (MariaDB Audit Plugin >= 1.4.4) | - |
| server_audit_excl_users | Исключение пользователей из аудита (для QUERY и TABLE). | - | - |
| server_audit_file_path | При server_audit_output_type=file, файл, в котором хранятся логи. | - | - |
| server_audit_file_rotate_now | При server_audit_output_type=file, принудительный запуск ротации файлов. |  |  |
| server_audit_file_rotate_size | При server_audit_output_type=file, ограничение размера файла логирования в соответствующее количество байт. При достижении лимита происходит ротация – текущий лог переименовывается как ‘file_path.1’. | - | 1000000 |
| server_audit_file_rotations | При server_audit_output_type=file, количество ротаций для хранения файла логирования. | - | 9 |
| server_audit_incl_users | Cписок пользователей, чья активность будет логироваться. | - | - |
| server_audit_logging | Включение или отключение аудита. | - | OFF |
| server_audit_output_type | Cпособ хранения логов. | SYSLOG, FILE | FILE |
| server_audit_query_log_limit | Ограничение длины записи запроса в логе. | - | 1024 |
| server_audit_syslog_facility | Определение параметра facility для syslog. | LOG_USER, LOG_MAIL, LOG_DAEMON, LOG_AUTH, LOG_SYSLOG, LOG_LPR, LOG_NEWS, LOG_UUCP, LOG_CRON, LOG_AUTHPRIV, LOG_FTP, and LOG_LOCAL0–LOG_LOCAL7. | LOG_USER |
| server_audit_syslog_ident | Идентификатор лога в syslog записи. Новое значение применится после перезагрузки сервиса. | - | - |
| server_audit_syslog_info | Добавление строки ‘info’ в syslog запись. | - | - |
| server_audit_syslog_priority | Определяет приоритет лога для syslog. | LOG_EMERG, LOG_ALERT, LOG_CRIT, LOG_ERR, LOG_WARNING, LOG_NOTICE, LOG_INFO, LOG_DEBUG | LOG INFO |
| Глобальные переменные “Server audit”. |  |  |  |

### Настройка аудита MySQL

#### Установка Audit MariaDB Plugin

Для добавления плагина Audit MariaDB Plugin в состав MySQL требуется скачать и установить БД MariaDB. Затем в директории:

```
C:\Program Files\MariaDB <Версия ПО>\lib\plugin
```

Требуется найти и скопировать файл `server_audit.dll`.

Определить директорию, в которой хранятся плагины MySQL можно следующей командой:

```
mysql> SHOW GLOBAL VARIABLES LIKE ‘	plugin_dir%’;
+---------------+----------------------------------------------------------------+
| Variable_name | Value                                                          |
+---------------+----------------------------------------------------------------+
| plugin_dir    | C:\Program Files\MySQL\MySQL Server <Версия По>\lib\plugin     |
+---------------+----------------------------------------------------------------+
```

Скопируйте файл `server_audit.dll` в директорию:

```
C:\Program Files\MySQL\MySQL Server <Версия ПО>\lib\plugin
```

Откройте файл `C:\ProgramData\MySQL\MySQL Server <Версия ПО>\my.ini` для настройки плагина.

Добавьте следующий конфиг в файл для включения аудита:

```
plugin-load=server_audit=server_audit.dll
server_audit_events=CONNECT,QUERY,TABLE
server_audit_logging=ON
server_audit=FORCE_PLUS_PERMANENT
server_audit_file_path="<Путь к директории с логами>\server_audit.log"
server_audit_output_type=FILE
server_audit_query_log_limit=1024
```

Для завершения установки перезапустите службу MySQL.

Проверить, что плагин установлен корректно можно следующим образом:

```
mysql> SHOW GLOBAL VARIABLES LIKE 'server_audit%';
mysql> SHOW PLUGINS;
mysql> select * from information_schema.plugins where plugin_type = 'AUDIT';
```

#### Конфигурирование Audit MariaDB Plugin

В зависимости от типа аудита, количество eps может значительно увеличиться. Поэтому аудит разделяется на основной и расширенный.

1. Основной аудит.

В данном случае настраивается аудит подключений к БД (Connect) и мониторинг запросов к БД (Query).

Настраивается основной аудит добавлением в конфигурационный файл my.ini строки:

```
server_audit_events=connect,query
```

1. Расширенный аудит.

В данном случае в добавок к Connect и Query аудитам добавляется аудит Table, при помощи которого логируются все изменения, происходящие в таблицах базы данных: чтение, запись, удаление и т.д. Данный аудит увеличивает количество событий в 3 раза, большая часть которых составляют события READ. Данный аудит необходим в случае, если требуется детальный мониторинг всех событий, происходящий в таблицах БД.

Настраивается расширенный аудит добавлением в конфигурационный файл my.ini строки:

```
server_audit_events=connect,query,table
```

После внесения изменений в конфигурационный файл требуется перезапуск службы для применений изменений.

#### 3.2.3	Настройка сбора событий из файла

Для обеспечения возможности сбора событий агентом SIEM требуется выполнить следующие действия на хосте-источнике событий:

- Включить общий доступ директории с файлом server_audit.log (по умолчанию C:\Program Files\MySQL <версия>\data).

- Создать локальную (или доменную на контроллере домена) учетную запись solar_siem_audit_mysql для сбора событий агентом SIEM.

- Данной учетной записи требуется выдать права на чтение файлов в директории с логами MySQL.

- УЗ solar_siem_audit_mysql нужно добавить в политику безопасности «Доступ к компьютеру из сети»

### Администрирование аудита на источнике

Проверьте статус плагина. Для этого выполните команду “SHOW STATUS LIKE 'server_audit%';” в консоли MySQL. Убедитесь, что переменная server_audit_active в состоянии on, в server_audit_last_error отсутствуют ошибки.

MySQL [(none)]> SHOW STATUS LIKE 'server_audit%';<br>+----------------------------+------------------+<br>&#124; Variable_name              &#124; Value            &#124;<br>+----------------------------+------------------+<br>&#124; Server_audit_active        &#124; ON               &#124;<br>&#124; Server_audit_current_log   &#124; server_audit.log &#124;<br>&#124; Server_audit_last_error    &#124;                  &#124;<br>&#124; Server_audit_writes_failed &#124; 0                &#124;<br>+----------------------------+------------------+

Проверьте статус глобальных переменных плагина, выполнив команду “SHOW GLOBAL VARIABLES LIKE 'server_audit%';”. Убедитесь, что уровни логирования выбраны те же, что и в конфигурационном файле my.ini, тип вывода – FILE.

MySQL [(none)]> SHOW GLOBAL VARIABLES LIKE 'server_audit%';<br>+-------------------------------+-----------------------+<br>&#124; Variable_name                 &#124; Value                 &#124;<br>+-------------------------------+-----------------------+<br>&#124; server_audit_events           &#124; CONNECT,QUERY         &#124;<br>&#124; server_audit_excl_users       &#124;                       &#124;<br>&#124; server_audit_file_path        &#124; server_audit.log      &#124;<br>&#124; server_audit_file_rotate_now  &#124; OFF                   &#124;<br>&#124; server_audit_file_rotate_size &#124; 1000000               &#124;<br>&#124; server_audit_file_rotations   &#124; 9                     &#124;<br>&#124; server_audit_incl_users       &#124;                       &#124;<br>&#124; server_audit_logging          &#124; ON                    &#124;<br>&#124; server_audit_mode             &#124; 0                     &#124;<br>&#124; server_audit_output_type      &#124; FILE                  &#124;<br>&#124; server_audit_query_log_limit  &#124; 1024                  &#124;<br>&#124; server_audit_syslog_facility  &#124; LOG_LOCAL6            &#124;<br>&#124; server_audit_syslog_ident     &#124; mysql-server_auditing &#124;<br>&#124; server_audit_syslog_info      &#124;                       &#124;<br>&#124; server_audit_syslog_priority  &#124; LOG_INFO              &#124;<br>+-------------------------------+-----------------------+

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий MySQL и агентом\коллектором SIEM необходимо разрешить доступ по порту 445 (TCP) SMB. От агента\коллектора SIEM до источника событий.

В виде таблицы:

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| Адрес агента\коллектора SIEM | Адрес источника событий MySQL сервер | 445 (TCP) SMB | Разрешить | Разрешить сетевое взаимодействие от агента SIEM  до источника событий MySQL сервер. |

## Подготовка Solar SIEM

### Чтение файлов журналов

1. Для файлового аудита «MySQL — Windows» установите агент сбора на машину, где создаются журналы. Убедитесь, что служба агента может читать текущий файл.
2. В Solar SIEM выберите «Произвольный файл журнала». Укажите фактический путь из настроек журналирования. Для передачи событий от агента к системе или брокеру проверьте доступность 5041/TCP.
3. Создайте новую запись и сравните её с событием в системе. После ротации убедитесь, что агент читает новый файл.

**Документация Heftech**

[Файлы журналов](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/file/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/>
- <https://mariadb.com/kb/en/mariadb-audit-plugin/+questions/>
