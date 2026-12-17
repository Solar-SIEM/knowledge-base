# Security Center Linux 14 — подключение к Solar SIEM и настройка аудита

## Введение

Kaspersky Security Center for Linux 14 — дистрибутив предназначен для развертывания и управления защитой устройств с операционной системой Linux с помощью Сервера администрирования на базе Linux в соответствии с требованиями чистых сред Linux.

В инструкции описаны настройки подсистемы аудита Kaspersky Security Center for Linux 14 для сбора и анализа событий в Solar SIEM.

## Требования для подключения к Solar SIEM

Для подключения Kaspersky Security Center for Linux 14 к Solar SIEM необходимо выполнить требования:

- Создать учетную запись и выдать необходимых привилегий для работы агента SIEM с БД.

- Настроить сетевое взаимодействие агента SIEM c БД.

- Настроить аудит событий Kaspersky Endpoint Security.

- Настроить аудит событий подключаемых устройств в политике для Kaspersky Endpoint Security.

- Настроить параметры защиты от файловых угроз для Kaspersky Endpoint Security.

- Настроить аудит событий Агента администрирования Kaspersky Security Center.

- Настроить аудит событий Сервера администрирования Kaspersky Security Center.

## Настройка БД и сетевого взаимодействия.

### Создание учетной записи и выдача необходимых привилегий для работы агента SIEM с БД.

Для чтения событий аудита Kaspersky Security Center for Linux 14 коллектору нужна учётная запись с доступом к данным аудита в БД.

Important! Важно! Посмотреть имя БД можно в разделе Информация об используемой базе данных в Kaspersky Security Center Linux.

- Нажмите на значок параметров () рядом с именем Сервера администрирования. Откроется окно свойств Сервера администрирования.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/5109bd887a.png)

- На закладке Общие выберите раздел Информация об используемой базе данных.

Имя базы данных указано в поле Имя базы данных. Используйте это имя базы данных для подключения и обращения к базе данных в ваших SQL-запросах.

- Поддерживаются следующие СУБД:

- MySQL

- MariaDB

- PostgreSQL

Important! Важно! Актуальные версии БД и разрядность можно посмотреть на официальной странице Kaspersky (https://support.kaspersky.com/KSCLinux/14.2/ru-RU/96255.htm).

- Подключитесь к серверу БД и войдите в консоль СУБД из-под привилегированного пользователя. В зависимости от конфигурации сервера пользователю может потребоваться ввести свой пароль для подключения.

Например:<br>
В СУБД MariaDB используя команду: mysql -u [имя пользователя] -p[пароль]

- Для вывода списка имен баз данных на сервере БД используйте соответствующую команду в зависимости вендора СУБД.

Например:<br>
В СУБД MariaDB используя команду: SHOW DATABASES (Рис. 1)

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ab04369743.png)

Рис. 1

- Создать учетную запись в СУБД с правом на чтение БД источника. (Данные этой учетной записи нужно указать при добавлении учетной записи в SIEM.)

Например:<br>
В СУБД MariaDB используя команду: CREATE USER 'имя_пользователя'@'ip_агента_siem' IDENTIFIED BY 'указать_пароль';

- Назначить для созданной учетной записи права на чтение БД.

Например:<br>
В СУБД MariaDB используя команду: GRANT SELECT,SHOW VIEW ON kav.* TO 'имя_пользователя'@'ip_агента_siem';

FLUSH PRIVILEGES;<br>
где, kav это имя БД.

- Чтобы убедиться в создании УЗ, а также посмотреть список существующих удаленных пользователей введите соответствующую команду в зависимости вендора СУБД.

Например:<br>
В СУБД MariaDB используя команду: SELECT User, Host FROM mysql.user WHERE Host <> 'localhost';

В списке пользователей БД появится созданная учетная запись, где host это IP агента SIEM (Рис. 2).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/4bcba0280b.png)

Рис. 2

- Настройка учетной записи в СУБД закончена.

### Настройка сетевого взаимодействия агента SIEM c БД.

Настройку источника нужно выполнять от имени учетной записи, имеющей права администратора ОС.

Внимание!<br>
При использовании на узле источника межсетевого экрана требуется настроить в нем правила, разрешающие внешние подключения к используемым портам TCP/IP.

Например:<br>
Для подключения к СУБД MariaDB по умолчанию используется порт TCP 3306.

По умолчанию база данных принимает только локальные подключения, поэтому нужно настроить СУБД так, чтобы она принимала удаленные подключения.

- В конфигурационом файле, контролирующем работу сервера базы данных в зависимости от вендора СУБД, необходимо изменить параметры удаленного подключения.

