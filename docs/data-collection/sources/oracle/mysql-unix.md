# MySQL — Unix — подключение к Solar SIEM и настройка аудита

## Введение

Данный документ описывает настройку подсистемы аудита базы данных (БД) MySQL на базе Unix-подобных систем и содержит рекомендованные настройки аудита для мониторинга, регистрации событий и расследования инцидентов ИБ.

БД MySQL имеет встроенный механизм регистрации событий, но он включен в состав Enterprise-версии БД. Встроенная возможность регистрировать события аудита в Community-версии отсутствует.

Для настройки регистрации событий аудита в Community-версии можно воспользоваться плагином “Audit log plugin”, который поставляется вместе с ПО Percona Server for MySQL. Данный плагин позволяет регистрировать события аудита в БД MySQL Community server.

Важно: Предложенный способ настройки аудита работает для версий MySQL 8.0.x и младше. Для версий 8.4.х и старше возможность настройки аудита сторонним ПО отсутствует.

## Требования для подключения MySQL к Solar SIEM

Для подключения MySQL к Solar SIEM необходимо выполнить следующие шаги:

- Настроить syslog-демон для передачи логов в SIEM.

- Настроить сетевое взаимодействие между хостом с MySQL и SIEM.

- Установить Audit log plugin из состава Percona Server.

- Подготовить конфигурационный файл MySQL.

- Проверить настройки аудита в MySQL.

- Подготовить SIEM для сбора событий от MySQL.

Настройка источника

### Общая информация по MySQL

MySQL – реляционная система управления базами данных. Разработку и поддержку MySQL осуществляет корпорация Oracle. MySQL имеет двойное лицензирование, то есть может распространяться как свободно, так и по коммерческой лицензии, которая включает в себя расширенную техническую поддержку и некоторые дополнительные возможности (в частности, встроенную подсистему аудита).

Для настройки подсистемы аудита можно использовать плагин Audit log plugin в составе Percona Server for MySQL. Данный плагин позиционируется разработчиками как альтернатива MySQL Enterprise Audit Log Plugin. Версия плагина соответствует версии используемой СУБД.

#### Подсистема аудита

В Percona Audit log plugin выделяются следующие группы аудита:

- ALL – фиксируются все события в БД.

- LOGINS – фиксируются только события аутентификации.

- QUERIES – фиксируются только запросы в БД.

- NONE – логирование отключено.

Также имеется возможность фильтровать активность путем внесения в исключения отдельных пользователей, баз данных и команд.

В таблице 1 представлены основные конфигурационные настройки плагина, являющиеся глобальными переменными в среде MySQL.

| Имя переменной | Назначение | Доступные значения | Значение по умолчанию |
| --- | --- | --- | --- |
| audit_log_strategy | Используется для определения принципов записи логов в файл. Применяется только при значении audit_log_handler = FILE | ASYNCHRONOUS – события записываются в буфер, не отбрасываются при его заполнении<br>PERFORMANCE – события записываются в буфер, отбрасываются при его заполнении<br>SEMISYNCHRONOUS – события записываются напрямую в файл, синхронизации при этом не осуществляется<br>SYNCHRONOUS – события записываются напрямую в файл, каждое событие при этом синхронизируется. | ASYNCHRONOUS |
| audit_log_file | Переменная используется для указания файла, в который будут заноситься события аудита | - | audit.log |
| audit_log_exclude_accounts | Переменная позволяет задать перечень пользователей, действия которых не попадут в логи. Если установлено значение переменной, переменная audit_log_include_accounts должна быть пустой | Список учетных записей, разделенных запятыми в формате user@host или 'user'@'host' | - |
| audit_log_format | В данной переменной задается формат хранения событий | OLD, NEW, JSON, CSV | OLD |
| audit_log_policy | Переменная управляет типами событий, которые записываются в журнал | ALL, LOGINS, QUERIES,NONE | ALL |
| audit_log_rotate_on_size | В переменной задается размер лог-файла, при достижении которого будет осуществляться ротация. | - | 0 (ротация не осуществляется) |
| audit_log_rotations | В переменной задается количество сохраняемых после ротации файлов. | - | 0 |
| audit_log_handler | Переменная указывается, куда должен быть отправлен лог | FILE – событие записывается в файл, указанный в переменной audit_log_file<br>SYSLOG – событие будет передано в syslog. | FILE |
| audit_log_syslog_ident | Задает поле ident в syslog (имя службы, генерирующей событие аудита) | - | percona-audit |
| audit_log_syslog_facility | Задает значение facility (тип события) для syslog. | LOG_USER, LOG_MAIL, LOG_DAEMON, LOG_AUTH, LOG_SYSLOG, LOG_LPR, LOG_NEWS, LOG_UUCP, LOG_CRON, LOG_AUTHPRIV, LOG_FTP, and LOG_LOCAL0–LOG_LOCAL7. | LOG_USER |
| audit_log_syslog_priority | Задает значение priority (важность события) для syslog. | LOG_EMERG, LOG_ALERT, LOG_CRIT, LOG_ERR, LOG_WARNING, LOG_NOTICE, LOG_INFO, LOG_DEBUG | LOG_INFO |

