# AsyncOS WSA — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описано подключение Cisco AsyncOS Web Security Appliance к Solar SIEM для сбора событий и расследования инцидентов.

Cisco AsyncOS — это операционная система, используемая в устройствах Cisco, таких как Web Security Appliance (WSA), которые предназначены для обеспечения безопасности веб-трафика и управления интернет-доступом.

## Требования для подключения к Solar SIEM

Для подключения Cisco AsyncOS Web Security Appliance (WSA) к Solar SIEM нам потребуется:

- Использовать УЗ администратора на источнике Cisco AsyncOS WSA.

- IP-адрес источника Cisco AsyncOS для WSA.

- Настроить сетевое взаимодействие между Cisco AsyncOS WSA и SIEM.

## Настройка источника

### Журналирование событий в Cisco AsyncOS для WSA

Cisco AsyncOS является операционной системой для устройств Cisco IronPort Web Security Appliance.

Перечень существующих в Cisco AsyncOS для Cisco Web Security Appliance журналов событий приведен в таблице ниже

| № | Журнал | Описание | Импорт в SIEM | ПоддерживаетSyslog | Активен по умолчанию |
| --- | --- | --- | --- | --- | --- |
| 1. | Access Control Engine Logs | События функционирования ACL | Да | Нет | Нет |
| 2. | AMP Engine Logs | События анализа файлов и их репутации | Да | Да | Да |
| 3. | Audit Logs | События AAA, в частности, все операции пользователей в интерфейсах и внесенные ими изменения | Да | Да | Да |
| 4. | Access Logs | События доступа клиентских машин через прокси | Да | Да | Да |
| 5. | Authentication Framework Logs | События аутентификации | Да | Нет | Да |
| 6. | AVC Engine Framework Logs | События взаимодействия прокси и AVC | Да | Нет | Нет |
| 7. | AVC Engine Logs | Отладочные события AVC | Нет | Да | Да |
| 8. | CLI Audit Logs | События выполнения команд в CLI | Да | Да | Да |
| 9. | Configuration Logs | События настройки устройства | Да | Нет | Нет |
| 10. | Connection Management Logs | События системы управления соединениями | Нет | Нет | Нет |
| 11. | Data Security Logs | События запросов передачи наружу, обработанных фильтрами Cisco Data Security | Да | Да | Да |
| 12. | Data Security Module Logs | События функционирования фильтров Cisco Data Security | Да | Нет | Нет |
| 13. | DCA Engine Framework Logs | События взаимодействия прокси и Cisco Web Usage Controls Dynamic Content Analysis | Да | Нет | Нет |
| 14. | DCA Engine Logs | События функционирования Cisco Web Usage Controls Dynamic Content Analysis | Да | Да | Да |
| 15. | Default Proxy Logs | События возникновения ошибок прокси | Да | Да | Да |
| 16. | Disk Manager Logs | События, связанные с записью кэша на диск | Нет | Да | Да |
| 17. | External Authentication Logs | События использования внешних сервисов аутентификации | Да | Нет | Да |
| 18. | Feedback Logs | События обратной связи от пользователей по страницам без классификации | Нет | Да | Да |
| 19. | FTP Proxy Logs | События ошибок и требующих внимания сообщений от FTP-прокси | Да | Нет | Нет |
| 20. | FTP Server Logs | События загрузки и передачи файлов на устройство | Да | Да | Да |
| 21. | GUI Logs | События использования графического интерфейса устройства, а также события SNMP транзакций | Да | Да | Да |
| 22. | Haystack Logs | События Haystack | Нет | Да | Да |
| 23. | HTTPS Logs | События HTTPS-прокси | Да | Нет | Нет |
| 24. | ISE Server Logs | События взаимодействия с ISE-сервером | Да | Да | Да |
| 25. | License Module Logs | События подсистемы лицензирования устройства | Нет | Нет | Нет |
| 26. | Logging Framework Logs | События подсистемы журналирования событий | Да | Нет | Нет |
| 27. | Logging Logs | События подсистемы управления журналами событий | Да | Да | Да |
| 28. | McAfee Integration Framework Logs | События взаимодействия прокси и сканирующего движка McAfee | Да | Нет | Нет |
| 29. | McAfee Logs | События статуса защиты от вредоносного ПО сканирующего движка McAfee | Да | Да | Да |
| 30. | Memory Manager Logs | События подсистемы управления памятью устройства | Нет | Нет | Нет |
| 31. | Miscellaneous Proxy Modules Logs | Другие события, предназначенные для разработчиков и поддержки | Нет | Нет | Нет |
| 32. | AnyConnect Secure Mobility Daemon Logs | События взаимодействия устройства и клиентов AnyConnect | Да | Да | Да |
| 33. | NTP Logs | События изменения времени и взаимодействия с NTP | Нет | Да | Да |
| 34. | PAC File Hosting Daemon Logs | События использования клиентами файла автоматической настройки прокси | Да | Да | Да |
| 35. | Proxy Bypass Logs | События о транзакциях клиентов, выполненных во время функционирования устройства в режиме bypass | Да | Да | Да |
| 36. | Reporting Logs | События построения отчетов | Нет | Да | Да |
| 37. | Reporting Query Logs | События ошибок при построении отчетов | Нет | Да | Да |
| 38. | Request Debug Logs | События отладки системы | Нет | Нет | Нет |
| 39. | Auth Logs | События контроля доступа | Да | Да | Да |
| 40. | SHD Logs | События состояния системных служб устройства | Нет | Да | Да |
| 41. | SNMP Logs | События отладки подсистемы SNMP | Нет | Да | Да |
| 42. | SNMP Module Logs | События взаимодействия устройства и подсистемы SNMP-мониторинга | Нет | Нет | Нет |
| 43. | Sophos Integration Framework Logs | События взаимодействия прокси и сканирующего движка Sophos | Да | Нет | Нет |
| 44. | Sophos Logs | События статуса защиты от вредоносного ПО сканирующего движка Sophos | Да | Да | Да |
| 45. | Status Logs | События изменения состояния системы | Да | Да | Да |
| 46. | System Logs | Общесистемные события | Да | Да | Да |
| 47. | Traffic Monitor Error Logs | События сбоев в работе интерфейса L4TM | Да | Да | Да |
| 48. | Traffic Monitor Logs | События изменения настроек блокирования трафика средствами L4TM | Да | Нет | Да |
| 49. | UDS Logs | События определения пользователя без выполнения процедуры аутентификации | Да | Да | Да |
| 50. | Updater Logs | События обновления | Да | Да | Да |
| 51. | W3C Logs | События доступа клиентских машин через прокси (в формате w3c) | Нет | Да | Нет |
| 52. | WBNP Logs | События передачи данных в SensorBase | Нет | Нет | Да |
| 53. | WBRS Framework Logs | События взаимодействия устройства и Web Reputation Filters | Да | Нет | Нет |
| 54. | WCCP Module Logs | События, связанные с протоколом WCCP | Нет | Нет | Нет |
| 55. | Webcat Integration Framework Logs | События взаимодействия устройства и движком фильтрации URL Cisco Web Usage Controls | Да | Нет | Нет |
| 56. | Webroot Integration Framework Logs | События взаимодействия устройства и движком Webroot | Да | Нет | Нет |
| 57. | Webroot Logs | События изменения состояния сканирующего движка Webroot | Да | Да | Да |
| 58. | Welcome Page Acknowledgement Logs | События нажатия пользователями кнопки согласия с сообщениями на стартовой странице | Нет | Да | Да |

