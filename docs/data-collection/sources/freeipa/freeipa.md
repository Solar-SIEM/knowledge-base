# FreeIPA — подключение к Solar SIEM и настройка аудита

## Введение

FreeIPA – решение, предназначенное для централизованного управления сетевыми службами, идентификацией и аутентификацией, а также для установки доверительных отношений и обеспечения взаимодействия Linux-систем с доменом Active Directory.

В инструкции описаны настройки логирования событий FreeIPA для сбора и анализа событий в Solar SIEM.

## Требования для подключения к Solar SIEM

Для подключения FreeIPA к Solar SIEM необходимо выполнить следующие требования:

- Настроить журналирование событий компонентов FreeIPA.

- Настроить Syslog-демон для взаимодействия с SIEM.

- Настроить межсетевое взаимодействие между источником FreeIPA и SIEM.

## Настройка источника

### Общая информация об источнике

FreeIPA (Free Identity, Policy and Audit) — служба каталогов, обеспечивающая централизованную проверку подлинности, авторизацию и контроль за аккаунтами пользователей в Linux-среде. FreeIPA разработана для дистрибутивов Linux, основанных на коде Red Hat (Fedora, Red Hat Enterprise Linux, Alt Linux).

FreeIPA состоит из следующих компонентов:

- Центр распределения ключей (KDC), использующий MIT Kerberos (web.mit.edu/kerberos/), реализацию Kerberos от Массачусетского технологического института.

- LDAP-сервер, основанный на 389 Directory Server (port389.org).

- Центр сертификации (CA), основанный на Dogtag (dogtagpki.org).

- DNS-сервер BIND.

- Веб-интерфейс Red Hat Identity Management, представляющий собой JavaScript-приложение под управлением Apache2 HTTP Server.

- Клиентская часть, основанная на System Security Services Daemon - SSSD (sssd.io), позволяющем обращаться к удаленным механизмам аутентификации.

#### Подсистема аудита, ее возможности

FreeIPA не реализует возможность централизованного хранения логов, поэтому каждая составная часть FreeIPA ведет собственные журналы событий.

Компоненты FreeIPA ведут следующие журналы:

Журналы Kerberos (KDC)

При установке службы Kerberos в конфигурационном файле этой службы /etc/krb5.conf указываются настройки записи журналов в файлы, находящиеся в каталоге /var/log:

- /var/log/krb5libs.log.

- /var/log/krb5kdc.log – журнал демона krb5-kdc, содержит информацию об успешных/неуспешных попытках Kerberos-аутентификации пользователей, выдаче билетов Kerberos.

- /var/log/kadmind.log – журнал демона krb5-admin-server, который отвечает за создание и удаление учетных записей пользователей, изменение паролей и др. операции, выполняемые посредством взаимодействия с командным интерфейсом kadmin.

Журналы 389 Directory Server (LDAP)

- /var/log/dirsrv/slapd-*/access содержит информацию о подключениях клиентов, информацию о выполненных операциях LDAP (запросы, добавление, удаление, изменение и т.д.), включен по умолчанию.

- /var/log/dirsrv/slapd-*/errors содержит сообщения об ошибках, включен по умолчанию.

- /var/log/dirsrv/slapd-*/audit содержит записи об изменениях, внесенных в БД и конфигурацию сервера, не ведется по умолчанию.

- /var/log/dirsrv/slapd-*/audit-failure записывает неудачные попытки внесения изменений в БД или конфигурацию сервера, не ведется по умолчанию.

Журналы SSSD

Журналы SSSD расположены в директории /var/log/sssd/, они в основном содержат информацию, необходимую для отладки проблем, возникающих в работе сервиса SSSD.

Журналы Apache

Журналы Apache HTTP Server расположены в директории /var/log/httpd или /var/log/httpd2:

- error_log содержит диагностическую информацию, сообщения об ошибках, возникающих в процессе обработки запросов сервером, ведется по умолчанию. Error_log является одним из основных журналов FreeIPA, так как он содержит информацию об операциях (просмотр, изменение, добавление, удаление), выполняемых над объектами (пользователями, группами, узлами) через API FreeIPA, что включает действия, выполняемые как через веб-интерфейс, так и через командную строку (с помощью команды ipa).

- access_log содержит все запросы, обрабатываемые сервером, не ведется по умолчанию.

