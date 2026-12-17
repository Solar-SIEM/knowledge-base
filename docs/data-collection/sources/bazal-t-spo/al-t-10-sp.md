# Альт 10 СП — подключение к Solar SIEM и настройка аудита

## Введение

«Альт СП» («Альт 10 СП») — дистрибутив операционной системы для серверов и рабочих станций со встроенными программными средствами защиты информации, сертифицированный ФСТЭК России.

В инструкции описаны настройки подсистемы аудита ОС AltLinux 10 SP для сбора и анализа событий в Solar SIEM.

## Требования для подключения к Solar SIEM

Для подключения ОС AltLinux 10 SP к Solar SIEM необходимо выполнить требования:

- Настроить журналирование событий службы auditd со стороны ОС AltLinux 10 SP.

- Настроить Syslog-демон для взаимодействия с SIEM.

- Настроить сетевое взаимодействие между ОС AltLinux 10 SP и SIEM.

## Настройка источника

### Настройка журналирования событий службы auditd AltLinux 8 SP

Для журналирования событий службы auditd на источнике нужно настроить адресацию и формат событий, правила журналирования.

> Примечание:

> Для журналирования событий требуется служба auditd версии 2.6 или выше.

1. Определить статус установки службы auditd командой /sbin/auditctl -v (см. Ошибка! Источник ссылки не найден.):

```
/sbin/auditctl -v
```

На экране появится сообщение об ошибке или версия установленной службы. Если версия установленной службы ниже 2.6, обновите службу согласно рекомендациям производителя ОС.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6a127fc299.png)

Рисунок 1

1. Если появилось сообщение об ошибке, установите службу командой:

```
apt-get install -y audit
```

1. Скопировать конфигурацию сервиса auditd командой:

```
cp /lib/systemd/system/auditd.service /etc/systemd/system/auditd.service
```

1. Внести изменения в созданный файл /etc/systemd/system/auditd.service следующим образом:

```
[Unit]
Description=Security Auditing Service
DefaultDependencies=no
## If auditd is sending or recieving remote logging, copy this file to
## /etc/systemd/system/auditd.service and comment out the first After and
## uncomment the second so that network-online.target is part of After.
## then comment the first Before and uncomment the second Before to remove
## sysinit.target from "Before".
#After=local-fs.target systemd-tmpfiles-setup.service
After=network-online.target local-fs.target systemd-tmpfiles-setup.service rsyslog.service
#Before=sysinit.target shutdown.target
Before=shutdown.target
Conflicts=shutdown.target
RefuseManualStop=yes
ConditionKernelCommandLine=!audit=0
Documentation=man:auditd(8) https://github.com/linux-audit/audit-documentation
[Service]
Type=forking
PIDFile=/run/auditd.pid
ExecStart=/sbin/auditd
## To not use augenrules, copy this file to /etc/systemd/system/auditd.service
## and comment/delete the next line and uncomment the auditctl line.
## NOTE: augenrules expect any rules to be added to /etc/audit/rules.d/
ExecStartPost=-/sbin/augenrules --load
#ExecStartPost=-/sbin/auditctl -R /etc/audit/audit.rules
# By default we don't clear the rules on exit. To enable this, uncomment
# the next line after copying the file to /etc/systemd/system/auditd.service
#ExecStopPost=/sbin/auditctl -R /etc/audit/audit-stop.rules
[Install]
WantedBy=multi-user.target
```

1. После внесения корректировок в /etc/systemd/system/auditd.service выполнить команду:

```
systemctl daemon-reload
```

1. После установки службы auditd, включить командой:

```
systemctl enable auditd.service
```

1. Убедиться, что статус службы auditd – Active, командой (Рис. 2):

