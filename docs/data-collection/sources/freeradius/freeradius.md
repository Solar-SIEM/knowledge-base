# FreeRADIUS — подключение к Solar SIEM и настройка аудита

## Введение

Настройте регистрацию событий на источнике «FreeRADIUS» и их передачу в Solar SIEM. Затем проверьте, что коллектор получает события и правильно определяет источник.

### Описание источника

FreeRADIUS – это RADIUS-сервер, предоставляющий услуги централизованной аутентификации и авторизации для устройств, включая коммутаторы, маршрутизаторы, VPN-шлюзы и точки доступа Wi-Fi. Позволяет управлять доступом пользователей к сетевым ресурсам и может интегрироваться с внешними базами данных, такими как SQL, LDAP и Kerberos, для эффективного хранения и извлечения информации о пользователях и устройствах.

Настройка тестировалась в версии FreeRADIUS 3.0 на сервере Debian 10. Подсистема аудита: radiusd.

### Требования для настройки источника

Для настройки источника потребуется:

- Права root администратора на хосте-источнике (сервер RADIUS).

### Сетевые требования

Межсетевое взаимодействие между источником событий и SIEM агентом.

- Протокол\порт: Порт SIEM агента, по умолчанию UDP 514.

- Целевой хост: IP адрес SIEM агента

## Инструкция по настройке источника

### Настройка аудита событий FreeRADIUS

Чтобы настроить аудит событий в системе FreeRADIUS:

- Подключитесь к серверу, на котором установлена система FreeRADIUS, под учётной записью, обладающей административными привилегиями;

- Создайте резервную копию конфигурационного файла FreeRADIUS с помощью команды:

```
sudo cp /etc/freeradius/3.0/radiusd.conf /etc/freeradius /3.0/radiusd.conf.bak
```

- Откройте конфигурационный файл FreeRADIUS для редактирования с помощью команды:

```
sudo nano /etc/freeradius/3.0/radiusd.conf
```

- В секции log измените параметры следующим образом:

```
destination = syslog
syslog_facility = daemon
stripped_names = no
auth = yes
auth_badpass = yes
auth_goodpass = yes
```

- Сохраните конфигурационный файл.

### Настройка Syslog-сервера для отправки событий FreeRADIUS

Отправка событий сервера FreeRADIUS в агент SIEM-а происходит с помощью Syslog сервера. Выбор транспорта Syslog сервера зависит от используемой в ОС. Предпочтение отдается к использованию Rsyslog сервера.

- В каталоге /etc/rsyslog.d/ создайте файл FreeRADIUS-to-siem.conf и добавьте в него следующую строку:

```
If $programname contains 'radiusd' then @<IP-адрес SIEM агента>:<порт агента>
```

- Если вы хотите отправлять события по протоколу TCP, содержимое файла будет таким:

```
If $programname contains 'radiusd' then @@< IP-адрес SIEM агента >:<порт агента >
```

#### Настройка Rsyslog файла

- Создайте резервную копию файла /etc/rsyslog.conf.

- В конфигурационный файл /etc/rsyslog.conf добавьте следующие строки:

```
$IncludeConfig /etc/FreeRADIUS-to-siem.conf
$RepeatedMsgReduction off
```

- Перезапустите службу rsyslog командой:

```
service rsyslog restart
```

- Проверьте статус rsyslog командой:

```
service rsyslog status
```

Вывод должен быть без ошибок, а состояние службы в статусе active.

- Добавьте службу в автозапуск:

```
systemctl enable rsyslog
```

#### Настройка syslog-ng файла

- Создайте резервную копию файла /etc/syslog-ng/syslog-ng.conf.

- В конфигурационном файле /etc/syslog-ng/syslog-ng.conf в блок с фильтрами (filter) добавьте следующие строки:

```
filter radius_audit {
program(“radiusd”)
};
```

- В блок назначения (destination) добавьте следующие строки:

```
destination d_solar_siem {
network(
      "x.x.x.x"  #адрес СИЕМ агента
      port(514)
      transport(udp)
      template("<${PRI}>${ISODATE} ${HOST} ${PROGRAM}: ${MESSAGE}\n")
      template_escape(no)
     );
 };
```

- В блок отправки (log) добавьте следующие строки:

```
log { source(s_src); filter(radius_audit); destination(d_solar_siem); };
```

- Перезапустите syslog-ng командой:

```
service syslog-ng restart
```

- Проверьте статус syslog-ng командой:

```
service syslog-ng status
```

Вывод должен быть без ошибок, а состояние службы в статусе active.

- Добавьте службу в автозапуск:

```
systemctl enable syslog-ng
```

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «FreeRADIUS» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://support.kaspersky.com/help/KUMA/3.0.3/ru-RU/265492.htm>
- <https://www.freeradius.org/radiusd/man/>
- <https://www.networkradius.com/doc/current/raddb/radiusd.html>