### Настройка аудита на источнике

#### Настройка журналирования событий службы Kerberos

Журналирование службы Kerberos включено по умолчанию.

Примечание. При использовании Astra Linux следует настроить доступ к каталогу журнала службы Kerberos (/var/log) для включения записи журналов Kerberos:

1. Открыть файл: krb5-kdc.service;

1. В разделе [Service] в параметре ReadWriteDirectories добавить директорию /var/log:

```
[Service]
ReadWriteDirectories=-/var/tmp /tmp /var/lib/krb5kdc -/var/run /run /var/log
```

1. Сохранить изменения (при использовании редактора nano - Ctrl+X, Y, Enter);

1. Открыть файл krb5-admin-server.service;

1. В разделе [Service] в параметре ReadWriteDirectories добавить директорию /var/log:

```
[Service]
ReadWriteDirectories=-/var/tmp /tmp /var/lib/krb5kdc -/var/run /run /var/log
```

1. Сохранить изменения (при использовании редактора nano - Ctrl+X, Y, Enter);

1. Выполнить перезапуск системных служб с помощью команды:

```
ipactl restart
```

Доступ к каталогу журнала службы Kerberos настроен, запись в журналы службы Kerberos включена.

#### Настройка журналирования событий службы 389 Directory Server

Ведение журналов access и errors службы каталогов 389 Directory Server включено по умолчанию. Необходимо включить ведение журналов audit и audit-failure.

Для этого следует выполнить следующие действия:

- Выполнить команды:

```
dsconf -D "cn=Directory Manager" ldap://<fqdn> config replace nsslapd-auditlog-logging-enabled=on
dsconf -D "cn=Directory Manager" ldap://<fqdn> config replace nsslapd-auditfaillog-logging-enabled=on
```

где <fqdn> - доменное имя FreeIPA-сервера.

Примечание. При использовании Astra Linux SE версии 1.7.4 и выше дополнительно необходимо включить журналирование атрибутов с помощью команды:

```
dsconf -D "cn=Directory Manager" ldap://<fqdn> config replace nsslapd-auditlog-display-attrs=*
```

где <fqdn> - доменное имя.

Для успешного выполнения команд потребуется ввести пароль системной учетной записи Directory Manager, заданный в процессе установки FreeIPA.

В случае возникновения ошибки «команда не найдена» (Рисунок 1) при выполнении команд необходимо указать абсолютный путь до исполняемого файла /usr/sbin/dsconf.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/8ad1422fc7.png)

Ошибка при выполнении команды

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/de2a74f560.png)

Включение ведения журнала audit

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/d77b12b7d9.png)

Включение ведения журнала audit-failure

- В завершении настройки журналирования службы 389 Directory Server проверим пути расположения файлов журналов при помощи команды:

