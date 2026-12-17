# ADS — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описаны настройки подсистемы аудита «Arenadata Streaming» для сбора и анализа событий в Solar SIEM.

Arenadata Streaming (ADS) – это платформа потоковой передачи данных в реальном времени, разработанная компанией Arenadata. ADS предназначена для того, чтобы предприятия могли обрабатывать, анализировать и реагировать на большие объемы потоков данных в режиме реального времени.

## Требования для подключения Arenadata Streaming к Solar SIEM

Для подключения Arenadata Streaming к Solar SIEM необходимо выполнить следующие требования:

- произвести настройку аудита на источнике;

- произвести настройку syslog-демона на источнике;

- проверить сетевое взаимодействие агента SIEM с источником, на котором установлен Arenadata Streaming.

## Инструкция по настройке Arenadata Streaming

В ADS штатного средства для централизованного сбора логов нет.

Сервис ADS состоит из нескольких компонентов, на которых аудит настраивается отдельно, соответственно сбор логов происходит тоже из разных файлов в системе.

В данной инструкции будут представлены настройки аудита для следующих компонентов:

- Zookeeper

- Kafka Brocker

- Kafka Connect

- Kafka REST Proxy

### Настройка аудита Zookeeper

Для zookeeper возможно включение аудита следующим способом:

1. На странице Clusters - cluster_name - Services - Zookeeper - Primary configuration - Show advanced - zoo.cfg необходимо добавить параметр:

```
audit.enable: true
```

1. На странице Clusters - cluster_name - Services - Zookeeper - Components - Zookeeper Server - Primary configuration- Show advanced изменить шаблон logback.xml template добавив после тега <configuration>, где указаны все «property name» следующую строку:

```
<property name="zookeeper.auditlog.file" value="zookeeper_audit.log" />
```

1. а перед тегом </configuration> добавить строки строки:

```
<appender name="RFAAUDIT" class="ch.qos.logback.core.rolling.RollingFileAppender">
  <File>${zookeeper.log.dir}/${zookeeper.auditlog.file}</File>
  <encoder>
    <pattern>%d{ISO8601} %p %c: %X %m%n</pattern>
  </encoder>
  <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
    <level>${zookeeper.auditlog.threshold}</level>
  </filter>
  <rollingPolicy class="ch.qos.logback.core.rolling.FixedWindowRollingPolicy">
    <maxIndex>10</maxIndex>
    <FileNamePattern>${zookeeper.log.dir}/${zookeeper.auditlog.file}.%i</FileNamePattern>
  </rollingPolicy>
  <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
    <MaxFileSize>10MB</MaxFileSize>
  </triggeringPolicy>
</appender>
<logger name="org.apache.zookeeper.audit.Slf4jAuditLogger" additivity="false" level="${audit.logger}">
  <appender-ref ref="RFAAUDIT" />
</logger>
```

1. Перезапустить zookeeper. Аудит будет записываться в файл /var/log/zookeeper/zookeeper_audit.log.

### Настройка аудита остальных компонентов ADS

Для остальных компонентов ADS аудит включен по умолчанию. Для Kafka, Kafka Connect, Kafka REST и Schema-registry аудит доступен в отчётах Ranger. Apache Ranger — система безопасности с открытым исходным кодом, обеспечивающая централизованное управление политиками. Ranger имеет сложную структуру, состоящую из трех компонентов: Ranger Admin, Ranger KMS и Ranger User synchronizer.

Ranger Admin — это централизующий интерфейс управления политиками, пользователями и аудитом.

Ranger KMS (Key Management Service) используется для шифрования внутри кластера.

Ranger User synchronizer (UserSync) позволяет Ranger синхронизировать пользователей/группы из внешних систем.

Во время работы компоненты Ranger сохраняют свои логи в несколько файлов. По умолчанию файлы логов хранятся по пути /var/log/ranger/<component>/<file>, где <component> — название компонента Ranger, а <file> — название файла логов. Эти логи можно просмотреть только на хосте, так как они не отображаются в Ranger Admin UI. В таблице 1 представлено описание файлов и к какому компоненту они относятся.

Таблица 1. Компоненты и файлы логов Ranger.

