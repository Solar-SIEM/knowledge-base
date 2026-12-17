# Postgres Pro Standard 16 — pg_proaudit — подключение к Solar SIEM и настройка аудита

## Введение

PostgreSQL — свободная объектно-реляционная система управления базами данных (СУБД). Существует в реализациях для множества UNIX-подобных платформ, включая AIX, различные BSD-системы, HP-UX, IRIX, Linux, macOS,, а также для Microsoft Windows.

Сильными сторонами PostgreSQL считаются:

Высокопроизводительные и надёжные механизмы транзакций и репликации.

Расширяемая система встроенных языков программирования.

Наследование.

Возможность индексирования геометрических (в частности, географических) объектов и наличие базирующегося на ней расширения PostGIS.

Встроенная поддержка слабоструктурированных данных в формате JSON с возможностью их индексации.

Расширяемость (возможность создавать новые типы данных, типы индексов, языки программирования, модули расширения, подключать любые внешние источники данных).

В инструкции описаны настройки подсистемы аудита Postgres Pro Standard 16 для сбора и анализа событий в Solar SIEM.

## Требования для подключения Postgres Pro Standard 16 к Solar SIEM

Для подключения Postgres Pro Standard 16 к Solar SIEM необходимо выполнить требования:

- Произвести базовую или расширенную настройку логирования.

- Произвести настройку syslog-демона (для Linux).

- Проверить сетевое взаимодействие агента SIEM c хостом на котором установлен PostgreSQL.

## Инструкция по настройке Postgres Pro Standard 16

### Общая информация по источнику

Настройка аудита PostgreSQL может производится с использованием базового аудита или с использованием расширенного аудита pg_proaudit.

#### Подсистема аудита, её возможности

С помощью настройки аудита производится отслеживание следующих видов событий:

- AUTHENTICATE - успешные аутентификации.

- AUTHENTICATE_FAILED - неуспешные аутентификации.

- ALTER ROLE - изменение параметров роли.

- DROP ROLE - удаление роли.

- CREATE ROLE - создание ролей.

- GRANT - назначение прав.

- REVOKE - отзыв прав.

- SELECT - извлечение данных из базы данных.

- DELETE - удаление данных из базы данных.

- SET - изменение параметров выполнения.

- TRUNCATE - очищение таблицы

- ALTER TABLE - изменение таблицы (добавление, удаление, изменение).

- ALTER DABABASE - изменение базы данных (добавление, удаление, изменение).

- ALTER POLICY - изменение политик безопасности

- ALTER DEFAULT PRIVILEGES - изменение привилегий пользователей

- ALTER GROUP - изменение групп (создание, удаление, изменение)

- DROP DABABASE - удаление базы данных.

- DROP TABLE - удаление таблиц.

- COMMAND - выполнение команд.

- Ошибки различного рода, в том числе неуспешный доступ к БД, выполнение неверных запросов.

- Внесение информации в таблицы.

### Базовая настройка аудита

1. Найдите конфигурационный файл postgres.conf. Для этого в командной строке PostgresSQL выполните команды:

```
sudo -su postgres
psql
show data_directory;
```

В ответе будет указано расположение конфигурационного файла (см. Рисунок 1):

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ad08772f62.png)

Рисунок 1

Стандартное расположение:

```
/var/lib/pgpro/std-16/data/postgresql.conf
```

1. Создайте резервную копию данного файла. Для создания копии перейдите в директорию с файлом:

```
cd /var/lib/pgpro/std-16/data/
```

и введите команду:

```
cp postgresql.conf postgresql_copy.conf
```

Резервная копия создана.

1. Откройте файл конфига, лучше всего использовать утилиту nano, а именно, ввести команду под УЗ суперпользователя (root):

```
sudo nano /var/lib/pgpro/std-16/data/postgresql.conf
```

Замените имеющиеся значения в файле конфига на указанные ниже:

```
log_destination = 'syslog'
syslog_facility = 'LOCAL6'
syslog_ident = 'Postgres'
syslog_sequence_numbers = on
syslog_split_messages = off
lc_messages = 'en_US.UTF-8'
log_checkpoints = off
log_connections = on
log_disconnections = on
log_duration = off
log_error_verbosity = default
log_hostname = on
log_min_error_statement = info
log_min_messages = info
log_statement = 'mod'
logging_collector = off
log_line_prefix = '%m|%a|%d|%p|%r|%i|%u| %e '
```