```
dsconf -D "cn=Directory Manager" ldap://<fqdn> config get nsslapd-accesslog nsslapd-errorlog nsslapd-auditlog nsslapd-auditfaillog
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/46b4d84f5d.png)

Пути, по которым расположены журналы службы 389 Directory Server

### Настройка Syslog-демона для взаимодействия с SIEM

В зависимости от используемого syslog-демона настройки могут отличаться. Для определения используемого syslog-демона необходимо выполнить команду:

```
rpm -qa *syslog*
```

В данной инструкции представлен порядок настройки демонов rsyslog и syslog-ng.

#### Настройка rsyslog

Для настройки rsyslog необходимо:

- Определить статус установки службы rsyslogd командой (Рисунок 5).

```
/sbin/rsyslogd -v
```

На экране появится сообщение об ошибке или версия установленной службы. В случае отсутствия службы rsyslogd на узле необходимо произвести установку согласно инструкции по настройке аудита ОС.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/d6a32f73f2.png)

Проверка версии rsyslog

1. Создать конфигурационный файл rsyslog /etc/rsyslog.d/freeipa.conf и добавить в него следующие строки:

Примечание. Перед редактированием конфигурационного файла рекомендуем проверить расположение журнала error.log (error_log), так как оно может отличаться в зависимости от используемого дистрибутива. Абсолютный путь к журналу error.log указан в конфигурационном файле Apache HTTP Server httpd.conf. При необходимости скорректировать абсолютный путь к журналу error.log (error_log) в представленной ниже конфигурации.

Примечание. <$REALM> в пути файлов журналов необходимо заменить на название домена. Точное расположение журналов /var/log/dirsrv/slapd-<$REALM>/access, /var/log/dirsrv/slapd-<$REALM>/errors и /var/log/dirsrv/slapd-<$REALM>/audit можно узнать, выполнив команду dsconf с параметром config get (Рисунок 4).

```
#### MODULES ####
module(load="imfile" mode="inotify")
#### GLOBAL DIRECTIVES ###
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
#### RULES ####
input(type="imfile" File="/var/log/krb5kdc.log" Tag="FreeIPA" Facility="local6")
input(type="imfile" File="/var/log/kadmind.log" Tag="FreeIPA " Facility="local6")
input(type="imfile" File="/var/log/dirsrv/slapd-<$REALM>/access" Tag="FreeIPA" Facility="local6")
input(type="imfile" File="/var/log/dirsrv/slapd-<$REALM>/errors" Tag="FreeIPA" Facility="local6")
input(type="imfile" File="/var/log/dirsrv/slapd-<$REALM>/audit" Tag="FreeIPA" Facility="local6" startmsg.regex="^time: [0-9]+")
input(type="imfile" File="/var/log/httpd2/error_log" Tag="FreeIPA" Facility="local6")
local6.*@<адрес агента>:514
```

- Для обновления конфигурации перезапустить syslog-демон командой:

```
systemctl restart rsyslog
```

- Выполнить команду:

```
systemctl status rsyslog
```

Для проверки статуса службы rsyslog и убедиться, что она активна – active (running) (Рисунок 6). Если служба rsyslog неактивна, следует запустить ее командой:

```
systemctl start rsyslog
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/e5f35bc6fb.png)

Проверка статуса службы rsyslog

- Включить автозапуск службы rsyslog командой:

```
systemctl enable rsyslog
```

Отправка событий FreeIPA на агент SIEM настроена.

#### Настройка syslog-ng

Если отправка событий по syslog с источника ранее не настраивалась и необходимо настроить отправку и событий ОС, и событий подсистемы FreeIPA, необходимо:

- Определить статус установки службы syslog-ng командой (Рисунок 7).