Передача файлов Cisco AsyncOS возможна по протоколам: HTTPS (ручная загрузка через web-интерфейс), FTP, SCP, Syslog.

### Настройка журналирования событий WSA

Для активации журналирования событий необходимо выполнить следующие действия на каждом из подключаемых устройств Cisco IronPort Web Security Appliance под управлением Cisco AsyncOS (IP ADDR ):

Создать Log Subscriptions в web-интерфейсе на странице System Administration - Log Subscriptions, нажав Add Log Subscription и задав значения согласно таблице "Log Subscriptions значения параметров (общие параметры)", таблице "отличающиеся для различных Log Subscriptions значения параметров" и таблице "дополнительные настройки для Access Logs". Значения отсутствующих в указанных таблицах параметров должны оставаться пустыми. Допускается изменение существующих Log Subscription, если они не используются.

Настройки Log Subscription (общие параметры):

| № | Параметр | Значение |
| --- | --- | --- |
| 1. | Rollover by File Size | 100M |
| 2. | Rollover by Time | Custom Time Interval, 1m |
| 3. | Log Compression | No |

Настройки Log Subscription:

| № | Log Type | Log Name | File Name | Log Level | Retrieval Method |
| --- | --- | --- | --- | --- | --- |
| 1. | Access Control Engine Logs | solar_siem_access_control_engine_logs_event_export | solar_siem_access_control_engine_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 2. | AMP Engine Logs | solar_siem_amp_engine_logs_event_export | solar_siem_amp_engine_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 3. | Audit Logs | solar_siem_audit_logs_event_export | solar_siem_audit_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local1 |
| 4. | Access Logs | solar_siem_access_logs_event_export | solar_siem_access_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 5. | Authentication Framework Logs | solar_siem_authentication_framework_logs_event_export | solar_siem_authentication_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 6. | AVC Engine Framework Logs | solar_siem_avc_engine_framework_logs_event_export | solar_siem_avc_engine_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 7. | CLI Audit Logs | solar_siem_cli_audit_logs_event_export | solar_siem_cli_audit_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local2 |
| 8. | Configuration Logs | solar_siem_configuration_logs_event_export | solar_siem_configuration_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 9. | Data Security Logs | solar_siem_data_security_logs_event_export | solar_siem_data_security_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 10. | Data Security Module Logs | solar_siem_data_security_module_logs_event_export | solar_siem_data_security_module_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 11. | DCA Engine Framework Logs | solar_siem_dca_engine_framework_logs_event_export | solar_siem_dca_engine_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 12. | DCA Engine Logs | solar_siem_dca_engine_logs_event_export | solar_siem_dca_engine_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 13. | Default Proxy Logs | solar_siem_default_proxy_logs_event_export | solar_siem_default_proxy_logs_event_export | Information | Syslog Push, UDP:514, 9216, auth |
| 14. | External Authentication Logs | solar_siem_external_authentication_logs_event_export | solar_siem_external_authentication_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance,  cbrf_cisco_wsasa_log_exporter) |
| 15. | FTP Proxy Logs | solar_siem_ftp_proxy_logs_event_export | solar_siem_ftp_proxy_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 16. | FTP Server Logs | solar_siem_ftp_server_logs_event_export | solar_siem_ftp_server_logs_event_export | Information | Syslog Push, UDP:514, 9216, ftp |
| 17. | GUI Logs | solar_siem_gui_logs_event_export | solar_siem_gui_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local2 |
| 18. | HTTPS Logs | solar_siem_https_logs_event_export | solar_siem_https_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 19. | ISE Server Logs | solar_siem_ise_server_logs_event_export | solar_siem_ise_server_logs_event_export | Information | Syslog Push, UDP:514, 9216, auth |
| 20. | Logging Framework Logs | solar_siem_logging_framework_logs_event_export | solar_siem_logging_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 21. | Logging Logs | solar_siem_logging_logs_event_export | solar_siem_logging_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local1 |
| 22. | McAfee Integration Framework Logs | solar_siem_mcafee_integration_framework_logs_event_export | solar_siem_mcafee_integration_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 23. | McAfee Logs | solar_siem_mcafee_logs_event_export | solar_siem_mcafee_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 24. | AnyConnect Secure Mobility Daemon Logs | solar_siem_anyconnect_secure_mobility_daemon_logs_event_export | solar_siem_anyconnect_secure_mobility_daemon_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local3 |
| 25. | PAC File Hosting Daemon Logs | solar_siem_pac_file_hosting_daemon_logs_event_export | solar_siem_pac_file_hosting_daemon_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local2 |
| 26. | Proxy Bypass Logs | solar_siem_proxy_bypass_logs_event_export | solar_siem_proxy_bypass_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local3 |
| 27. | Auth Logs | solar_siem_auth_logs_event_export | solar_siem_auth_logs_event_export | Information | Syslog Push, UDP:514, 9216, auth |
| 28. | Sophos Integration Framework Logs | solar_siem_sophos_integration_framework_logs_event_export | solar_siem_sophos_integration_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 29. | Sophos Logs | solar_siem_sophos_logs_event_export | solar_siem_sophos_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 30. | Status Logs | solar_siem_status_logs_event_export | solar_siem_status_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local3 |
| 31. | System Logs | solar_siem_system_logs_event_export | solar_siem_system_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local3 |
| 32. | Traffic Monitor Error Logs | solar_siem_traffic_monitor_error_logs_event_export | solar_siem_traffic_monitor_error_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 33. | Traffic Monitor Logs | solar_siem_traffic_monitor_logs_event_export | solar_siem_traffic_monitor_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 34. | UDS Logs | solar_siem_uds_logs_event_export | solar_siem_uds_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |
| 35. | Updater Logs | solar_siem_updater_logs_event_export | solar_siem_updater_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local3 |
| 36. | WBRS Framework Logs | solar_siem_wbrs_framework_logs_event_export | solar_siem_wbrs_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 37. | Webcat Integration Framework Logs | solar_siem_webcat_integration_framework_logs_event_export | solar_siem_webcat_integration_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 38. | Webroot Integration Framework Logs | solar_siem_webroot_integration_framework_logs_event_export | solar_siem_webroot_integration_framework_logs_event_export_<FQDN_или_IP_устройства> | Information | SCP on Remote Server (s-connector01, /opt/arcsight/mnt/cisco/ironport/web_security_appliance, cbrf_cisco_wsasa_log_exporter) |
| 39. | Webroot Logs | solar_siem_webroot_logs_event_export | solar_siem_webroot_logs_event_export | Information | Syslog Push, UDP:514, 9216, Local0 |

Настройки Log Subscription для журнала Access Logs

| № | Параметр | Значение |
| --- | --- | --- |
| 1. | Log Style | Squid |
| 2. | Custom Fields |  |
| 3. | Log Exclusions |  |

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Cisco AsyncOS WSA и агентом\коллектором SIEM необходимо разрешить доступ по 514 UDP или 1468 TCP. От источника событий к агенту\коллектору SIEM.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| Cisco AsyncOS WSA | IP-адрес агент\коллектор SIEM | 514 (UDP)\1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие Cisco AsyncOS WSA  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «AsyncOS WSA» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)