1. Из этого же конфига удалите или закомментируйте параметр:

```
#client_min_messages = log
```

1. Проверьте, что служба PostgreSQL находится в состоянии enable (см. Рисунок 2):

```
sudo systemctl status postgrespro-std-16.service
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/87e95a4e78.png)

Рисунок 2

1. Если служба не находится в состоянии enable, включите её с помощью команды:

```
sudo systemctl enable postgrespro-std-16.service
```

1. Перезапустите службу PostgreSQL при помощи команды:

```
sudo systemctl restart postgrespro-std-16.service
```

Настройка базового аудита завершена. Произведите настройку syslog-демона. (пункт 3.4 Настройка syslog-демона для взаимодействия с SIEM).

### Настройка аудита с использованием плагина pg_proaudit

Расширение pg_proaudit включено в состав Postgres Pro Standard как стандартное расширение.

1. Чтобы задействовать pg_proaudit, откройте файл /var/lib/pgpro/std-16/data/postgresql.conf командой:

```
sudo nano /var/lib/pgpro/std-16/data/postgresql.conf
```

1. Замените имеющиеся значения в файле конфига на:

```
shared_preload_libraries = 'pg_proaudit'
pg_proaudit.log_destination = ‘syslog’
pg_proaudit.log_catalog_access = off
pg_proaudit.log_command_text = on
syslog_facility = ‘LOCAL6’
syslog_ident = ‘Postgres’
log_statement = ‘none’
```

1. Перезагрузите сервер базы данных для применения изменений командой:

```
sudo systemctl restart postgrespro-std-16.service
```

1. Чтобы убедиться, что библиотека pg_proaudit установлена правильно, выполните следующие команды:

```
sudo -su postgres
psql
show shared_preload_libraries;
```

В ответе будет указано значение shared_preload_libraries (см. Рисунок 3):

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ff0e776611.png)

Рисунок 3

1. В каждой базе данных, для которой должны регистрироваться события безопасности, создайте расширение pg_proaudit, выполнив следующий запрос:

```
create extension pg_proaudit;
```

> Примечание:

> \l – вывести список БД

> \c имя_базы_данных – смена БД

1. Проверьте, что установлена функция

```
SELECT * FROM pg_available_extensions WHERE name = 'pg_proaudit';
```

1. После этого требуется в каждой базе данных настроить правила аудита:

> Примечание – Каждая команда соответствует виду события, которой планируете отслеживать. Описание видов событий приведено в п.3.1.1 настоящей инструкции. Перечень возможных сценариев для событий приведён в приложении 1.

```
SELECT pg_proaudit_set_rule(current_database(), 'AUTHENTICATE', null, null, null, 'All authentication attempts in current database');
SELECT pg_proaudit_set_rule(current_database(), 'AUTHENTICATE_FAILED', null, null, null, 'Failed authentication attempts in current database');
SELECT pg_proaudit_set_rule(current_database(), 'CREATE ROLE', null, null, null, 'Creation of new roles in current database');
SELECT pg_proaudit_set_rule(current_database(), 'ALTER ROLE', null, null, null, 'Modification of existing roles in current database');
SELECT pg_proaudit_set_rule(null,  'ALTER ROLE',  null,  null,  null,  'CRITICAL: Monitoring all role/user modifications cluster-wide');
SELECT pg_proaudit_set_rule(current_database(), 'GRANT', null, null, null, 'All GRANT operations in current database');
SELECT pg_proaudit_set_rule(current_database(), 'REVOKE', null, null, null, 'All REVOKE operations in current database');
SELECT pg_proaudit_set_rule(current_database(), 'SET', null, null, 'parameter LIKE ''%password%''', 'Changes to password-related parameters in current database');
SELECT pg_proaudit_set_rule( null,  'ALTER ROLE',  null,  null,  'command_text LIKE ''%PASSWORD%''',  'SECURITY ALERT: Password change attempt');
SELECT pg_proaudit_set_rule(current_database(), 'ALL', null, 'public.users', null, 'All operations on users table in current database');
SELECT pg_proaudit_set_rule(current_database(), 'ALTER TABLE', 'financial_data', null, null, 'Structural changes to financial_data table');
'financial_data' – пример
SELECT pg_proaudit_set_rule(current_database(), 'TRUNCATE', null, null, null, 'All TRUNCATE operations in current database');
SELECT pg_proaudit_set_rule(current_database(), 'DROP TABLE', null, null, null, 'Monitoring all DROP TABLE operations in current database');
SELECT pg_proaudit_set_rule(null, 'DROP DATABASE', null, null, null, 'CRITICAL: Monitoring all DROP DATABASE operations on server');
SELECT pg_proaudit_set_rule(current_database(), 'COMMAND', null, null, 'command_text LIKE ''%dump%''', 'Monitoring explicit dump commands');
SELECT pg_proaudit_set_rule(current_database(), 'COMMAND', null, null, 'command_text LIKE ''%export%''', 'Monitoring explicit export commands');
SELECT pg_proaudit_set_rule(current_database(), 'COPY', null, null, null, 'All COPY operations in current database');
SELECT pg_proaudit_set_rule(current_database(),  'ALTER DEFAULT PRIVILEGES',  null,  null,  null,  'SECURITY: Default privileges modification in current database');
SELECT pg_proaudit_set_rule( current_database(), 'ALTER POLICY',  null,  null,  null,  'SECURITY: Row-Level Security policy modification');
SELECT pg_proaudit_set_rule(null,  'ALTER GROUP',  null,  null,  null,  'SECURITY: Group membership modifications');
```

1. Проверьте, что все правила применились, командой:

```
SELECT * FROM pg_proaudit_settings;
```

1. Сохраните настройки pg_proaudit командой:

```
select pg_proaudit_save();
```

> Примечание

> Может возникнуть следующая ошибка:

> ERROR:  could not open file "/var/lib/pgpro/std-16/data/pg_proaudit.conf": Permission denied

> При ее возникновении смените владельца файла с root на пользователя postgres командой:

> sudo chown postges /var/lib/pgpro/std-16/data/pg_proaudit.conf

> Если не сохранить настройки pg_proaudit, то они будут работать до первой остановки сервера.

Настройка pg_proaudit завершена. Произведите настройку syslog-демона. (п.3.4 Настоящей инструкции).

### Настройка syslog-демона для взаимодействия с SIEM

> Примечание:

> 1. В случае если ранее на хосте, на котором расположен PostgreSQL была произведена или планируется настройка аудита OC, следует использовать настройку согласно п.3.4.1 Настоящей инструкции.

> 2. Если ранее настройка не производилась и не планируется производить настройку аудита ОС, тогда следует использовать настройку согласно п.3.4.2 Настоящей инструкции

#### Настройка отправки событий аудита OC и PostgreSQL

Настройка syslog-демона для PostreSQL аналогична настройке syslog-демона для отправки аудита OC.

В зависимости от используемого syslog-демона настройки могут отличаться. Для определения используемого syslog-демона выполните команду:

```
rpm -qa *syslog*
```

В данной инструкции мы рассмотрим процесс установки и настройки rsyslog.

1. Определить статус установки службы rsyslogd командой (см. Рисунок 4):

```
sudo systemctl status rsyslog
```

1. На экране появится сообщение об ошибке или версия установленной службы.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/32432352fb.png)

Рисунок 4

1. Если появилось сообщение об ошибке, установите пакет rsyslog командой:

```
yum install rsyslog
```

1. После установки службы rsyslog, включить командой:

```
sudo systemctl enable rsyslog.d
```

1. Проверьте наличие пакетов rsyslog-journal и rsyslog-classic командами:

```
sudo apt-get status rsyslog-journal
sudo apt-get status rsyslog-classic
```

1. Если пакеты установлены, удалите их командами:

```
sudo apt-get remove rsyslog-journal
sudo apt-get remove rsyslog-classic
```

1. Проверьте какие файлы есть в каталоге /etc/rsyslog.d/ командой:

```
ls /etc/rsyslog.d/
```

1. Удалите из каталога /etc/rsyslog.d/ все файлы кроме 00_common.conf командой:

```
rm -f название_файла
```

1. В директории /etc/rsyslog.d/ откройте файл 00_common.conf с помощью nano:

```
nano /etc/rsyslog.d/00_common.conf
```

1. Закомментируйте загрузку модуля "imjournal":

```
#module(load="imjournal")
```

1. В случае отсутствия модуля "imuxsock" в том же конфиге, добавьте строку:

```
 module(load="imuxsock")