| Компонент | Файл логов | Назначение |
| --- | --- | --- |
| Admin | catalina.out | Логи работы сервиса Tomcat. Здесь содержится все, что выводится в потоки system.out и system.err сервиса Tomcat |
|  | access-localhost<date> | Логи доступа к Tomcat в день <date> |
|  | ranger_admin_sql.log | Логи обращения к DBService |
|  | gc-worker.log | Логи сборщика мусора Ranger Admin |
|  | ranger-admin-<host_fqdn>-ranger.log | Логи работы компонента Ranger Admin |
|  | ranger_admin_perf.log | Логи производительности Ranger |
|  | ranger_db_patch.log | Логи патчей при апгрейдах, установках, миграциях |
| KMS | catalina.out | Логи работы сервиса Tomcat. Здесь содержится все, что выводится в потоки system.out и system.err сервиса Tomcat |
|  | kms-audit-<host_fqdn>-kms.log | Логи аудита компонента Ranger KMS |
|  | ranger-kms-<host_fqdn>-kms.log | Логи работы компонента Ranger KMS |
| UserSync | auth.log | Логи запуска сервиса до перехвата стандартным логером |
|  | usersync-<host_fqdn>-ranger.log | Логи работы компонента Ranger UserSync |

Ниже представлены наиболее интересные файлы для аудита с точки зрения информационной безопасности:

- kms-audit-<host_fqdn>-kms.log

- auth.log

Если для Kafka REST настроена аутентификация, то в Ranger будут отражаться действия сервисного пользователя. В этом случае можно воспользоваться содержимым лог-файла /var/log/kafka-rest/kafka-rest.log.

Также стоит обратить внимание на файл с логами /var/log/kafka/kafka-authorizer.log.

kafka-rest.log — это файл журнала, который используется для отслеживания действий и событий, связанных с Kafka REST API. Он содержит информацию о запросах, ответах, ошибках и других деталях работы API.

kafka-authorizer.log — это файл журнала, который обычно используется в контексте Apache Kafka. Он содержит информацию о событиях, связанных с авторизацией и контролем доступа в Kafka кластере. Этот файл помогает отслеживать, кто имеет доступ к каким топикам, кто пытается получить доступ без прав, а также какие ошибки возникают при авторизации.

Для логирования в Ranger используется фреймворк logback. Файл logback.xml может содержать множество секций, ниже представлено краткое описание используемых секций:

- appender. Тег <appender> представляет собой объект, содержащий информацию, необходимую для логирования: путь к файлу вывода, формат логов, что и когда логировать. Logback предоставляет несколько видов объектов appender, но в Ranger по умолчанию используется только RollingFileAppender.

- Append. Тег <Append> является флагом, определяющим, стоит ли очищать файл перед записью каждый раз.

- File. Тег <File> содержит путь к файлу вывода логов. Если файл по указанному пути не существует, то он будет создан.

- encoder. Объект <encoder> трансформирует событие в массив байтов. Его параметр <pattern> представляет собой layout и определяет как будет выглядеть запись в логах. Здесь можно настроить необходимый формат логов.

- rollingPolicy. Политика, отвечающая за операцию ротации, которая включает в себя перемещение и переименование файлов. Существует несколько политик ротации, но в Ranger используется только TimeBasedRollingPolicy, которая определяет ротацию по времени (например, по дням, неделям и т.д.).

- fileNamePattern. Этот параметр состоит из имени файла и секции %d, которая может содержать формат даты и времени. Если формат не указан, то используется стандартный yyyy-MM-dd. Период ротации выводится исходя из значения этого параметра.

- maxHistory. Определяет, сколько файлов логов может находиться одновременно перед удалением. Когда указанное значение превышается, старые файлы логов асинхронно удаляются.

- cleanHistoryOnStart. Определяет, следует ли очищать историю логов перед началом работы объекта appender.

- logger. Объявление логера. Здесь можно указать уровень логирования.

- appender-ref. Объект appender, который будет использовать этот логер.

- root. Объявление root-логера.

- В logback доступны следующие уровни логирования:

- OFF — логирование отключено.

- ERROR — запись всех ошибок и событий, которые могут привести к непредвиденному поведению.

- WARN — запись всех событий, сигнализирующих о неправильном использовании.

- INFO — запись редких или нерегулярных событий, например, загрузка файла конфигурации.

- DEBUG — запись всех основных событий. Используется для локализации ошибок.

- TRACE — запись всех событий. Имеет смысл использовать для локализации ошибок, если уровень DEBUG недостаточен.

- Каждый последующий уровень логирования также включает в себя логи всех предыдущих уровней.

### Настройка Ranger в ADCM

У каждого компонента Ranger в настройках есть файл-параметр logback.xml, в котором хранятся текущие настройки логирования: формат логирования, файл вывода логов, уровень логирования и максимальное количество записей в истории логов. Чтобы отредактировать этот файл в ADCM, следуйте шагам ниже:

1. На странице Clusters выберите ваш кластер ADPS.

1. Перейдите на вкладку Services и выберите Ranger.

1. Перейдите на вкладку Components. На этой вкладке следует выбрать компонент, для которого вы хотите изменить настройки логирования.

