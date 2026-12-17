# ADB — подключение к Solar SIEM и настройка аудита

## Введение

Arenadata DB (ADB)  —  это распределенная аналитическая СУБД, построенная на базе MPP-системы с открытым исходным кодом Greenplum. Она предназначена для хранения и обработки больших объемов структурированных и полуструктурированных данных (до десятков петабайт).

В инструкции описаны настройки подсистемы аудита Arenadata DB для сбора и анализа событий в Solar SIEM.

## Требования для подключения Arenadata DB к Solar SIEM

Для подключения Arenadata DB к Solar SIEM необходимо выполнить требования:

- Произвести настройку аудита.

- Произвести настройку syslog-демона.

- Проверить сетевое взаимодействие коллектора SIEM c мастером и сегментами Arenadata DB.

## Инструкция по настройке Arenadata DB

### Общая информация по источнику

С помощью настройки аудита производится отслеживание следующих видов событий:

- ALTER ROLE – изменение параметров роли.

- DROP ROLE – удаление роли.

- CREATE ROLE – создание ролей.

- ALTER DABABASE – изменение базы данных (добавление, удаление, изменение).

- DROP DABABASE – удаление базы данных.

- CREATE DABABASE – создание базы данных.

- CREATE/DROP TABLE – создание/удаление таблиц.

- Ошибки различного рода, в том числе неуспешный доступ к БД, выполнение неверных запросов.

- Внесение информации в таблицы.

### Настройка аудита

Данные настройки следует произвести на сегментах ADB в роли Master и Primary.

1. Внесите изменения в конфигурационный файл postgres.conf (стандартное расположение: /data1/master/gpseg-1/postgresql.conf).

```
gpconfig -c log_checkpoints -v OFF
gpconfig -c log_connections -v ON
gpconfig -c log_disconnections -v ON
gpconfig -c log_error_verbosity -v default
gpconfig -c log_hostname -v ON
gpconfig -c log_min_error_statement -v INFO
gpconfig -c log_min_messages -v INFO
```

1. Перезапустите сервис ADB GreenPlum через ADCM.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/4d00e7a56b.jpeg)

Рисунок 1

1. Проверьте состояние опций (успешность включения):

```
gpconfig -s log_checkpoints
gpconfig -s log_connections
gpconfig -s log_disconnections
gpconfig -s log_error_verbosity
gpconfig -s log_hostname -v ON
gpconfig -s log_min_error_statement -v INFO
gpconfig -s log_min_messages -v INFO
```

Настройка аудита завершена. Произведите настройку syslog-демона. (пункт 3.3 Настройка syslog-демона для взаимодействия с SIEM).

### Настройка syslog-демона для взаимодействия с SIEM

> Внимание!

> Выполните инструкцию ниже на каждом узле кластера, события с которого вы хотите экспортировать.

В зависимости от используемого syslog-демона настройки могут отличаться. Для определения используемого syslog-демона выполните команду:

```
rpm -qa *syslog*
```

В данной инструкции мы рассмотрим процесс установки и настройки rsyslog.

1. Определить статус установки службы rsyslogd командой

```
/sbin/rsyslogd -v
```

1. На экране появится сообщение об ошибке или версия установленной службы (см. Рисунок 2):

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/32432352fb.png)

Рисунок 2

1. Если появилось сообщение об ошибке, установите пакет rsyslog командой:

```
apt-get install rsyslog
```

1. После установки службы rsyslog, включить командой:

```
sudo systemctl enable rsyslog.d
```

1. Проверьте наличие пакетов rsyslog-journal и rsyslog-classic командами:

```
rpm -qa rsyslog-journal
rpm -qa rsyslog-classic
```

Если пакеты установлены, удалите их командами:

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

Закомментируйте загрузку модуля "imjournal":

```
#module(load="imjournal")
```

В случае отсутствия модуля "imuxsock" в том же конфиге, добавьте строку:

```
module(load="imuxsock")
```

1. Создайте в директории /etc/rsyslog.d/ файл siem.conf со следующим содержимым:

Для сегмента в роли Master и для сегмента в роли Standby:

```
#### MODULES ####
module(load="imfile" mode="inotify")  # Модуль для чтения файлов
#### GLOBAL DIRECTIVES ###
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
#### RULES ####
input(type="imfile" File="путь до логов " Tag="ADB" Facility="local5")
# Игнорировать все логи, где встречается \"select
if $msg contains_i 'select' and not ($msg contains_i 'insert into') then ~
# Отправка всех логов с тегом "ADB" в SIEM
if $programname == 'ADB' then @адрес агента:порт
```

Для сегментов в ролях Primary и Mirror:

```
#### MODULES ####
module(load="imfile" mode="inotify")  # Модуль для чтения файлов
#### GLOBAL DIRECTIVES ###
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
#### RULES ####
input(type="imfile" File="путь до логов " Tag="ADB-<роль>-<сегмент>" Facility="local5")
input(type="imfile" File="путь до логов " Tag="ADB-<роль>-<сегмент>" Facility="local5")
…
input(type="imfile" File="путь до логов " Tag="ADB-<роль>-<сегмент>" Facility="local5")
input(type="imfile" File="путь до логов " Tag="ADB-<роль>-<сегмент>" Facility="local5")
# Отправка логов с тегом "ADB" в SIEM
if $programname startswith 'ADB-' and ($msg contains 'ERROR:' or $msg contains 'FATAL:' or $msg contains 'connection authorized:' or $msg contains 'disconnection:') then @адрес агента:порт
```

1. где:

1. роль – это предпочтительная роль сегмента, значения primary или mirror

1. сегмент – это код сегмента в формате gpsegN. N – это порядковый номер сегмента

> Примечание –

> Сегментный сервер всегда содержит более одного сегмента

1. Перезапустите ADB через консоль ADCM и службу rsyslog командой:

```
systemctl restart rsyslog
```

1. Убедиться, что статус служб – Active, командами (см. Рисунок 3):

```
systemctl status rsyslog
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/cc41885fa5.png)

Рисунок 3

Если служба rsyslog в статусе inactive, произвести запуск команды:

```
systemctl start rsyslog
```

1. Перезагрузить хост командой:

```
sudo systemctl reboot
```

1. Отправка событий настроена.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий ADB и коллектором SIEM необходимо разрешить доступ по 514 UDP и 1468 TCP. От источника событий к коллектору SIEM.

Таблица 1

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес ADB | IP-адрес коллектора SIEM | 514 (UDP), 1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие ADB  коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «ADB» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://docs.arenadata.io/ru/ADB/current/introduction/intro.html>