Глобальные переменные для настройки плагина

#### Возможные форматы записи событий

В переменной audit_log_format конфигурационного файла можно указать формат записи события.

Примеры логов в каждом из форматов (важно учитывать, что при передаче событий по syslog к ним могут добавляться заголовки syslog):

OLD

```
<AUDIT_RECORD
NAME="Query"
RECORD="3_2021-06-30T11:56:53"
TIMESTAMP="2021-06-30T11:57:14 UTC"
COMMAND_CLASS="select"
CONNECTION_ID="3"
STATUS="0"
SQLTEXT="select * from information_schema.PLUGINS where PLUGIN_NAME like '%audit%'"
USER="root[root] @ localhost []"
HOST="localhost"
OS_USER=""
IP=""
DB=""
/>
```

NEW

```
<AUDIT_RECORD>
<NAME>Query</NAME>
<RECORD>16684_2021-06-30T16:07:41</RECORD>
<TIMESTAMP>2021-06-30T16:08:06 UTC</TIMESTAMP>
<COMMAND_CLASS>select</COMMAND_CLASS>
<CONNECTION_ID>2</CONNECTION_ID>
<STATUS>0</STATUS>
<SQLTEXT>select id, holder from one</SQLTEXT>
<USER>root[root] @ localhost []</USER>
<HOST>localhost</HOST>
<OS_USER></OS_USER>
<IP></IP>
<DB></DB>
```

JSON

```
{"audit_record":{"name":"Query","record":"13149_2021-06-30T15:03:11","timestamp":"2021-06-30T15:07:58 UTC","command_class":"show_databases","connection_id":"2","status":0,"sqltext":"show databases","user":"root[root] @ localhost []","host":"localhost","os_user":"","ip":"","db":""}}
```

CSV

```
"Query","22567_2021-06-30T16:10:09","2021-06-30T16:19:00 UTC","select","2",0,"select count(*) from one","root[root] @ localhost []","localhost","","",""
```

### Настройка аудита MySQL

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

$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat<br>*.info;mail.none;authpriv.none;cron.none;local3.none;local6.none<br>/var/log/messages<br>authpriv.*;local3.debug;local6.* @connector_host # Для RHEL/CentOS, SLES11, SLES12<br>auth.*;authpriv.*;local3.debug;local6.* @connector_host  #для Debian

Перезапустите syslog-демон, выполнив команду:

```
systemctl restart rsyslog
```

или