```
/sbin/syslog-ng -V
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/3ea26ac691.png)

Проверка версии syslog-ng

- Если появилось сообщение об ошибке, установить пакет syslog-ng командой:

```
apt-get install -y syslog-ng
```

- Создать в директории /etc/syslog-ng/conf.d/ файл siem.conf со следующим содержимым:

Примечание. <$REALM> в пути файлов журналов необходимо заменить на название домена. Точное расположение журналов /var/log/dirsrv/slapd-<$REALM>/access, /var/log/dirsrv/slapd-<$REALM>/errors и /var/log/dirsrv/slapd-<$REALM>/audit можно узнать, выполнив команду dsconf с параметром config get (Рисунок 4).

Перед редактированием конфигурационного файла рекомендуем проверить расположение журнала error.log (error_log), так как оно может отличаться в зависимости от используемого дистрибутива. Абсолютный путь к журналу error.log указан в конфигурационном файле Apache HTTP Server httpd.conf. При необходимости скорректировать абсолютный путь к журналу error.log (error_log) в представленной ниже конфигурации.

```
source ipa {
    file("/var/log/dirsrv/slapd-<$REALM>/audit" flags(no-parse) default-priority(info) multi-line-mode(regexp) multi-line-prefix("time: [0-9]+") flags(no-multi-line));
    file("/var/log/dirsrv/slapd-<$REALM>/access" flags(no-parse) default-priority(info));
    file("/var/log/dirsrv/slapd-<$REALM>/errors" flags(no-parse) default-priority(info));
    file("/var/log/krb5kdc.log" flags(no-parse) default-priority(info));
    file("/var/log/kadmind.log" flags(no-parse) default-priority(info));
    file("/var/log/httpd2/error_log" flags(no-parse) default-priority(info));
};
destination d_remote_server { udp("x.x.x.x" port(514)); };
# x.x.x.x - адрес агента, на который необходимо отправлять события
log { source(sys); source(ipa) ;destination(d_remote_server); };
```

sys – название блока конфигурации типа source, содержащего директиву system(), можно посмотреть в конфигурационном файле /etc/syslog-ng/syslog-ng.conf. При необходимости изменить название на соответствующее

- Убедиться в наличии в файле /etc/syslog-ng/syslog-ng.conf следующей строки (добавить или раскомментировать строку, если она отсутствует):

```
@include "/etc/syslog-ng/conf.d/*.conf"
```

- Перезапустить syslog-ng командой:

```
service syslog-ng restart
```

- Проверить статус syslog-ng командой:

```
service syslog-ng status
```

Вывод должен быть без ошибок, а состояние службы в статусе active.

- Добавить службу в автозапуск:

```
systemctl enable syslog-ng
```

Отправка событий FreeIPA на агент SIEM настроена.

Если отправка событий источника с помощью демона syslog-ng ранее уже была настроена, то необходимо:

- Определить, в каком конфигурационном файле (/etc/syslog-ng/syslog-ng.conf или файл *.conf, расположенный в директории /etc/syslog-ng/conf.d/) ранее была настроена отправка событий на SIEM агент – файл должен содержать блок destination с IP-адресом и портом агента. Пример конфигурации:

```
destination d_remote_server { udp("x.x.x.x" port(514)); };
```

- Добавить в конфигурационный файл, содержащий вышеуказанную конфигурацию, следующее содержимое:

Примечание. <$REALM> в пути файлов журналов необходимо заменить на название домена. Точное расположение журналов /var/log/dirsrv/slapd-<$REALM>/access, /var/log/dirsrv/slapd-<$REALM>/errors и /var/log/dirsrv/slapd-<$REALM>/audit можно узнать, выполнив команду dsconf с параметром config get (Рисунок 4).

Перед редактированием конфигурационного файла рекомендуем проверить расположение журнала error.log (error_log), так как оно может отличаться в зависимости от используемого дистрибутива. Абсолютный путь к журналу error.log указан в конфигурационном файле Apache HTTP Server httpd.conf. При необходимости скорректировать абсолютный путь к журналу error.log (error_log) в представленной ниже конфигурации.

```
source ipa {
    file("/var/log/dirsrv/slapd-<$REALM>/audit" flags(no-parse) default-priority(info) multi-line-mode(regexp) multi-line-prefix("time: [0-9]+") flags(no-multi-line));
    file("/var/log/dirsrv/slapd-<$REALM>/access" flags(no-parse) default-priority(info));
    file("/var/log/dirsrv/slapd-<$REALM>/errors" flags(no-parse) default-priority(info));
    file("/var/log/krb5kdc.log" flags(no-parse) default-priority(info));
    file("/var/log/kadmind.log" flags(no-parse) default-priority(info));
    file("/var/log/httpd2/error_log" flags(no-parse) default-priority(info));
};
log { source(ipa) ;destination(d_remote_server); };
```

d_remote_server - название блока конфигурации типа destination, в котором при предыдущей настройке syslog-ng были указаны адрес и порт агента. При необходимости изменить название на соответствующее

- Перезапустить syslog-ng командой:

```
service syslog-ng restart
```

- Проверить статус syslog-ng командой:

```
service syslog-ng status
```

Вывод должен быть без ошибок, а состояние службы в статусе active.

- Добавить службу в автозапуск, если ранее не была добавлена:

```
systemctl enable syslog-ng
```

Отправка событий FreeIPA на агент SIEM настроена.

### Настройка сетевой связанности

Для взаимодействия между источником событий сервером FreeIPA и агентом\коллектором SIEM необходимо настроить сетевую связанность по порту 514 UDP. Создать разрешающие правила\сетевые маршруты на сетевом оборудовании между: FreeIPA сервер -> агент SIEM:514 UDP.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес Free IPA сервер | IP-адрес агент\коллектор SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие Free IPA сервер  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «FreeIPA» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://www.freeipa.org/page/Documentation.html#by-component>
- <https://www.freeipa.org/page/Centralized_Logging>
- <https://docs.altlinux.org/ru-RU/domain/10.2/html/freeipa/ch09.html>
- <https://wiki.astralinux.ru/pages/viewpage.action?pageId=48763491>
- <https://access.redhat.com/documentation/ru-ru/red_hat_directory_server/12/html/monitoring_server_and_database_activity/assembly_configuring-log-files_monitoring-server-and-database-activities#doc-wrapper>