1. Измените параметр logback.xml под ваши нужды, сохраните конфигурацию и перезапустите Ranger.

### Настройка аудита в топиках Kafka

Для настройки аудита чтения сообщений из топиков Kafka используется два способа: извлечение сообщений из топиков напрямую, либо по SSL c сертификатами.

Рассмотрим каждый.

#### Извлечение напрямую rsyslog imkafka

1 Необходимо установить модуль imkafka.

debian like:

```
sudo apt-get install librdkafka-dev
```

alt:

```
sudo apt-get install librdkafka-devel
```

red hat/centos:

```
sudo yum install rsyslog-kafka
```

2 Cоздать конфигурационный файл со сбором и перенаправлением сообщений /etc/rsyslog.d/kafka.conf

```
module(load="imkafka") # загрузка инпут модуля
ruleset(name="sendToSIEM") {
    action(type="omfwd" Target="10.10.10.10" Port="514" protocol="udp") # сислог адрес для перенаправления сообщений
}
input(type="imkafka" topic="topic-name" # имя топика kafka
      broker=["172.16.0.1:9092","172.16.0.2:9092","172.16.0.3:9092"] # перечень брокеров
      consumerGroup="default"
      ruleset="sendToSIEM"
)
```

1. 3 Перезапустить syslog-демон командой:

```
systemctl restart rsyslog
```

1. 4 Убедиться, что статус службы rsyslog – Active, командой

```
systemctl status rsyslog
```

1. 5 Если служба rsyslog в статусе inactive, произвести запуск командой:

```
systemctl start rsyslog
```

#### Извлечение по SSL rsyslog imkafka

Команда эксплуатации генерирует клиентский сертификат в формате JKS (kafka.client.keystore.jks) + иногда выпускается серт доверенного CA (kafka.client.trustore.jks). Передаются jks-сертификаты, пароли к ним и alias.

Для использования JKS вне java софта, требуется конвертация jks в pem формат, посредством keytool и openssl.

bash скрипт для конвертации (jkstopem.sh):

```
#!/bin/bash
srcFolder=$1
keyStore=$1/$2
password=$3
alias=$4
outputFolder=$5
echo $keyStore
echo "Generating certificate.pem"
keytool -exportcert -alias $alias -keystore $keyStore -rfc -file $outputFolder/certificate.pem -storepass $password
echo "Generating key.pem"
keytool -v -importkeystore -srckeystore $keyStore -srcalias $alias -destkeystore $outputFolder/cert_and_key.p12 -deststoretype PKCS12 -storepass $password -srcstorepass $password
openssl pkcs12 -in $outputFolder/cert_and_key.p12 -nodes -nocerts -out $outputFolder/key.pem -passin pass:$password
echo "Generating CARoot.pem"
keytool -exportcert -alias $alias -keystore $keyStore -rfc -file $outputFolder/CARoot.pem -storepass $password
```

1 Предоставление прав на исполнение скрипту jkstopem.sh:

```
chmod +x jkstopem.sh
```

Пример конвертации в pem формат:

```
./jkstopem.sh <source_path_to_jks> <key/trustore_file_name> <key/trustore_password> <alias> <output_folder>
./jkstopem.sh ~/kafka_certs kafka-client_siem.keystore.jks Pa$$w0rd name_cert_alias ~/kafka_certs/keystore
```

2 Чтобы узнать alias можно исполнить команду