```
/etc/init.d/rsyslog.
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

#### Установка Percona Audit Log Plugin

В первую очередь при установке плагина стоит проверить установленную версию MySQL. Настройка аудита плагином Percona возможна только для версий 8.0 или младше. В версиях 8.4 и старше возможность установки плагина audit_log.so на момент составления инструкции отсутствует.

Загрузите архив с бинарными файлами Percona Server версии, соответствующей установленной СУБД.

```
#wget https://downloads.percona.com/downloads/Percona-Server-8.0/Percona-Server-8.0.36-28/binary/tarball/Percona-Server-8.0.36-28-Linux.x86_64.glibc2.35.tar.gz
```

Затем извлеките файл плагина audit_log.so

```
#tar -tzf Percona-Server-8.0.36-28-Linux.x86_64.glibc2.35.tar.gz |grep audit_log.so
Percona-Server-8.0.36-28-Linux.x86_64.glibc2.35/lib/plugin/audit_log.so
#ls -al Percona-Server-8.0.36-28-Linux.x86_64.glibc2.35/lib/plugin/audit_log.so
-rw-r--r-- 1 root root 709696 Nov 20 12:16 Percona-Server-8.0.36-28-Linux.x86_64.glibc2.35/lib/plugin/audit_log.so
```

Проверьте адрес директории, в которой расположены плагины MySQL, проверьте, нет ли установленных ранее плагинов.

```
#mysql -u root -p
#show global variables like ‘plugin_dir’;
+---------------+------------------------+
| Variable_name | Value                  |
+---------------+------------------------+
| plugin_dir    | /usr/lib/mysql/plugin/ |
+---------------+------------------------+
#exit
#ls -l /usr/lib/mysql/plugin/audit*
ls: cannot access '/usr/lib/mysql/plugin/audit*': No such file or directory
```

Скопируйте плагин audit_log.so из состава Percona Server в директорию с плагинами.

```
#cp Percona-Server-8.0.36-28-Linux.x86_64.glibc2.35/lib/plugin/audit_log.so  /usr/lib/mysql/plugin/
#ls -al /usr/lib/mysql/plugin/audit_log.so
-rw-r--r-- 1 root root 699416 Jun 25 22:33 /usr/lib/mysql/plugin/audit_log.so
```

Установите плагин

```
#mysql -u root -p
Mysql>install plugin audit_log soname ‘audit_log.so’;
```

В случае возникновения ошибок при установке проверьте версии MySQL и Percona Server.

Проверьте корректность установки плагина

```
#mysql -u root -p
Mysql>select * from mysql.plugin;
+-----------+--------------+
| name      | dl           |
+-----------+--------------+
| audit_log | audit_log.so |
+-----------+--------------+
1 row in set (0.00 sec)
```

#### Конфигурирование Percona Audit Plugin

Настройка плагина осуществляется путем внесения изменений в конфигурационный файл /etc/mysql/my.cnf

После внесения изменений в конфигурационный файл требуется перезапуск демона mysql.

Пример конфигурации:

```
[mysqld]
audit_log_policy=ALL
audit_log_format=JSON
audit_log_handler=SYSLOG
audit_log_syslog_facility=LOG_LOCAL6
audit_log_syslog_priority=LOG_INFO
audit_log_syslog_ident=mysql
plugin_dir=/usr/lib/mysql/plugin/
plugin-load=audit_log.so
```

Переменная audit_log_policy определяет, какие события будут попадать в лог. К примеру, если требуется исключительно аудит подключений к БД, целесообразно выставить значение данной переменной “LOGINS”. Однако, если требуется аудит подключений и запросов, следует выставить значение ALL.

#### Фильтрация событий аудита

Плагин Percona Audit позволяет настраивать регистрацию отдельных событий при помощи фильтров 3 типов: фильтр по пользователю, фильтр по команде MySQL, фильтр по БД.

Фильтр по пользователю

Фильтрация по пользователю осуществляется добавлением 2 глобальных переменных MySQL: audit_log_include_accounts и audit_log_exclude_accounts, которые задают, какие учетные записи будут включены или исключены из аудита.

Одна из переменных может включать список пользователей, для которых применяется фильтр (include – аудит осуществляется только для пользователей из списка, exclude – аудит осуществляется для всех пользователей, кроме перечисленных в списке). Имена пользователей в списке должны разделяться запятыми. При заполнении одной из переменных списком пользователей, вторая переменная должна быть пустой. Попытка заполнения переменной при наличии списка пользователей в другой переменной приведет к ошибке.

Пример фильтра:

```
mysql> SET GLOBAL audit_log_exclude_accounts = 'user1@localhost,root@localhost';
Query OK, 0 rows affected (0.00 sec)
mysql> SELECT @@audit_log_exclude_accounts; ##выведет содержимое списка
+------------------------------+
| @@audit_log_exclude_accounts |
+------------------------------+
| user1@localhost              |
| root@localhost               |
+------------------------------+
2 rows in set (0.00 sec)
```

Фильтр по команде MySQL

Фильтрация осуществляется добавлением глобальных переменных audit_log_include_commands и audit_log_exclude_commands.

Одна из переменных может содержать список команд, которые будут включены или исключены из аудита. При этом вторая переменная должна быть пустой. Одновременной заполнение обеих переменных приведет к ошибке. Если обе переменные будут содержать NULL, логироваться будут все вводимые команды.

Пример фильтра:

```
mysql> SET GLOBAL audit_log_include_commands= 'set_option,create_db';
mysql> CREATE DATABASE sample;
```

В результате в журнал будет добавлена запись:

```
<AUDIT_RECORD>
<NAME>Query</NAME>
<RECORD>24320_2021-06-30T17:44:46</RECORD>
<TIMESTAMP>2021-06-30T17:45:16 UTC</TIMESTAMP>
<COMMAND_CLASS>create_db</COMMAND_CLASS>
<CONNECTION_ID>2</CONNECTION_ID>
<STATUS>0</STATUS>
<SQLTEXT>CREATE DATABASE sample</SQLTEXT>
<USER>root[root] @ localhost []</USER>
<HOST>localhost</HOST>
<OS_USER></OS_USER>
<IP></IP>
<DB></DB>
</AUDIT_RECORD>
```

Посмотреть доступные типы команд для фильтрации можно следующим образом:

```
mysql> SELECT name FROM performance_schema.setup_instruments WHERE name LIKE "statement/sql/%" ORDER BY name;
```

Фильтр по базе данных

Фильтрация по БД осуществляется добавлением глобальных переменных audit_log_include_databases и audit_log_exclude_databases.

Заполнена может быть только одна из двух переменных, попытка добавления значения в переменную при непустом значении другой переменной, приведет к ошибке.

Если выполняемый запрос относится к БД, перечисленной в audit_log_include_databases, запрос будет залогирован. Если запрос относится к БД из списка audit_log_exclude_databases, запрос не будет залогирован.

При этом запросы CREATE TABLE логируются всегда.

Пример фильтра:

```
mysql> SET GLOBAL audit_log_exclude_databases = 'test,mysql,db1';
```

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий MySQL сервера и агентом\коллектором SIEM необходимо разрешить доступ по 514 UDP. От источника событий к агенту\коллектору SIEM.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес MySQL сервера | IP-адрес агент\коллектор SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие MySQL сервера  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «MySQL — Unix» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://docs.percona.com/percona-server/8.0/audit-log-plugin.html>
