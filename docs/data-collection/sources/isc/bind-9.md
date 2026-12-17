# BIND 9 — подключение к Solar SIEM и настройка аудита

## Введение

BIND (/ˈbaɪnd/) — это набор программного обеспечения для взаимодействия с системой доменных имен (DNS). Его наиболее известный компонент, названный (произносится как name-dee: /ˈneɪmdiː/, сокращение от имени демона), выполняет обе основные роли DNS-сервера, действуя как авторитетный сервер имен для зон DNS и как рекурсивный преобразователь в сети. По состоянию на 2015 год это наиболее широко используемое программное обеспечение сервера доменных имен и фактический стандарт для Unix-подобных операционных систем. В пакет также входят различные инструменты администрирования, такие как nsupdate и dig, а также библиотека интерфейса преобразователя DNS.

## Требования для подключения BIND к Solar SIEM

Для подключения DNS сервера BIND 9 к Solar SIEM необходимо выполнить требования:

- Настроить журналирование на DNS сервере BIND 9.

- Настроить отправку событий по Syslog.

- Настройка сетевого взаимодействия между DNS сервером BIND 9 и SIEM.

При использовании в IT-инфраструктуре организации межсетевого экрана или других средств для контроля сетевого трафика требуется настроить в них правила, разрешающие трафик между узлом источника и коллектора SIEM через порты UDP 514 или TCP 1468 (в зависимости от используемого протокола) в направлении коллектора SIEM.

## Настройка источника

### Подключение BIND

DNS сервер BIND 9.11, 9.9.x поддерживает запись событий стандарта syslog и отправку их на внешний syslog-сервер. На источнике событий DNS сервере BIND нужно настроить журналирование, создать файл с параметрами службы rsyslog, указать в нем IP-адрес коллектора SIEM.

#### Настройка журналирования

#### Для версии BIND 9.9.x

1. Откройте конфигурационный файл named.conf, расположенный в каталоге /etc.

1. Добавить в секцию logging {} следующие строки:

```
logging {
 channel sample_log {
 syslog local6;
severity debug;
print-time no;
print-severity no;
print-category no;
};
 category default {sample_log;};
 category client {sample_log;};
 category config {sample_log;};
 category database {sample_log;};
 category dnssec {sample_log;};
 category queries {sample_log;};
 category resolver {sample_log;};
category security {sample_log;};
category update {sample_log;};
category update-security {sample_log;};
category xfer-in {sample_log;};
category xfer-out {sample_log;};
 };
```

1. Сохраните конфигурационный файл.

1. Перезапустить службу named:

```
systemctl reload named
```

Журналирование настроено.

#### Для версии BIND 9.11

1. Откройте конфигурационный файл named.conf, расположенный в каталоге /etc.

1. Добавить в секцию logging {} следующие строки:

```
logging {
 channel siem_syslog {
    syslog local6;
    severity dynamic;
    print-category yes;
    print-time yes;
    print-severity yes;
};
category client { siem_syslog; };
category cname { siem_syslog; };
category config { siem_syslog; };
category database { siem_syslog; };
category default { siem_syslog; };
category delegation-only { siem_syslog; };
category dispatch { siem_syslog; };
category dnssec { siem_syslog; };
category dnstap { siem_syslog; };
category edns-disabled { siem_syslog; };
category general { siem_syslog; };
category lame-servers { siem_syslog; };
category network { siem_syslog; };
category notify { siem_syslog; };
category queries { siem_syslog; };
category query-errors { siem_syslog; };
category rate-limit { siem_syslog; };
category resolver { siem_syslog; };
category rpz { siem_syslog; };
category security { siem_syslog; };
category spill { siem_syslog; };
category trust-anchor-telemetry { siem_syslog; };
category unmatched { siem_syslog; };
category update { siem_syslog; };
category update-security { siem_syslog; };
category xfer-in { siem_syslog; };
category xfer-out { siem_syslog; };
 };
```

1. Сохраните конфигурационный файл

1. Перезапустить службу named:

```
systemctl reload named
```

Журналирование настроено.

#### Настройка rsyslog

Данный пункт необходимо выполнять в случае, если отправка событий по syslog с данного источника ранее не настраивалась.

1. В конфигурационном файле /etc/rsyslog.conf добавить:

```
local6.* @<IP-адрес коллектора SIEM>
```

1. Перезапустить службу rsyslog:

```
systemctl restart rsyslog
```

Конфигурационный файл службы настроен.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий DNS сервером BIND и коллектором SIEM необходимо разрешить доступ по 514 UDP или 1468 TCP. От источника событий к коллектору SIEM.

В виде таблицы:

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес DNS сервера BIND | IP-адрес<br>коллектор<br>SIEM | 514 (UDP)\1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие DNS сервера BIND → коллектор<br>SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «BIND 9» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://bind9.readthedocs.io/en/latest/index.html>