```

1. Создайте в директории /etc/rsyslog.d/ файл siem.conf  с помощью команды:

```
touch /etc/rsyslog.d/siem.conf
```

1. со следующим содержимым:

```
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
*.info;mail.none;authpriv.none;cron.none;local3.none;local6.none /var/log/messages
auth.*;authpriv.*;local3.debug;local6.*;local0.* @адрес агента:порт
#If $programname contains 'Postgres' then @адрес агента:порт
```

1. Перезапустите измененные службы командами:

```
sudo systemctl restart postgrespro-std-16.service
sudo service auditd restart
sudo systemctl restart rsyslog
```

1. Убедиться, что статус служб – Active, командами (см. Рисунок 5):

```
sudo systemctl status rsyslog
sudo systemctl status auditd.service
sudo systemctl status postgrespro-std-16.service
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/cc41885fa5.png)

Рисунок 5

1. Если службы в статусе inactive, произвести запуск командами:

```
sudo systemctl start rsyslog
sudo systemctl start auditd.service
sudo systemctl start postgrespro-std-16.service
```

1. Перезагрузить хост командой:

```
sudo systemctl reboot
```

1. Отправка событий настроена.

#### Настройка отправки событий аудита PostgreSQL

1. Определить статус установки службы rsyslogd командой (см. Рисунок 6):

