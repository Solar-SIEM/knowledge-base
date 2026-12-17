# AsyncOS ESA — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описано подключение Cisco AsyncOS Email Security Appliance к Solar SIEM для сбора событий и расследования инцидентов.

Cisco AsyncOS для Email Security Appliance (ESA) — это специализированная операционная система, которая применяется в устройствах Cisco ESA, предназначенных для защиты электронной почты. Она предлагает набор функций, направленных на защиту от различных угроз, связанных с электронной почтой, таких как спам, вирусы, фишинг и другие типы вредоносного ПО.

## Требования для подключения к Solar SIEM

Для подключения Cisco AsyncOS Email Security Appliance (ESA) к Solar SIEM нам потребуется:

- Использовать УЗ администратора на источнике Cisco AsyncOS ESA.

- IP-адрес источника Cisco AsyncOS для ESA.

- Настроить сетевое взаимодействие между Cisco AsyncOS ESA и SIEM.

## Настройка источника

### Журналирование событий в Cisco AsyncOS для ESA

Cisco AsyncOS является операционной системой для устройств Cisco IronPort Email Security Appliance.

Перечень существующих в Cisco AsyncOS для Email Security Appliance журналов событий приведен ниже.

| № | Журнал | Описание | Импорт в SIEM | Пример событий |
| --- | --- | --- | --- | --- |
| 1. | AMP Archive | Журнал содержит письма, собранные в результате действия archive при выполнении сканирования вложений средствами Advanced Malware Protection. Журнал имеет mbox формат | Нет | Журнал является архивом писем |
| 2. | AMP Engine Logs | Журнал содержит события статуса функции Advanced Malware Protection | Да | Пример отсутствует |
| 3. | Anti-Spam Archive Logs | Журнал содержит письма, собранные в результате действия archive при выполнении сканирования Anti-Spam. Журнал имеет mbox формат | Нет | Журнал является архивом писем |
| 4. | Anti-spam logs | Журнал содержит данные о статусе функции Anti-Spam (в том числе о ее обновлении), а также о Context Adaptive Scanning Engine | Да | Fri Apr 13 19:00:04 2007 Info: case antispam - engine (19111) : config: Finished loading configuration |
| 5. | Anti-Virus Archive | Журнал содержит письма, собранные в результате действия archive при выполнении сканирования Anti-Virus. Журнал имеет mbox формат | Нет | Журнал является архивом писем |
| 6. | Anti-virus Logs | Журнал содержит данные о статусе функции Anti-Virus (в том числе о ее обновлении) | Да | Thu Sep 9 14:18:04 2004 Info: Current SAV engine ver=3.84. No engine update needed |
| 7. | Authentication Logs | Журнал содержит события, связанные с аутентификацией пользователей | Да | Wed Sep 17 16:28:28 2008 Info: User joe was authenticated successfully. |
| 8. | Bounce Log | Журнал содержит события о блокировке и отказах в доставке писем. События могут содержать фрагменты писем, при соответствующих настройках. | Да | Thu Dec 26 18:36:59 2003 Info: Bounced: 45346670:0 From: To: Reason: "5.1.0 - Unknown address error" Response: "('550', ['There is no such active account.'])" |
| 9. | CLI Audit Logs | Журнал содержит информацию обо всех выполненных в CLI устройства командах | Да | Thu Sep 9 14:37:12 2004 Info: PID 16434: User admin entered 'textconfig'; prompt was '\nUsername Login Time Idle Time Remote Host What n======== ========== ========= =========== ====\nadmin Wed 11AM 3m 45s 10.1.3.14 tail\nadmin 02:32PM 0s 10.1.3.14 cli\[nmail3.example.com](<http://nmail3.example.com/>)> ' |
| 10. | Configuration History Logs | Журнал содержит информацию обо всех настройках устройства (журнал содержит конфигурационный файл в xml-формате) | Да | Пример отсутствует |
| 11. | Delivery Log | Журнал содержит критичные события, связанные с процессом доставки писем, например, в нем содержится каждая попытка и каждый отказ в процессе доставки каждого письма. Каждое событие содержит набор данных, отражающий все предыдущие события по данному письму. В этой связи, журнал имеет бинарный формат. | Нет | <success del_time="Fri Jan 09 15:34:20.234 2004" inj_time="Fri Jan 09 15:33:38.623 2004"<br>bytes="202" mid="45949" ip="10.1.1.1" from="[адрес скрыт]"<br>source_ip="192.168.102.1" code="250" reply="sent"><br><rcpt rid="0" to="[адрес скрыт]" attempts="1" /><br></success> |
| 12. | Domain Debug Logs | Журнал содержит информацию об обмене служебными сообщениями между Cisco IronPort Email Security Appliance и клиентскими хостами в рамка протокола SMTP | Нет | Sat Dec 21 02:37:22 2003 Info: 102503993 Sent: 'MAIL FROM:<[адрес скрыт]>' |
| 13. | FTP Server Logs | Журнал содержит информацию о функционировании службы FTP и операциях с ней | Да | Fri Sep 10 08:07:38 2004 Info: ID:1 User admin login SUCCESS |
| 14. | GUI Logs | Аналогично HTTP Logs | Нет | Wed Sep 8 11:18:49 2004 Info: req:10.10.10.14 user:admin id:iaCkEh2h5rZknQarAecg GET /monitor/quarantines HTTP/1.1 200 |
| 15. | HTTP Logs | Журнал содержит информацию о функционировании службы HTTP и операциях с ней. Кроме того, данный журнал содержит информацию о выполненных пользователями действиях в web-интерфейсе устройства, данные о сессиях работы с ним, а также о связанных транзакциях SMTP (например, отправка отчетов по расписанию) | Да | Wed Sep 8 11:18:49 2004 Info: req:10.10.10.14 user:admin id:iaCkEh2h5rZknQarAecg GET /monitor/quarantines HTTP/1.1 200 |
| 16. | Injection Debug Logs | Журнал содержит информацию об обмене служебными сообщениями между Cisco IronPort Email Security Appliance и почтовыми серверами в рамка протокола SMTP | Нет | Wed Apr 2 14:30:04 2003 Info: 6216 Rcvd from '172.16.0.22': 'To:[адрес скрыт]\015\012Date: Apr 02 2003 10:09:44\015\012Subject: Test Subject\015\012From: Sender <[адрес скрыт]>\015\012' |
| 17. | IronPort Text Mail Logs | Журнал содержит информацию о функционировании системы передачи электронной почты. Например, о приеме и попытках отправки писем, открытии и закрытии соединений, построении TLS туннелей, отказах и т.п. | Да | ·     Mon Mar 31 20:10:58 2003 Info: New SMTP DCID 5 interface 172.19.0.11 address 63.251.108.110<br>·     Mon Mar 31 20:10:58 2003 Info: Delivery start DCID 5 MID 4 to RID [0]<br>·     Mon Mar 31 20:10:58 2003 Info: Message done DCID 5 MID 4 to RID [0]<br>·     Mon Mar 31 20:11:03 2003 Info: DCID 5 close |
| 18. | LDAP Debug Logs | Журнал содержит данные о взаимодействии устройства со службой каталогов в случае использования протокола LDAP | Да | Thu Sep 9 12:25:02 2004 LDAP: Masquerade query sun.masquerade address [адрес скрыт] to [адрес скрыт] |
| 19. | NTP Logs | Журнал содержит данные о взаимодействии устройства с сервером NTP | Нет | Thu Sep 9 07:36:39 2004 Info: adjust: time_const: 8 offset: -652us next_poll: 4096 |
| 20. | qmail Format Mail Logs | Аналогично Text Mail Logs, но в формате qmail | Нет | ·     Mon Mar 31 20:10:58 2003 Info: New SMTP DCID 5 interface 172.19.0.11 address 63.251.108.110<br>·     Mon Mar 31 20:10:58 2003 Info: Delivery start DCID 5 MID 4 to RID [0]<br>·     Mon Mar 31 20:10:58 2003 Info: Message done DCID 5 MID 4 to RID [0]<br>·     Mon Mar 31 20:11:03 2003 Info: DCID 5 close |
| 21. | Reporting Logs | Журнал содержит данные о функционировании службы отчетности устройства | Нет | Wed Oct 3 13:41:53 2007 Info: Pages found in cache: 1304704 (99%). Not found: 1692 |
| 22. | Reporting Query Logs | Журнал содержит данные об операциях, связанных с запросами данных для службы отчетности устройства | Нет | Tue Oct 2 11:30:02 2007 Info: Query: Closing query handle 302610229. |
| 23. | Safe/Block Lists Logs | Журнал содержит данные о настройке белых и черных списков | Да | Mon Oct 1 15:31:37 2007 Warning: SLBL: Adding senders to the database failed. |
| 24. | Scanning Logs | Журнал содержит события LOG и COMMON, генерируемые сканирующими движками (например, события сбоев, отправки оповещений, ошибок) | Да | Wed Feb 23 22:05:48 2011 Info: A Anti-Virus/Warning alert was sent to [адрес скрыт] with subject "Warning <Anti-Virus> [mail3.example.com](<http://mail3.example.com/>): sophos antivirus - The Anti-Virus database on this system is...". |
| 25. | SMTP Conversation Logs | Журнал содержит данные обо всех этапах SMTP conversation для входящих и исходящих сообщений | Нет | Пример отсутствует |
| 26. | Spam Quarantine | Журнал содержит данные о действиях пользователей со Spam Quarantine | Да | Mon Aug 14 21:41:47 2006 Info: ISQ: Released MID8298625 to [адрес скрыт] |
| 27. | Spam Quarantine GUI | Журнал содержит данные о действиях пользователей со Spam Quarantine, в том числе с использованием web-интерфейса | Да | Fri Aug 11 22:08:35 2006 Info: login:admin user:pqufOtL6vyI5StCqhCfO session:10.251.23.228 |
| 28. | Status Log | Журнал содержит информацию о состоянии устройства, получаемую при помощи CLI-команд status detail и dnsstatus. | Нет | Fri Feb 24 15:14:39 2006 Info: Status: CPULd 0 DskIO 0 RAMUtil 2 QKUsd 0 QKFre 8388608 CrtMID 19036 CrtICID 35284 CrtDCID 4861 InjMsg 13889 InjRcp 14230 GenBncRcp 12 RejRcp 6318 DrpMsg 7437 SftBncEvnt 1816 CmpRcp 6813 HrdBncRcp 18 DnsHrdBnc 2 5XXHrdBnc 15 FltrHrdBnc 0 ExpHrdBnc 1 OtrHrdBnc 0 DlvRcp 6793 DelRcp 2 GlbUnsbHt 0 ActvRcp 0 UnatmptRcp 0 AtmptRcp 0 CrtCncIn 0 CrtCncOut 0 DnsReq 143736 NetReq 224227 CchHit 469058 CchMis 504791 CchEct 15395 CchExp 55085 CPUTTm 228 CPUETm 181380 MaxIO 350 RAMUsd 21528056 MMLen 0 DstInMem 4 ResCon 0 WorkQ 0 QuarMsgs 0 QuarQKUsd 0 LogUsd 3 AVLd 0 BMLd 0 CASELd 3 TotalLd 3 LogAvail 17G EuQ 0 EuqRls 0 |
| 29. | System Logs | Журнал содержит базовые системные события о состоянии устройства: запуск, остановка, статус лицензии, статус DNS, сгенерированные командой commit сообщения пользователей | Да | Wed Sep 8 18:13:30 2004 Info: PID 608: User admin commit changes: SSW:Password |
| 30. | Tracking Logs | Журнал содержит события службы отслеживания сообщений (все события доступны и в Text Mail Logs) | Нет | Mon Mar 31 20:10:58 2003 Info: Delivery start DCID 5 MID 4 to RID [0] |
| 31. | Updater Logs | Журнал содержит данные об обновлении системных служб, например, об обновлении сигнатур средства защиты от вредоносного ПО от стороннего производителя | Да | Fri Sep 19 11:07:51 2008 Info: Starting scheduled update |
| 32. | Upgrade Logs | Журнал содержит данные о загрузке и установке обновлений AsyncOS | Да | Пример отсутствует |