Например:<br>
Для просмотра какой конфигурационный файл используется в СУБД MariaDB, выполните команду в терминале OC: mysqld --help –verbose

- Открыть конфигурационный файл любым редактором, например nano, из-под привилегированного пользователя.

Например:

Для СУБД MariaDB открыть конфигурационный файл с помощью команды - nano /etc/my.cnf.d/server.cnf

Для примера в команде указан конфигурационный файл, используемый в ОС AltLinux, он может различаться от вашего имени и пути.

- Выполнить рекомендации вендора в зависимости от СУБД по настройке удаленного подключения.

Например:

Для СУБД MariaDB убедиться, что в конфигурационном файле закомментированы строчки (Рис. 3):

#skip-networking

#bind-address

В конец файла добавить строчки (Рис. 4):

skip-networking=0

skip-bind-address

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/a3f11ac8a1.png)

Рис. 3

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/a81432d776.png)

Рис. 4

- Сохранить конфигурационный файл и перезапустите демон СУБД.

Например:

Для СУБД MariaDB с помощью команды: systemctl restart mariadb

- Настройка сетевого взаимодействия закончена.

## Настройка аудита Kaspersky Security Center for Linux 14

### Настройка аудита событий Kaspersky Endpoint Security.

Настройка аудита событий выполняется в свойствах политики Kaspersky Endpoint Security путем установки параметров в разделе Настройка событий.

Перейдите на вкладку Настройка событий.

- Установите для всех существующих типов событий значение времени хранения 5 дней (Рис. 5-8).

Important! Важно! Указан минимальный рекомендуемый срок хранения. Если по каким-то типам событий аудита в организации установлен больший срок хранения событий, то не изменяйте его. В зависимости от используемых компонентов KES количество генерируемых событий может быть значительным по определённым типам событий. В таких случаях возможно уменьшить срок хранения таких событий до 1 дня.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/16a6395f4e.png)

Рис. 5

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/eb1bcd8a1b.png)

Рис. 6

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/dd09ea4681.png)

Рис. 7

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/d7cc98af66.png)

Рис. 8

- В свойствах политик Агента администрирования в разделе Параметры Хранилища отметьте все пункты (Рис. 9):

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/2a82aa5b77.png)

Рис. 9

### Настройка аудита событий подключаемых устройств в политике для Kaspersky Endpoint Security.

- Включите модуль Контроль устройств (не забудьте установить «замочек» напротив включения модуля).

- Укажите «Доступ» для каждого типа устройства (Рис. 10) в «Разрешать» или «Запрещать» в зависимости от политики безопасности в организации («Зависит от шины подключения» - не работает) в разделе Правила доступа к устройству (Рис. 11).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/512d281a2f.png)

Рис. 10

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6e2ad82c55.png)

Рис. 11

### Настройка параметров защиты от файловых угроз для Kaspersky Endpoint Security.

В разделе Параметры Защиты от файловых угроз отметьте следующие пункты, а также действия и «закройте замок» (Рис. 12).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b75dee4dcf.png)

Рис. 12

### Настройка аудита событий Агента администрирования Kaspersky Security Center.

Настройка аудита событий выполняется путем установки параметров в разделах Настройка событий.

- Откройте Агента администрирования Kaspersky Security Center и перейдите на вкладку Настройка событий.

- Установите для всех существующих типов событий значение времени хранения в соответствии с таблицей (Табл. 1).

Important! Важно! Указан минимальный рекомендуемый срок хранения. Если по каким-то типам событий аудита в организации установлен больший срок хранения событий, то не изменяйте его. В зависимости от используемых компонентов KES количество генерируемых событий может быть значительным по определённым типам событий. В таких случаях возможно уменьшить срок хранения таких событий до 1 дня.

| Тип события* | Значение* |
| --- | --- |
| Отказ функционирования |  |
| Все события | На сервере администрирования в течение (дней): 30 |
| Предупреждение |  |
| Все события | На сервере администрирования в течение (дней): 30 |
| Информационное сообщение |  |
| Все события | На сервере администрирования в течение (дней): 30 |

Табл. 1

- В разделе Параметры программы -- Хранилища отметьте все пункты и «закройте замок» (Рис. 13)

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/3307782075.png)

Рис. 13

### Настройка аудита событий Сервера администрирования Kaspersky Security Center.

Настройка аудита событий выполняется путем установки параметров в свойствах сервера администрирования в разделе Настройка событий.

- Откройте свойства сервера администрирования Kaspersky Security Center и перейдите на вкладку Настройка событий (Рис. 14-15).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/8012897116.png)

Рис. 14

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/68853e255a.png)

Рис. 15

- Установите для всех существующих типов событий значение времени хранения в соответствии с таблицей (Табл. 2).

