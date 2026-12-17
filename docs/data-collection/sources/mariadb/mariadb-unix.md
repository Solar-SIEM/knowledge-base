# MariaDB — Unix — подключение к Solar SIEM и настройка аудита

## Введение

Данный документ описывает настройку подсистемы аудита базы данных (БД) MariaDB на базе Unix-подобных систем и содержит рекомендованные настройки аудита для мониторинга, регистрации событий и расследования инцидентов ИБ.

БД MariaDB имеет встроенный инструмент Audit MariaDB Plugin, включенный в множества релизов MariaDB, позволяющий мониторить подключения, выполнение запросов в БД и действия с таблицами пользователями.

## Требования для подключения MariaDB к Solar SIEM

Для подключения MariaDB к Solar SIEM необходимо выполнить следующие шаги:

- Настроить syslog-демон для передачи логов в SIEM.

- Настроить межсетевое взаимодействие между хостом с MariaDB и SIEM.

- Проверить наличие Audit MariaDB Plugin в MariaDB.

- Подготовить конфигурационный файл MariaDB.

- Установить Audit MariaDB Plugin.

- Проверить настройки аудита в MariaDB.

- Настроить сбор событий\логов от MariaDB в SIEM, проверить сетевое взаимодействие на агенте SIEM.

## Инструкция по настройке MariaDB

### Общая информация по источнику

MariaDB является одной из популярных реляционных БД с открытым источником. Она была создана разработчиками MySQL с целью создать открытую БД взамен БД MySQL, лицензируемой Oracle. На данный момент насчитывается 8 поддерживаемых версий MariaDB. MariaDB активно используется в продуктах Лаборатории Касперского, например, Kaspersky Security Center. Для настройки подсистемы аудита MariaDB используется плагин Audit MariaDB Plugin, входящий в состав БД по умолчанию. В таблице 1 представлены версии плагина Audit MariaDB Plugin и соответствующие версии MariaDB.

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
| Версии Audit MariaDB Plugin |  |

#### Подсистема аудита, её возможности.

В Audit MariaDB Plugin выделяют следующие группы аудита:

1. CONNECT;

1. QUERY (все запросы);

1. TABLE;

1. QUERY_DDL (запросы CREATE, ALTER, DROP, RENAME and TRUNCATE);

1. QUERY_DML (запросы DO, CALL, LOAD DATA/XML, DELETE, INSERT, SELECT, UPDATE, HANDLER и REPLACE);

1. QUERY_DML_NO_SELECT (с версии 1.4.4) (запросы DO, CALL, LOAD DATA/XML, DELETE, INSERT, UPDATE, HANDLER и REPLACE);

1. QUERY_DCL (с версии 1.3.0) (запросы CREATE USER, DROP USER, RENAME USER, GRANT, REVOKE и SET PASSWORD).

События CONNECT. В данном типе аудита логируются подключения, отключения и неудачные попытки входа в БД.  При неудачном входе логируются также коды ошибок.

События QUERY. Данный тип аудита логирует запросы QUERY, QUERY_DDL, QUERY_DML, QUERY_DML_NO_SELECT, and/or QUERY_DCL. Запросы будут сохранены так, как они выполняются в БД в открытом виде. Логирование будет производиться даже в том случае, если запрос завершился неуспешно, например в результате синтаксической ошибки или отсутствия привилегий у пользователя.

События TABLE. События TABLE хранят в себе информация о таблицах, к которым пользователь обращался во время сессии. Без данного аудита, лог запроса показывает использованное представление, сохранённую процедуру или функцию без названия таблицы.

В Audit MariaDB Plugin предусмотрена функция избирательного аудита пользователей для событий QUERY и TABLE. Для событий CONNECT регистрируется активность всех пользователей.

В таблице 2 представлены основные конфигурационные настройки плагина, являющимися глобальными переменными в среде MariaDB.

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
| Глобальные переменные “Server audit” |  |  |  |

### Настройка аудита на источнике

#### Настройка syslog-демона

В зависимости от того, какой агент установлен в системе, ниже будут представлены инструкции как для rsyslog, так и для syslog-ng.

Проверить какой агент установлен, выполните команду:

```
systemctl status rsyslog
```

или

```
systemctl status syslog-ng
```

В случае, если в системе установлен rsyslog, добавьте следующие строки в конфигурационный файл /etc/rsyslog.conf.:

```
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
*.info;mail.none;authpriv.none;cron.none;local3.none;local6.none
/var/log/messages
authpriv.*;local3.debug;local6.* @connector_host # Для RHEL/CentOS, SLES11, SLES12
auth.*;authpriv.*;local3.debug;local6.* @connector_host  #для Debian
```

Перезапустите syslog-демон, выполнив команду:

```
 systemctl restart rsyslog
```

или

```
/etc/init.d/rsyslog
```

Если в системе используется syslon-ng, внесите следующие изменения в конфигурационный файл /etc/syslog-ng/syslog-ng.conf:

1. Закомментируйте 2 строки с фильтрами:

```
filter f_local
filter f_messages
```

1. Добавьте строки:

```
filter f_messages   { not facility(news, mail) and not filter(f_iptables, f_solar_siem); };
filter f_local      { facility(local0, local1, local2, local3, local4, local5, local6, local7) and not filter()f_solar_siem); };
filter  f_audit                     { facility(authpriv, auth, local6); };
filter f_bash                      { facility(local3) and level (debug); };
filter f_solar_siem                        { filter (f_audit, f_bash); }
destination d_SIEM    { udp("<connector_host>" port(514)); };
destination d_bash                           { file("/var/log/bash"); };
destination         d_audit                { file("/var/log/audit"); };
log { source(src); filter(f_solar_siem); destination(d_SIEM); };
log { source(src); filter(f_bash); destination(d_bash); };
log { source(src); filter(f_audit); destination(d_audit); };
```