Передача файлов Cisco AsyncOS возможна по протоколам: HTTPS (ручная загрузка через web-интерфейс), FTP, SCP, Syslog. Для подключения журналов используется протокол Syslog.

### Настройка журналирования событий ESA

Для активации журналирования событий необходимо выполнить следующие действия на каждом из подключаемых устройств Cisco IronPort Email Security Appliance под управлением Cisco AsyncOS (172.22.99.142, 172.22.99.143):

1. Активировать службу Message Tracking, если она была неактивна, для чего:

- перейти с помощью web-интерфейса на страницу Services - Centralized Services - Message Tracking;

- нажать Enable Message Tracking Service для активации службы;

- выбрать Local Tracking для локального хранения информации;

- отключить опцию Save information for rejected connections для отключения записи о неуспешных подключениях.

1. Разрешить использование протокола SCP, если данный функционал не был активирован ранее (с помощью команды interfaceconfig в CLI);

1. Настроить журналирование заголовков писем и других глобальных параметров аудита событий, для чего перейти на страницу System Administration - Log Subscriptions, нажать Edit Settings в разделе Global Settings и задать параметры согласно таблице ниже:

| № | Параметр | Описание | Значение |
| --- | --- | --- | --- |
| 1. | System metrics frequency | Частота записи событий в журналы | 15 сек. |
| 2. | Record the Message-ID headers | Регистрация ID сообщений | True |
| 3. | Record the remote response status code | Регистрация ответов сервера | True |
| 4. | Record the subject header of the original message | Регистрация заголовка сообщения | True |
| 5. | Headers that should be logged for each message | Регистрация дополнительных заголовков сообщения | X-Originating-IP, Sender, Reply-To, Return-Path, Reply-To, CC, Original-Recipient, Disclose-Recipients, In-Reply-To, Resent-Message-ID |