Important! Важно! Указан минимальный рекомендуемый срок хранения. Если по каким-то типам событий аудита в организации установлен больший срок хранения событий, то не изменяйте его. В зависимости от используемых компонентов KES количество генерируемых событий может быть значительным по определённым типам событий. В таких случаях возможно уменьшить срок хранения таких событий до 1 дня.

| Тип события * | Значение* |
| --- | --- |
| Критическое |  |
| Все события | На сервере администрирования в течение (дней): 180 |
| Отказ функционирования |  |
| Все события | На сервере администрирования в течение (дней): 180 |
| Предупреждение |  |
| Лицензионное ограничение превышено | На сервере администрирования в течение (дней): 90 |
| Устройство долго не проявляет активности в сети | На сервере администрирования в течение (дней): 90 |
| Конфликт имен устройств | На сервере администрирования в течение (дней): 90 |
| Информационное сообщение |  |
| Все события | На сервере администрирования в течение (дней): 30 |

Табл. 2

- Настройка аудита закончена.

## Подготовка Solar SIEM

### Опрос базы данных

1. Для «Security Center Linux 14» определите таблицу или представление аудита в MySQL или PostgreSQL. Для MariaDB поддержка прямого подключения в этом разделе Heftech не указана. Предоставьте учётной записи коллектора доступ на чтение этого объекта.
2. В параметрах коллектора задайте подключение и периодический SQL-запрос. Если подключение и запрос уже описаны в интеграции, выберите «База данных (интеграция)».
3. Для интеграции выберите уникальный возрастающий ключ. Отбирайте строки с ключом больше `{{cursor_last_value}}`, сортируйте по возрастанию и ограничивайте размер порции через `{{batch_size}}`.
4. Добавьте тестовое событие штатным действием в приложении. После двух циклов опроса убедитесь, что запись поступила один раз.

**Документация Heftech**

[Базы данных](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/db/) · [Интеграции](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/integration/)

## Приложение 1

Important! Важно! В SQL запросах указан пример для БД c именем ksc, в случае если у вас другое имя БД, то требуется скорректировать запрос в соответствии с текущим именем.

### Профиль KasperskySecurityCenter_Events_MySQL.

SELECT events.event_id AS event_id, events.nHostId AS host_id, events.severity AS severity, events.group_name AS group_name, events.event_type AS event_type, events.event_type_display_name AS event_name, events.rise_time AS event_time, events.descr AS description, events.task_display_name AS task_name, events.task_id AS task_id, events.product_displ_version AS product_version, events.par1, events.par2, events.par3, events.par4, events.par5, events.par6, events.par7, events.par8, events.product_name, hosts_view.strDisplayName AS hostname, dnsdomains.strName AS domain, fqdns.wstrfqdn AS fqdn, CONCAT( CAST((FLOOR(hosts.nIpAddress / 16777216) & 255) AS char(4)), '.', CAST((FLOOR(hosts.nIpAddress / 65536) & 255) AS char(4)), '.', CAST((FLOOR(hosts.nIpAddress / 256) & 255) AS char(4)), '.', CAST((FLOOR(hosts.nIpAddress) & 255) AS char(4)) ) AS ip_address, hosts_view.nPlatformType AS platform_id, hosts_view.tmLastInfoUpdate AS last_update, hosts_view.nVirusCount AS virus_count, (SELECT wstrDnsName FROM ksc.v_akpub_host WHERE nId = 1) AS ksc_server_name FROM ksc.ev_event AS events JOIN ksc.Hosts AS hosts ON hosts.nId = events.nHostId JOIN ksc.v_hosts AS hosts_view ON hosts_view.nId = hosts.nId JOIN ksc.v_hst_fqdns AS fqdns ON fqdns.nId = hosts.nId RIGHT JOIN ksc.DnsDomains AS dnsdomains ON dnsdomains.nId = hosts.nDnsDomain WHERE (events.event_id > :event_id) AND NOT (events.group_name='pseudohosts') ORDER BY events.event_id ASC

### Профиль KasperskySecurityCenter_Executables_MySQL.

