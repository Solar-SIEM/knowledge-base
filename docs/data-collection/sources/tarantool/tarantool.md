# Tarantool — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описаны настройки подсистемы аудита «Tarantool» для сбора и анализа событий в Solar SIEM.

Tarantool — платформа in-memory вычислений с гибкой схемой данных для эффективного создания высоконагруженных приложений. Включает в себя базу данных и сервер приложений на Lua.

## Требования для подключения Tarantool к Solar SIEM

Для подключения Tarantool к Solar SIEM необходимо выполнить следующие требования:

- произвести настройку аудита на источнике;

- произвести настройку syslog-демона на источнике;

- проверить сетевое взаимодействие агента SIEM с источником, на котором установлен Tarantool.

## Инструкция по настройке Tarantool

### Общая информация по настройке аудита

По умолчанию аудит событий в Tarantool отключен. Аудит в СУБД настраивается при развертывании самого кластера Tarantool, выбранный конфиг прописывается в файл конфигурации – это yaml файл, который заполняется руками на основе документации вендора и кладется в одну директорию со скриптом запуска раскатки кластера. Конфиг аудита прописывается в блоке audit_log, который дописывается в данный файл.

Параметры, которые можно настроить в блоке audit_log представлены в таблице 1.

Таблица 1. Функции блока audit_log

| Функция | Описание | Возможные значения |
| --- | --- | --- |
| audit_log.extract_key | Если установлено значение true, подсистема аудита извлекает и печатает только первичный ключ вместо полных кортежей в событиях DML (space_insert, space_replace, space_delete). В противном случае регистрируются полные кортежи. Опция может быть полезна в случае больших кортежей. | false, true |
| audit_log.file | Указывается название файла для аудита. | <значение>.log |
| audit_log.filter | Включает ведение журнала для указанного подмножества событий аудита. Эта опция принимает следующие значения:<br>Названия событий (например, password_change).<br>Группы событий (например, audit). | „all“, „audit“, „auth“, „priv“, „ddl“, „dml“, „data_operations“, „compatibility“, „audit_enable“, „auth_ok“, „auth_fail“, „disconnect“, „user_create“, „user_drop“, „role_create“, „role_drop“, „user_disable“, „user_enable“, „user_grant_rights“, „role_grant_rights“, „role_revoke_rights“, „password_change“, „access_denied“, „eval“, „call“, „space_select“, „space_create“, „space_alter“, „space_drop“, „space_insert“, „space_replace“, „space_delete“, „custom“ |
| audit_log.format | Формат, который будет использоваться для журнала аудита | „json“, „csv“, „plain“ |
| audit_log.nonblock | Указывает поведение ведения журнала, если система не готова к записи. Если установлено значение true, Tarantool не блокируется во время ведения журнала, если система недоступна для записи, и вместо этого записывает сообщение. Использование этого значения может повысить производительность ведения журнала за счет потери некоторых сообщений журнала. | false, true |
| audit_log.pipe | Указывает канал для назначения журнала аудита. | Пример: 'cronolog audit_tarantool.log' |
| audit_log.spaces | Массив имен пространств, для которых должны регистрироваться события операций с данными (space_select, space_insert, space_replace, space_delete) | Пространства, для которых необходимо настроить аудит |
| audit_log.to | Включить ведение журнала аудита и определить местоположение журнала | „devnull“, „file“, „pipe“, „syslog“ |
| audit_log.syslog.facility | Указывает уровень facility | „auth“, „authpriv“, „cron“, „daemon“, „ftp“, „kern“, „lpr“, „mail“, „news“, „security“, „syslog“, „user“, „uucp“, „local0“, „local1“, „local2“, „local3“, „local4“, „local5“, „local6“, „local7“ |
| audit_log.syslog.identity | Указывает имя приложения для отображения в журналах | По умолчанию: «tarantool» |
| audit_log.syslog.server | Указывает местоположение для сервера syslog. Это может быть путь сокета Unix, начинающийся с «unix:» или номер порта ipv4. | Пример: 'unix:/dev/log' |

Расположение файла с логами по умолчанию: var/log/{{ instance_name }}/audit.log (Расположение логов можно поменять в конфиге, при развертывании кластера).

### Настройки аудита

Настраивать аудит Tarantool можно используя различные комбинации функций, указанных выше, в зависимости от потребностей.

Рекомендуемые настройки аудита:

```
audit_log:
  to: file
  file: 'audit.log'
  filter: [ audit_enable,auth_ok,auth_fail,disconnect,user_create,user_drop,role_create,role_drop,user_disable,user_enable,user_grant_rights,user_revoke_rights,role_grant_rights,role_revoke_rights,password_change,access_denied,space_select,space_create,space_alter,space_drop,space_insert,space_replace,space_delete ]
  format: json
  extract_key: true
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

1. Создать в директории /etc/rsyslog.d/ файл tarantool.conf со следующим содержимым:

```
module(load="imfile" PollingInterval="10")
input(
type="imfile"
File="<путь до файла с логами>"
Tag="tarantool"
Severity="info"
Facility="local6"
readTimeout="5"
)
local6.* @<адрес коллектора>:<порт>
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

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Tarantool сервером и агентом\коллектором SIEM необходимо разрешить доступ по 514 порту (UDP). От источника событий к агенту\коллектору SIEM. Необходимые данные приведены в таблице 2.

Таблица 2. Настройка сетевого взаимодействия

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес Tarantool сервера | IP-адрес агент\коллектор SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие Tarantool сервера  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «Tarantool» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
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

- <https://www.tarantool.io/en/doc/2.11/enterprise/audit_log/>
- <https://www.tarantool.io/ru/doc/latest/reference/configuration/configuration_reference/#audit-log>