1. Создать Log Subscriptions в web-интерфейсе на странице System Administration - Log Subscriptions, нажав Add Log Subscription и задав значения согласно таблице ниже:

| № | Параметр | Описание | Значение для Log Subscriptions |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1. | Log type | Тип журнала | AMP Engine Logs | Anti-spam logs | Anti-virus Logs | Authentication Logs | Bounce Log | CLI Audit Logs |
| 2. | Name | Имя Log Subscription | solar_siem_amp_engine_logs_export | solar_siem_anti-spam_logs_export | solar_siem_anti-virus_logs_export | solar_siem_authentication_logs_export | solar_siem_bounce_log_export | solar_siem_cli_audit_logs_export |
| 3. | Rollover by File Size | Максимальный размер файла журнала | 100M | 100M | 100M | 100M | 100M | 100M |
| 4. | Rollover by Time | Максимальная разница во времени между ротацией | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m |
| 5. | Log level | Уровень журналирования | Information | Information | Debug | Information | Information | Information |
| 6. | Retrieval method | Метод передачи событий | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local0) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local0) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local0) | SCP push (Minimal Time Interval… - 60, Protocol - SSH2, SCP Host - s-connector01, SCP Port - 22, Directory - /opt/arcsight/mnt/cisco/ironport/email_security_appliance, Username - sa_log_exporter, Password) | SCP push (Minimal Time Interval… - 60, Protocol - SSH2, SCP Host - s-connector01, SCP Port - 22, Directory - /opt/arcsight/mnt/cisco/ironport/email_security_appliance, Username - sa_log_exporter, Password) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local2) |
| 7. | Log filename | Имя файла журнала | solar_siem_amp_engine_logs_export_<FQDN_или_IP_устройства> | solar_siem_anti-spam_logs_export_<FQDN_или_IP_устройства> | solar_siem_anti-virus_logs_export_<FQDN_или_IP_устройства> | solar_siem_authentication_logs_export_<FQDN_или_IP_устройства> | solar_siem_bounce_log_export_<FQDN_или_IP_устройства> | solar_siem_cli_audit_logs_export_<FQDN_или_IP_устройства> |
| 1. | Log type | Тип журнала | Configuration History Logs | FTP Server Logs | HTTP Logs | LDAP Debug Logs | Safe/Block Lists Logs | Scanning Logs |
| 2. | Name | Имя Log Subscription | solar_siem_configuration_history_logs_export | solar_siem_ftp_server_logs_export | solar_siem_http_logs_export | solar_siem_ldap_debug_logs_export | solar_siem_safe_block_lists_logs_export | solar_siem_scanning_logs_export |
| 3. | Rollover by File Size | Максимальный размер файла журнала | 100M | 100M | 100M | 100M | 100M | 100M |
| 4. | Rollover by Time | Максимальная разница во времени между ротацией | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m |
| 5. | Log level | Уровень журналирования | Information | Information | Information | Information | Information | Information |
| 6. | Retrieval method | Метод передачи событий | SCP push (Minimal Time Interval… - 60, Protocol - SSH2, SCP Host - s-connector01, SCP Port - 22, Directory - /opt/arcsight/mnt/cisco/ironport/email_security_appliance, Username - sa_log_exporter, Password) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – ftp) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local1) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local3) | SCP push (Minimal Time Interval… - 60, Protocol - SSH2, SCP Host - s-connector01, SCP Port - 22, Directory - /opt/arcsight/mnt/cisco/ironport/email_security_appliance, Username - sa_log_exporter, Password) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local0) |
| 7. | Log filename | Имя файла журнала | solar_siem_configuration_history_logs_export_<FQDN_или_IP_устройства> | solar_siem_ftp_server_logs_export_<FQDN_или_IP_устройства> | solar_siem_http_logs_export_<FQDN_или_IP_устройства> | solar_siem_ldap_debug_logs_export_<FQDN_или_IP_устройства> | solar_siem_safe_block_lists_logs_export_<FQDN_или_IP_устройства> | solar_siem_scanning_logs_export_<FQDN_или_IP_устройства> |
| 1. | Log type | Тип журнала | Spam Quarantine | Spam Quarantine GUI | System Logs | IronPort Text Mail Logs | Updater Logs | Upgrade Logs |
| 2. | Name | Имя Log Subscription | solar_siem_spam_quarantine_export | solar_siem_spam_quarantine_gui_export | solar_siem_system_logs_export | solar_siem_ironport_text_mail_logs_export | solar_siem_updater_logs_export | solar_siem_upgrade_logs_export |
| 3. | Rollover by File Size | Максимальный размер файла журнала | 100M | 100M | 100M | 100M | 100M | 100M |
| 4. | Rollover by Time | Максимальная разница во времени между ротацией | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m | Custom Time Interval, 1m |
| 5. | Log level | Уровень журналирования | Information | Information | Information | Information | Information | Information |
| 6. | Retrieval method | Метод передачи событий | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local0) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local2) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local4) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local1) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local4) | Syslog push (syslog server - s-connector01, port - UDP:514, facility – local4) |
| 7. | Log filename | Имя файла журнала | solar_siem_spam_quarantine_export_<FQDN_или_IP_устройства> | solar_siem_spam_quarantine_gui_export_<FQDN_или_IP_устройства> | solar_siem_system_logs_export_<FQDN_или_IP_устройства> | solar_siem_ironport_text_mail_logs_export_<FQDN_или_IP_устройства> | solar_siem_updater_logs_export_<FQDN_или_IP_устройства> | solar_siem_upgrade_logs_export_<FQDN_или_IP_устройства> |

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Cisco AsyncOS ESA и агентом\коллектором SIEM необходимо разрешить доступ по 514 UDP или 1468 TCP. От источника событий к агенту\коллектору SIEM.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| Cisco AsyncOS ESA | IP-адрес агент\коллектор SIEM | 514 (UDP)\1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие Cisco AsyncOS ESA  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «AsyncOS ESA» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)
