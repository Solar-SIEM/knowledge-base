# vCloud Director 10 — подключение к Solar SIEM и настройка аудита

## Введение

VMware vCloud Director – решение, предназначенное для организации виртуальных ЦОД из физической инфраструктуры. Физические дата-центры преобразуются в общий пул вычислительных ресурсов, из которых клиенты могут получать требуемые объёмы мощностей по разным моделям распределения и потребления. vCloud Director занимается логическим объединением ресурсов, их распределение, предоставление конечным клиентам.

В инструкции описаны настройки логирования событий VMware vCloud Director версии 10.x для сбора и анализа событий в Solar SIEM.

## Требования для подключения к Solar SIEM

Для подключения VMware vCloud Director к Solar SIEM необходимо выполнить следующие требования:

- настроить журналирование событий компонентов VMware vCloud Director;

- настроить Syslog-демон для взаимодействия с SIEM;

- настроить межсетевое взаимодействие между источником VMware vCloud Director и агентом SIEM.

## Настройка источника

### Настройка аудита по источнику

В VMware vCloud Director выделяют 2 типа логов:

- Audit log messages – события аудита vСloud Director, хранимые в БД в течении 90 дней по умолчанию.

- Diagnostic log files – диагностические события, хранимые в директории /opt/vmware/vcloud-director/logs в vCloud Director.

> Примечание –

> При обновлении версии VMmare vCloud Director значения параметров в файле log4j.properties могут быть сброшены в значения по умолчанию, поэтому при каждом апргейде системы требуется новая настройка журналирования диагностический событий.

#### Настройка журналирования событий аудита VMware vCloud Director

- Войдите в систему Cloud Director с УЗ root.

- Выполните следующую команду, заменив ip и port значениями агента сием

/opt/vmware/vcloud-director/bin/cell-management-tool configure-audit-syslog -loghost <IP Address> -logport <Port>

- Проверьте новые значения в файле /opt/vmware/vcloud-director/etc/global.properties и /opt/vmware/vcloud-director/etc/responses.properties:

audit.syslog.host = <IP Address><br>audit.syslog.port = <Port>

- Выполните перезагрузку сервисов vCloud Director

- Выполните пункты 1-4 для каждого экземпляра VMware vCloud Director:

> Примечание –

> Если необходимо отменить внесенные изменения, выполните команду: /opt/vmware/vcloud-director/bin/cell-management-tool configure-audit-syslog -d<br>
Данная команда удалит все значения из файлов global.properties and responses.properties.

#### Настройка журналирования событий аудита VMware vCloud Director

- Выполните бэкап файла log4j.properties.

cp /opt/vmware/vcloud-director/etc/log4j.properties /opt/vmware/vcloud-director/etc/log4j.properties.date.bak

1. Откройте файл log4j.properties в тестовом редакторе

1. Добавьте значения в секцию Root Logger в начале файле, добавив опцию syslog:

Исходное значение<br># Root logger<br>log4j.rootLogger=ERROR, vcloud.system.debug, vcloud.system.info<br>Новое значение<br># Root logger<br>log4j.rootLogger=ERROR, vcloud.system.debug, vcloud.system.info, vcloud.system.syslog

- Добавьте новую секцию в конце файла Log4J в настройках сислога сервера, заменив syslog.fqdn ip агента сием

#Entries for sending vCD Cell logs to syslog server:<br>log4j.appender.vcloud.system.syslog=org.apache.log4j.net.SyslogAppender<br>log4j.appender.vcloud.system.syslog.syslogHost=syslog.fqdn:514

- Настройте обработчики логов и их структуру

log4j.appender.vcloud.system.syslog.facility=LOCAL1   log4j.appender.vcloud.system.syslog.layout=com.vmware.vcloud.logging.layout.CustomPatternLayout<br>log4j.appender.vcloud.system.syslog.layout.ConversionPattern=%d{ISO8601} &#124; %-8.8p &#124; %-25.50t &#124; %-30.50c{1} &#124; %m &#124; %x%n<br>log4j.appender.vcloud.system.syslog.threshold=INFO

- Выполните перезагрузку сервисов Cloud Director после внесения измненений.

- Повторите процедуру для каждого экземпляра Cloud Director

### Настройка сетевой связанности

Для взаимодействия между источником событий VMware vCloud Director и агентом SIEM необходимо настроить сетевую связанность по порту 514\UDP. Создать разрешающие правила\сетевые маршруты на сетевом оборудовании между: VMware vCloud Director → агент SIEM:514\UDP.

Таблица 1

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес vMware vCloud Director | IP-адрес агент\коллектор SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие VMware vCloud Director сервер  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «vCloud Director 10» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://knowledge.broadcom.com/external/article/320529/enabling-centralized-logging-in-vmware-v.html>
- <https://techdocs.broadcom.com/us/en/vmware-cis/cloud-director/vmware-cloud-director/10-6/overview.html>