```
service auditd status
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/cd9e01b136.png)

Рисунок 2

1. Настройки подсистемы аудита хранятся в конфигурационном файле auditd.conf. В зависимости от версии auditd в настройках подсистемы есть различия. Ниже приведены настройки /etc/audit/auditd.conf для обоих версий.

- для версии auditd до 3.0 – открыть и отредактировать файл /etc/audit/auditd.conf следующим образом:

```
log_file = /var/log/audit/audit.log
log_group = root
log_format = ENRICHED
flush = INCREMENTAL_ASYNC
freq = 20
max_log_file = 8
num_logs = 5
priority_boost = 3
disp_qos = lossy
dispatcher = /sbin/audispd
name_format = FQD
##name = mydomain
max_log_file_action = ROTATE
space_left = 256
space_left_action = SYSLOG
verify_email = yes
action_mail_acct = root
admin_space_left = 128
admin_space_left_action = SYSLOG
disk_full_action = SUSPEND
disk_error_action = SUSPEND
use_libwrap = yes
##tcp_listen_port = 60
tcp_listen_queue = 5
tcp_max_per_addr = 1
##tcp_client_ports = 1024-65535
tcp_client_max_idle = 0
#transport = TCP
#enable_krb5 = no
#krb5_principal = auditd
##krb5_key_file = /etc/audit/audit.key
distribute_network = no
```

- для версии auditd старше 3.0 – открыть и отредактировать файл /etc/audit/auditd.conf следующим образом:

```
#
# This file controls the configuration of the audit daemon
#
local_events = yes
write_logs = yes
log_file = /var/log/audit/audit.log
log_group = root
log_format = ENRICHED
flush = INCREMENTAL_ASYNC
freq = 50
max_log_file = 8
num_logs = 5
priority_boost = 4
name_format = FQD
##name = mydomain
max_log_file_action = ROTATE
space_left = 256
space_left_action = SYSLOG
verify_email = yes
action_mail_acct = root
admin_space_left = 128
admin_space_left_action = SYSLOG
disk_full_action = SUSPEND
disk_error_action = SUSPEND
use_libwrap = yes
##tcp_listen_port = 60
tcp_listen_queue = 5
tcp_max_per_addr = 1
##tcp_client_ports = 1024-65535
tcp_client_max_idle = 0
transport = TCP
krb5_principal = auditd
##krb5_key_file = /etc/audit/audit.key
distribute_network = no
q_depth = 2000
overflow_action = SYSLOG
max_restarts = 10
plugin_dir = /etc/audit/plugins.d
end_of_event_timeout = 2
```

Значения параметров:

- log_file – место расположения и название файла аудита;

- log_format – формат ведения лога. Возможные значения: RAW – сообщения записываются в том виде как их передало ядро; nolog – не писать сообщения; ENRICHED – разрешает информацию (вместо идентификатора, будет указано значение): идентификатор пользователя (uid), идентификатор группы (gid), системный вызов (syscall), архитектуру и адрес сокета перед записью события на диск.;

- priority_boost – приоритет c каким работает демон;

- flush – как будет записываться лог-файл на диск. Возможные значения: none – не использовать политики записи, incremental – лог будет записываться с определенной периодичностью, определенной в параметре freq; data – данные пишутся в файл в синхронном режиме; sync – в синхронном режиме находятся не только данные, но и метаданные файла;

- freq – число событий при котором осуществляется запись данных на диск, используется при значении flush = incremental;

- name_format и name. name_format – определяет порядок разрешения имен хостов. Возможные значения: none – имя не используется;

- max_log_file и max_log_file_action. max_log_file – максимальный размер лог файла в мегабайтах, по достижению которого будет выполнено действие определенное в max_log_file_action. Возможные действия: ignore – ничего не делать; syslog – отправить предупреждение в syslog; suspend – остановить запись событий на диск; rotate – произвести ротацию лог файлов в соответствии с числом num_logs; keep_logs – осуществить ротацию, при этом не удалять старые файлы;

- num_logs – число лог файлов аудита, хранимых на диске, если настроена ротация в параметре max_log_file_action;

- space_left, space_left_action и action_mail_acct. space_left – величина в мегабайтах, определяющая размер оставшегося дискового пространства, при достижении которого, будет выполнено действие space_left_action. Возможные действия: ignore – ничего не делать; syslog – отправить предупреждение в syslog; email – отправить письмо аккаунту определенному в action_mail_acct; exec – выполнить скрипт; suspend – остановить запись на диск, перевести систему в single mode; halt – выключить систему;

- admin_space_left и admin_space_left_action. admin_space_left – величина в мегабайтах оставшегося свободного пространства на диске. Последний шанс для администратора что бы добавить/очистить свободное пространство. Величина должна быть меньше, чем space_left. Действия, которые можно определить в admin_space_left_action аналогичны space_left_action;

- disk_full_action – действия, выполняемые при заполнении всего дискового пространства, аналогичны space_left_action.

- disk_error_action – действия, выполняемые при возникновении дисковой ошибки, аналогичны space_left_action.

1. Все настройки фильтров группируются в файлы правил. Чтобы правила применялись, необходимо создать\скопировать файл “1_audit_solar_siem.rules” с ними в каталог /etc/audit/rules.d/. Обратите внимание на то, что файл с правилами в этой директории должен иметь название *.rules, иначе auditd не прочитает его.

1. Открыть каталог /etc/audit/rules.d/ и скопировать в него файл “1_audit_solar_siem.rules” приложенный к инструкции.

1. Убедиться, что в директории /etc/audit/rules.d/ нет других файлов с правилами, которые могут конфликтовать с предоставленными правилами аудита.

1. Для применения созданных правил аудита и корректной работы необходимо перезапустить службу аудита командой:

```
service auditd restart
```

1. Проверить список активных правил журналирования командой:

```
/sbin/auditctl -l
```

### Настройка отправки событий syslog через audispd

1. Откройте файл syslog.conf:

- если установлена служба auditd версий 3.0 или выше – /etc/audit/plugins.d/syslog.conf.

- если ниже – /etc/audisp/plugins.d/syslog.conf.

1. Для различных версий auditd укажите необходимые параметры в файле syslog.conf из представленных ниже:

- для версии auditd ниже версии 3.0 укажите следующие значения параметров в /etc/audisp/plugins.d/syslog.conf:

```
active = yes
direction = out
path = builtin_syslog
type = builtin
args = LOG_LOCAL6
format = string
```

- для версии auditd выше версии 3.0 укажите следующие значения параметров в /etc/audit/plugins.d/syslog.conf:

```
active = yes
direction = out
path = /sbin/audisp-syslog
type = always
args = LOG_LOCAL6
format = string
```

1. Сохраните файл.

1. Перезапустите службу auditd командой:

```
service auditd restart
```

1. Выполните команду:

```
systemctl status auditd
```

Вывод команды должен содержать audispd (Рис. 3):

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b1604c340b.png)

Рисунок 3

### Настройка syslog-демона для взаимодействия с SIEM

В зависимости от используемого syslog-демона настройки могут отличаться. Для определения используемого syslog-демона выполните команду:

```
rpm -qa *syslog*
```

В данной инструкции мы рассмотрим процесс установки и настройки rsyslog.

1. Определить статус установки службы rsyslogd командой (см. Рис. 4):

```
/sbin/rsyslogd -v
```

На экране появится сообщение об ошибке или версия установленной службы.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/9a9f64ad78.png)

Рисунок 4

1. Если появилось сообщение об ошибке, установите пакет rsyslog командой:

```
apt-get install -y rsyslog
```

1. После установки службы rsyslog, включить командой:

```
systemctl enable rsyslog
```

1. Удалить из директории /etc/rsyslog.d/ файлы 00_common.conf и 08_journal.conf.

1. Создать в директории /etc/rsyslog.d/ файл 20_imuxsock.conf со следующим содержимым:

```
module(load="imuxsock")
```

1. Создать в директории /etc/rsyslog.d/ файл siem.conf со следующим содержимым:

```
$ActionForwardDefaultTemplate RSYSLOG_TraditionalForwardFormat
*.info;mail.none;authpriv.none;cron.none;local3.none;local6.none /var/log/messages
auth.*;authpriv.*;local3.debug;local6.*	@адрес коллектора SIEM:порт
#:programname, contains, "audisp" stop
```

> Примечание –

> Для высоконагруженных систем для снижения нагрузки на подсистему аудита, следует раскомментировать параметр :programname, contains, "audisp" stop

1. Перезапустить syslog-демон командой:

```
systemctl restart rsyslog
```

1. Убедиться, что статус службы rsyslog – Active, командой (Рис. 5):

```
systemctl status rsyslog
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/f3a4f88a64.png)