```
keytool -list -v -keystore kafka-client_siem.keystore.jks
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/9433db5d20.png)

Рисунок 1. Пример обозначения alias

3 Необходимо установить модуль imkafka.

debian like:

```
sudo apt-get install librdkafka-dev
```

alt:

```
sudo apt-get install librdkafka-devel
```

red hat/centos:

```
sudo yum install rsyslog-kafka
```

4 Cоздать конфигурационный файл со сбором и перенаправлением сообщений /etc/rsyslog.d/kafka.conf

```
module(load="imkafka") # загрузка инпут модуля
ruleset(name="sendToSIEM") {
    action(type="omfwd" Target="10.10.10.10" Port="514" protocol="udp") # сислог адрес для перенаправления сообщений
}
input(type="imkafka" topic="audit-global-events" # имя топика kafka
      broker=["172.21.0.1:9093"] # перечень брокеров
      consumerGroup="default"
      confParam=["security.protocol=ssl", "ssl.ca.location=/home/solar_siem_analyst/kafka_certs/trustore/CARoot.pem", "ssl.key.location=/home/solar_siem_analyst/kafka_certs/keystore/key.pem", "ssl.key.password=Pa$$w0rd", "ssl.certificate.location=/home/solar_siem_analyst/kafka_certs/keystore/certificate.pem"] # передача сертификатов
      ruleset="sendToSIEM"
)
```

1. 5 Перезапустить syslog-демон командой:

```
systemctl restart rsyslog
```

1. 6 Убедиться, что статус службы rsyslog – Active, командой

```
systemctl status rsyslog
```

1. 7 Если служба rsyslog в статусе inactive, произвести запуск командой:

```
systemctl start rsyslog
```

### Настройка syslog-демона

В зависимости от используемого syslog-демона настройки могут отличаться. Для определения используемого syslog-демона выполните команду:

```
rpm -qa *syslog*
```

В данной инструкции мы рассмотрим процесс установки и настройки rsyslog.

1. Определить статус установки службы rsyslogd командой:

```
rsyslogd -version
```

На экране появится сообщение об ошибке или версия установленной службы.

1. Если появилось сообщение об ошибке, установите пакет rsyslog командой:

```
yum install rsyslog
```

1. После установки службы rsyslog, включить командой:

```
systemctl enable rsyslog.d
```

1. Создать в директории /etc/rsyslog.d/ файл ads.conf со следующим содержимым (если аудит какого то из представленных ниже компонентов не требуется, то необходимо убрать соответствующий ему imfile из конфига). Ниже приведены настройки rsyslog и указано на каком хосте какие конфиги прописывать.

1. На хостах, где находится ADPS:

```
module(load="imfile" PollingInterval="10")
input(
type="imfile"
File="/var/log/ranger/kms/kms-audit-<host_fqdn>-kms.log"
Tag="kms_audit"
Severity="info"
Facility="local7"
readTimeout="5"
)
input(
type="imfile"
File="/var/log/ranger/usersync/auth.log"
Tag="usersync_auth"
Severity="info"
Facility="local7"
readTimeout="5"
)
local7.* @<адрес коллектора>:<порт>
```

Для брокера ADS на котором развернут REST API (Для остальных только первый imfile):

```
module(load="imfile" PollingInterval="10")
input(
type="imfile"
File="/var/log/kafka/kafka-authorizer.log"
Tag="authorizer_log"
Severity="info"
Facility="local7"
readTimeout="5"
)
input(
type="imfile"
File="/var/log/kafka-rest/kafka-rest.log"
Tag="rest_log"
Severity="info"
Facility="local7"
readTimeout="5"
)
input(
type="imfile"
File="/var/log/schema-registry/schema-registry.log"
Tag="schema_registry"
Severity="info"
Facility="local7"
readTimeout="5"
)
local7.* @<адрес коллектора>:<порт>
```

На хостах, где находится zookeeper:

```
module(load="imfile" PollingInterval="10")
input(
type="imfile"
File="/var/log/zookeeper/zookeeper_audit.log"
Tag="zookeeper_audit"
Severity="info"
Facility="local7"
readTimeout="5"
)
local7.* @<адрес коллектора>:<порт>
```

1. Перезапустить syslog-демон командой:

```
systemctl restart rsyslog
```

1. Убедиться, что статус службы rsyslog – Active, командой

```
systemctl status rsyslog
```

1. Если служба rsyslog в статусе inactive, произвести запуск командой:

```
systemctl start rsyslog
```

1. Отправка событий настроена.

1. Отметим, что на хостах может быть настроен аудит других систем и Facility="local7" может быть уже занят. Для этого необходимо поменять Facility в настройках данного конфига.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий ADS и агентом\коллектором SIEM необходимо разрешить доступ по 514 порту (UDP). От источника событий к агенту\коллектору SIEM. Необходимые данные приведены в таблице 2.

Таблица 2. Настройка сетевого взаимодействия

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес ADS | IP-адрес агент\коллектор SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие ADS  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «ADS» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Устранение неисправностей

### Отсутствие сетевой связности

1. Проверить связность:

- На SIEM агенте убедиться, что UDP 514 прослушивается. Выполнить команду:

```
netstat -ano | findstr “514”
```

- На источнике отправить тестовое событие на UDP 514 порт на SIEM агент

1. Разрешить сетевое подключение между источником и SIEM агентом на порт UDP 514.

## Дополнительная документация

- <https://docs.arenadata.io/ru/landing-ads/index.html>
- <https://docs.arenadata.io/ru/ADH/current/how-to/zookeeper/logging.html>
- <https://docs.arenadata.io/ru/ADPS/current/how-to/ranger/logging.html>
- <https://arenadata.tech/wp-content/uploads/2024/06/arenadata-streaming_full_07.2024.pdf>
- <https://zookeeper.apache.org/doc/r3.8.4/zookeeperAuditLogs.html>