SELECT<br>exe_hst.nId AS event_id,<br>exe_hst.nExeFile AS exefile_id,<br>app_path.wstrPath AS file_path,<br>app_exe.wstrFileNonEmptyName AS file_name,<br>HEX(app_exe.md5) AS file_md5,<br>HEX(app_exe.binSHA256) AS file_sha256,<br>app_exe.wstrFileVersion AS file_version,<br>app_exe.wstrProductName AS product_name,<br>app_exe.wstrProductVersion AS product_version,<br>app_exe.wstrOrganizationName AS vendor_name,<br>exe_hst.tmFirstStart AS first_time_exec,<br>exe_hst.tmFirstAppear AS first_time_appear,<br>app_exe.tmCalcFirstStart AS first_time_start_in_ksc,<br>hst.strWinHostName AS hostname,<br>fqdns.wstrfqdn AS fqdn,<br>hst.strDnsName AS dns_name,<br>dnsdomains.strName AS dns_domain,<br>adm_grp.wstrName AS group_name,<br>kl_list.wstrName AS kl_category_name,<br>kl_list.wstrDescr AS kl_category_desc<br>FROM ksc.appctrl_exefile_hst AS exe_hst<br>JOIN ksc.Hosts AS hst ON exe_hst.nHostId = hst.nId<br>JOIN ksc.v_hst_fqdns AS fqdns ON fqdns.nId = hst.nId<br>JOIN ksc.DnsDomains AS dnsdomains ON hst.nDnsDomain = dnsdomains.nId<br>JOIN ksc.v_adm_group AS adm_grp ON adm_grp.nId = hst.nGroup<br>JOIN ksc.appctrl_exefile_kl_cat AS exe_cat ON exe_hst.nExeFile = exe_cat.nExeFile<br>JOIN ksc.fc_kl_list3 AS kl_list ON exe_cat.binCatId = kl_list.binUuid<br>JOIN ksc.appctrl_exefile AS app_exe ON app_exe.nId = exe_hst.nExeFile<br>JOIN ksc.appctrl_exefile_path AS app_path ON exe_hst.nPath = app_path.nId<br>WHERE exe_hst.nId > :event_id

### Профиль KasperskySecurityCenter_Hosts_MySQL.

SELECT DISTINCT<br>hosts.nId AS host_id,<br>adm_grp.wstrName AS group_name,<br>hosts.wstrWinName AS hostname,<br>hosts.wstrWinDomain AS domain,<br>hosts.wstrDnsName AS dns_name,<br>hosts.wstrDnsDomain AS dns_domain,<br>fqdns.wstrFqdn AS fqdn,<br>CONCAT(<br>CAST((FLOOR(hosts.nIP / 16777216) & 255) AS char(4)), '.',<br>CAST((FLOOR (hosts.nIP / 65536) & 255) AS char(4)), '.',<br>CAST((FLOOR (hosts.nIP / 256) & 255) AS char(4)), '.',<br>CAST((FLOOR (hosts.nIP) & 255) AS char(4))<br>) AS ip_address,<br>CONCAT(<br>CAST((FLOOR (hosts.nConnectionIP / 16777216) & 255) AS char(4)), '.',<br>CAST((FLOOR (hosts.nConnectionIP / 65536) & 255) AS char(4)), '.',<br>CAST((FLOOR (hosts.nConnectionIP / 256) & 255) AS char(4)), '.',<br>CAST((FLOOR (hosts.nConnectionIP) & 255) AS char(4))<br>) AS connection_ip_address,<br>hosts.nStatus AS host_short_status,<br>host_status.nStatus AS host_common_status,<br>host_status.nStatusMask AS host_extended_common_status,<br>hosts.tmLastVisible AS last_visible_time,<br>hosts.tmLastInfoUpdate AS last_info_update,<br>hosts.tmLastUpdate AS last_base_update,<br>hosts.tmLastNagentConnected AS last_agent_connection,<br>hosts.tmLastFullScan AS last_full_scan,<br>hosts.nPlatformType AS platform_id,<br>hosts.nComputerType AS computer_type,<br>hosts.nLastRtpState AS real_time_protection,<br>hosts.nVirusCount AS virus_count,<br>hosts.nUncured AS virus_count_uncured,<br>(SELECT wstrDnsName FROM ksc.v_akpub_host WHERE nId = 1) AS ksc_server_name<br>FROM ksc.v_akpub_host AS hosts<br>LEFT JOIN ksc.v_adm_group AS adm_grp ON adm_grp.nId = hosts.nGroup<br>LEFT JOIN ksc.v_hst_fqdns AS fqdns ON hosts.nId = fqdns.nId<br>LEFT JOIN ksc.v_akpub_host_status AS host_status ON host_status.nId = hosts.nId<br>LEFT JOIN ksc.v_akpub_hst_prdstate AS product_state ON hosts.nId = product_state.nHost<br>WHERE (hosts.tmLastInfoUpdate > ':last_info_update') AND (hosts.tmLastInfoUpdate < CURRENT_TIMESTAMP() - 1)

## Дополнительная документация

- <https://mariadb.com/kb/en/basic-mariadb-articles/>
- <https://support.kaspersky.com/KSCLinux/14/ru-RU/3396.htm>