На экране появится сообщение об ошибке или версия установленной службы.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/32432352fb.png)

Рисунок 6

1. Если появилось сообщение об ошибке, установите пакет rsyslog командой:

```
yum install rsyslog
```

1. После установки службы rsyslog, включить командой:

```
sudo systemctl enable rsyslog.d
```

1. Создать в директории /etc/rsyslog.d/ файл siem.conf со следующим содержимым:

```
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
If $programname contains 'Postgres' then @адрес агента:порт
```

1. Перезапустить службы командами:

```
sudo systemctl restart postgrespro-std-16.service
sudo service auditd restart
sudo systemctl restart rsyslog
```

1. Убедиться, что статус служб – Active, командами (см. Рисунок 7):

```
sudo systemctl status rsyslog
sudo systemctl status auditd.service
sudo systemctl status postgrespro-std-16.service
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/cc41885fa5.png)

Рисунок 7

1. Если службы в статусе inactive, произвести запуск командами:

```
sudo systemctl start rsyslog
sudo systemctl start auditd.service
sudo systemctl start postgrespro-std-16.service
```

1. Перезагрузить хост командой:

```
sudo systemctl reboot
```

1. Отправка событий настроена.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Postgresql и коллектором SIEM необходимо разрешить доступ по UDP\514 или TCP\1468 от источника событий к коллектору SIEM.

Таблица 1

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес Postgresql | IP-адрес коллектора SIEM | 514 (UDP)\1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие от Postgresql  до коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «Postgres Pro Standard 16 — pg_proaudit» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://postgrespro.ru/docs/postgrespro/16/pg-proaudit>
- <https://postgrespro.ru/docs/postgrespro/current/runtime-config>
- <https://postgrespro.ru/docs/postgrespro/16/runtime-config-logging>

## Приложение 1

Возможное использование видов событий в существующих сценариях

> Внимание!

> В текущей реализации сценариев, данные виды событий не поддерживаются. Требуется разработка необходимого контента.

| Правила аудита | Потенциальные сценарии |
| --- | --- |
| SELECT pg_proaudit_set_rule(current_database(), 'AUTHENTICATE', null, null, null, 'All authentication attempts in current database');<br>SELECT pg_proaudit_set_rule(current_database(), 'AUTHENTICATE_FAILED', null, null, null, 'Failed authentication attempts in current database'); | solar_siem_Auth_001 Отсутствие в профиле аутентификации<br>solar_siem_Auth_003 Успешная аутентификация под встроенной УЗ администратора<br>solar_siem_Auth_004 Успешная аутентификация в нерабочее время<br>solar_siem_Auth_006 Отклонение от профиля использования служебных УЗ<br>solar_siem_Auth_009 Успешная аутентификация в нерабочее время под критичной УЗ<br>solar_siem_Auth_012 Отсутствие в профиле аутентификации критичной УЗ<br>solar_siem_BF_000 Попытка подбора пароля<br>solar_siem_BF_001 Попытка подбора пароля для критичных УЗ<br>solar_siem_BF_002 Попытка подбора пароля на критичных системах<br>solar_siem_BF_004 Успешная аутентификация после брутфорса |
| SELECT pg_proaudit_set_rule(current_database(), 'CREATE ROLE', null, null, null, 'Creation of new roles in current database');<br>SELECT pg_proaudit_set_rule(current_database(), 'ALTER ROLE', null, null, null, 'Modification of existing roles in current database');<br> -- null означает все базы данных<br>SELECT pg_proaudit_set_rule(null,  'ALTER ROLE',  null,  null,  null,  'CRITICAL: Monitoring all role/user modifications cluster-wide'); | solar_siem_UM_005 Смена пароля для критичного пользователя<br>solar_siem_UM_017 Смена пароля для критичной УЗ в нерабочее время<br>solar_siem_UM_023 Добавление критичной роли для учетной записи<br>solar_siem_UM_028 Создание пользователя с правами root |
| SELECT pg_proaudit_set_rule(current_database(), 'GRANT', null, null, null, 'All GRANT operations in current database');<br>SELECT pg_proaudit_set_rule(current_database(), 'REVOKE', null, null, null, 'All REVOKE operations in current database'); | solar_siem_AC_001 Изменение прав доступа для критичного объекта |
| SELECT pg_proaudit_set_rule(current_database(), 'SET', null, null, 'parameter LIKE ''%password%''', 'Changes to password-related parameters in current database');<br>SELECT pg_proaudit_set_rule( null,  'ALTER ROLE',  null,  null,  'command_text LIKE ''%PASSWORD%''',  'SECURITY ALERT: Password change attempt'); | solar_siem_UM_005 Смена пароля для критичного пользователя |
| SELECT pg_proaudit_set_rule(current_database(), 'ALL', null, 'public.users', null, 'All operations on users table in current database'); | Сделать сценарий: доступ к критичной таблице<br>'public.users' – пример таблицы, уточните название у администратора БД, важно использование схемы с точным указанием на таблицу |
| SELECT pg_proaudit_set_rule(current_database(), 'ALTER TABLE', 'financial_data', null, null, 'Structural changes to financial_data table'); | Сделать сценарий: изменение критичной таблицы<br>'financial_data' – пример таблицы, уточните название у администратора БД |
| SELECT pg_proaudit_set_rule(current_database(), 'TRUNCATE', null, null, null, 'All TRUNCATE operations in current database');<br>SELECT pg_proaudit_set_rule(current_database(), 'DROP TABLE', null, null, null, 'Monitoring all DROP TABLE operations in current database');<br>SELECT pg_proaudit_set_rule(null, 'DROP DATABASE', null, null, null, 'CRITICAL: Monitoring all DROP DATABASE operations on server'); | solar_siem_DB_006 Удаление критичного объекта БД<br>Первый параметр null означает все базы данных |
| SELECT pg_proaudit_set_rule(current_database(), 'COMMAND', null, null, 'command_text LIKE ''%dump%''', 'Monitoring explicit dump commands');<br>SELECT pg_proaudit_set_rule(current_database(), 'COMMAND', null, null, 'command_text LIKE ''%export%''', 'Monitoring explicit export commands');<br>SELECT pg_proaudit_set_rule(current_database(), 'COPY', null, null, null, 'All COPY operations in current database'); | solar_siem_DB_003 Создание дампа базы данных<br>Отдельного события вида DROP_DATABASE нет, поэтому сделано на основе команд |
| SELECT pg_proaudit_set_rule(current_database(),  'ALTER DEFAULT PRIVILEGES',  null,  null,  null,  'SECURITY: Default privileges modification in current database'); | solar_siem_UM_012 Временное повышение привилегий пользователя |
| SELECT pg_proaudit_set_rule( current_database(), 'ALTER POLICY',  null,  null,  null,  'SECURITY: Row-Level Security policy modification'); | BSPB_SPCH_001 Изменение политики безопасности |
| SELECT pg_proaudit_set_rule(null,  'ALTER GROUP',  null,  null,  null,  'SECURITY: Group membership modifications'); | solar_siem_UM_016 Удаление критичной группы<br>solar_siem_UM_026 Удаление группы на критичном хосте<br>solar_siem_UM_027 Создание группы на критичном хосте |