Перезапустите syslog-демон, выполнив команду:

```
systemctl restart syslog-ng
```

#### Установка Audit MariaDB Plugin

Запустите консоль MariaDB и проверьте, что плагин Audit MariaDB присутствует в списке плагинов MariaDB. Для этого выполните команду отображения значения глобальной переменной 'plugin_dir' и зайдите в указанную директорию проверить наличие файла server_audit.

```
adm@debian10:~$ sudo mysql
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 41
Server version: 10.3.23-MariaDB-0+deb10u1 Debian 10
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
MariaDB [(none)]>
MariaDB [(none)]> SHOW GLOBAL VARIABLES LIKE 'plugin_dir';
+---------------+---------------------------------------------+
| Variable_name | Value                                       |
+---------------+---------------------------------------------+
| plugin_dir    | /usr/lib/x86_64-linux-gnu/mariadb19/plugin/ |
+---------------+---------------------------------------------+
adm@debian10:~$ ls /usr/lib/x86_64-linux-gnu/mariadb19/plugin/ | grep server_audit
server_audit.so
```

Установите плагин в консоли MariaDB, выполнив команду:

```
MariaDB [(none)]> INSTALL SONAME 'server_audit';
```

#### Конфигурирование Audit MariaDB Plugin

В зависимости от типа аудита, количество eps может значительно увеличиться. Поэтому аудит разделяется на основной и расширенный.

Основной аудит.

В данном случае настраивается аудит подключений к БД (Connect) и мониторинг запросов к БД (Query).

Для настройки аудита внесите следующие изменения в конфигурационный файл my.cnf (/etc/mysql/my.cnf или /etc/my.cnf):

```
[mysqld]
server_audit_logging=1
server_audit_events=connect,query
server_audit_output_type=SYSLOG
server_audit_syslog_facility=LOG_LOCAL6
```

После этого перезапустите службу MariaDB, выполнив команду:

```
sudo systemctl restart mariadb
```

Расширенный аудит.

В данном случае в добавок к Connect и Query аудитам добавляется аудит Table, при помощи которого логируются все изменения, происходящие в таблицах базы данных: чтение, запись, удаление и т.д. Данный аудит увеличивает количество событий в 3 раза, большая часть которых составляют события READ. Данный аудит необходим в случае, если требуется детальный мониторинг всех событий, происходящий в таблицах БД. Детальная фильтраций типов событий аудита Table не предусмотрена в MariaDB Community Edition. Данная функция доступа только в MariaDB Enterprise Edition.

Для настройки аудита внесите следующие изменения в конфигурационный файл my.cnf (/etc/mysql/my.cnf или /etc/my.cnf):

```
[mysqld]
server_audit_logging=1
server_audit_events=connect,query,table
server_audit_output_type=SYSLOG
server_audit_syslog_facility=LOG_LOCAL6
```

После этого перезапустите службу MariaDB, выполнив команду:

```
sudo systemctl restart mariadb
```

### Администрирование аудита на источнике

Проверьте статус плагина 'server_audit' в консоли MariaDB и убедитесь, что переменная server_audit_active в состоянии on, в server_audit_last_error отсутствуют ошибки.

```
MariaDB [(none)]> SHOW STATUS LIKE 'server_audit%';
+----------------------------+------------------+
| Variable_name              | Value            |
+----------------------------+------------------+
| Server_audit_active        | ON               |
| Server_audit_current_log   | [SYSLOG]         |
| Server_audit_last_error    |                  |
| Server_audit_writes_failed | 0                |
+----------------------------+------------------+
```

Проверьте статус глобальных переменных плагина, выполнив команду отображения значения глобальной переменной 'server_audit%'. Убедитесь, что уровни логирования выбраны те же, что и в конфигурационном файле my.cnf, output_type - SYSLOG, syslog facility - LOG_LOCAL6.

```
MariaDB [(none)]> SHOW GLOBAL VARIABLES LIKE 'server_audit%';
+-------------------------------+-----------------------+
| Variable_name                 | Value                 |
+-------------------------------+-----------------------+
| server_audit_events           | CONNECT,QUERY         |
| server_audit_excl_users       |                       |
| server_audit_file_path        | server_audit.log      |
| server_audit_file_rotate_now  | OFF                   |
| server_audit_file_rotate_size | 1000000               |
| server_audit_file_rotations   | 9                     |
| server_audit_incl_users       |                       |
| server_audit_logging          | ON                    |
| server_audit_mode             | 0                     |
| server_audit_output_type      | SYSLOG                |
| server_audit_query_log_limit  | 1024                  |
| server_audit_syslog_facility  | LOG_LOCAL6            |
| server_audit_syslog_ident     | mysql-server_auditing |
| server_audit_syslog_info      |                       |
| server_audit_syslog_priority  | LOG_INFO              |
+-------------------------------+-----------------------+
```

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Maria DB и агентом\коллектором SIEM необходимо разрешить доступ по 3306 TCP. От агента\коллектора SIEM к источнику событий.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес Maria DB | IP-адрес агент\коллектор SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие агент\коллектор SIEM  Maria DB. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «MariaDB — Unix» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://mariadb.com/kb/en/mariadb-audit-plugin/>