Рисунок 5

1. Если служба rsyslog в статусе inactive, произвести запуск командой:

```
systemctl start rsyslog
```

> Важно!

> В статусе службы rsyslog может быть ошибка «command 'SystemLogSocketName' is currently not permitted - did you already set it via a RainerScript command (v6+ config)?». Она не влияет на логирование, если служба в статусе active.

1. Отправка событий настроена.

> Примечание –

> Перечисленные далее настройки (пункты 11 – 13) НЕ ЯВЛЯЮТСЯ обязательными и не влияют на отправку событий на коллектор SIEM. Выполнение данных настроек позволит избежать поступления событий auditd в журнал journald.

1. Проверить статус сокета systemd-journald-audit.socket, выполнив команду:

```
systemctl is-active systemd-journald-audit.socket
```

Если сокет неактивен, выполнять шаги 12 – 13 не требуется.

1. Отключить сокет аудита systemd. Для этого выполнить следующие команды:

```
systemctl stop systemd-journald-audit.socket
systemctl disable systemd-journald-audit.socket
systemctl mask systemd-journald-audit.socket
```

1. Перезапустить службу systemd-journald командой:

```
systemctl restart systemd-journald
```

### Настройка логирования команд

1. Откройте каталог /etc/ и скопируйте в него файл “bashrc.audit” приложенный к инструкции.

1. Отредактируйте файл /etc/bashrc (или etc/bash.bashrc), добавив в конец файла строку:

```
source /etc/bashrc.audit
```

> Примечание –

> Если после применения скрипта логирования команд при вводе команд любых команд в bash появляется ошибка «integer expression expected» необходимо в файле /etc/bashrc.audit изменить строку:

> AUDIT_HISTLINE="${AUDIT_CMD%%+([^ 0-9])*}"

> На строку:

> AUDIT_HISTLINE="${AUDIT_CMD%%+(   )*}"

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий ОС AltLinux 10 SP и коллектором SIEM необходимо разрешить доступ по 514\UDP. От источника событий к коллектору SIEM.

Таблица 1

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес ОС AltLinux 10 SP | IP-адрес коллектора SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие ОС AltLinux 10 SP  коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «Альт 10 СП» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)
