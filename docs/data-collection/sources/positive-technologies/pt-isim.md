# PT ISIM — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описано подключение PT Industrial Security Incident Manager к Solar SIEM для сбора событий и расследования инцидентов.

PT ISIM — это система глубокого анализа трафика в технологических сетях (industrial NTA), основной инструмент для обеспечения киберустойчивости промышленных инфраструктур. PT ISIM разбирает трафик общесетевых и промышленных протоколов на периметре и внутри сети, выявляет атаки и потенциально опасные действия, предоставляет информацию для расследования инцидентов.

## Требования для подключения к Solar SIEM

Для подключения PT Industrial Security Incident Manager к Solar SIEM необходимо выполнить требования:

- Получить доступ к консоли PT ISIM.

- Подготовить\использовать учетная запись с ролью администратора.

- Настроить Syslog-демон для взаимодействия с SIEM.

- Настроить сетевое взаимодействие между PT ISIM и SIEM.

- Подготовить SIEM для сбора событий от PT ISIM.

Настройку PT ISIM нужно выполнять от имени учетной записи с ролью администратора. Настройку ОС инстанса PT ISIM нужно выполнять от имени учетной записи root.

## Настройка источника

### Настройка отправки инцидентов

Для настройки отправки инцидентов в SIEM нужно через веб-интерфейс источника PT ISIM настроить отправку инцидентов на внешний syslog-сервер и настроить формат сообщений об инцидентах.

#### Настройка отправки инцидентов на внешний syslog-сервер

Чтобы настроить отправку сообщений об инцидентах на внешний syslog-сервер:

1. Войдите в веб-интерфейс источника;

1. В блоке параметров Отправка сообщений об инцидентах в syslog включите отправку сообщений об инцидентах;

1. Введите IP-адрес или доменное имя узла агента\коллектора SIEM;

1. Выберите транспортный протокол UDP и введите номер порта 514;

Примечание: Вы можете использовать порт TCP 1468 после добавления его в правила

межсетевого экрана источника ptisim-firewall (см. ниже).

1. Нажмите кнопку Сохранить.

Отправка сообщений об инцидентах настроена.

#### Настройка формата сообщений об инцидентах

Формат сообщений об инцидентах определяется с помощью шаблонов. Шаблоны хранятся в каталоге /opt/ptisim/lib/ptisim-httpapi/templates/incidents/notify. Каждому типу сообщений в этом каталоге соответствует свой шаблон:

- incident_create_message/syslog — обнаружен новый инцидент;

- incident_status_message/syslog — изменен статус инцидента;

- incident_progress_message/syslog — зафиксирован новый этап инцидента.

Для того чтобы в SIEM инциденты обрабатывались корректно, необходимо в каждом шаблоне изменить набор дополнительных полей инцидента вида `{{<Поле инцидента>}}`.

Пример шаблона сообщений об обнаружении инцидентов:

```
{% include "incidents/notify/_syslog_base.html" %}
Created `{{incident.id}}` `{{ incident.type }}` incident at step {{ incident.progress }}/{{ incident.capacity }} `{{ incident_url }}` `{{incident.status}}` `{{incident.start.replace(' UTC','')}}` `{{incident.src_ip}}` `{{incident.src_mac}}` `{{incident.dst_ip}}` `{{incident.dst_mac}}` `{{incident.group}}` `{{station_name}}` `{{incident.end.replace(' UTC','')}}` `{{incident.origin}}`
{# all available fields /opt/ptisim/etc/fullview/httpapi.conf.d/incidents-notifyfields.yaml #}
```

Примечание. Для версии источника 3.1 или выше первая строка шаблона имеет вид {% include "alerts/notify/_syslog_base.html" %}.

Оптимальный набор полей представлен в Приложении 5.1

#### Рекомендуемая конфигурация для отправки событий

1. Изменить файл: /opt/ptisim/lib/ptisim-httpapi/templates/incidents/notify/_syslog_base.html

```
{{ ip }} : isim_events: {"capacity": "{{ incident.capacity }}", "dst_ip": "{{ incident.dst_ip }}", "dst_mac": "{{ incident.dst_mac }}", "end": "{{ incident.end }}", "id": "{{ incident.incident_id }}", "progress": "{{ incident.progress }}", "severity": "{{ incident.severity }}", "src_ip": "{{ incident.src_ip }}", "src_mac": "{{ incident.src_mac }}", "start": "{{ incident.start }}", "status": "{{ incident.status }}", "type": "{{ incident.type }}","category":"{{ incident.group }}", "message": "{{ text }}"}
```

1. Рестарт сервиса ptisim-core

```
systemctl restart ptisim-core
```

Пример событий в необработанном виде:

```
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Host` incident at step 1/1http://10.0.213.26/httpapi/incidents/39665427
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Host` incident at step 1/1http://10.0.213.26/httpapi/incidents/61492254
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Connection_ARP` incident at step 1/1http://10.0.213.26/httpapi/incidents/97800079
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Connection_ARP` incident at step 1/1http://10.0.213.26/httpapi/incidents/97800078
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Host` incident at step 1/1http://10.0.213.26/httpapi/incidents/14175055
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Connection_Zabbix` incident at step 1/1http://10.0.213.26/httpapi/incidents/82580490
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Connection_ARP` incident at step 1/1http://10.0.213.26/httpapi/incidents/49339992
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Connection_DNS` incident at step 1/1http://10.0.213.26/httpapi/incidents/63701452
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Host` incident at step 1/1http://10.0.213.26/httpapi/incidents/22681287
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `Unauthorized_Connection_UDP` incident at step 1/1http://10.0.213.26/httpapi/incidents/67484848
Mar 29 15:48:36 10.0.213.26 : 2019-03-29T15:48:36Z:[critical]:Created `DNS_Server_Replace` incident at step 1/1http://10.0.213.26/httpapi/incidents/29824133
Mar 29 15:49:40 10.0.213.26 : 2019-03-29T15:49:40Z:[critical]:Created `Internet_Detect` incident at step 2/2 http://10.0.213.26/httpapi/incidents/57056020
Mar 29 15:49:40 10.0.213.26 : 2019-03-29T15:49:40Z:[critical]:Created `Internet_Detect` incident at step 1/2 http://10.0.213.26/httpapi/incidents/36183187
Mar 29 15:50:28 10.0.213.26 : 2019-03-29T15:50:28Z:[critical]:Incident `Unauthorized_Host` changed status to `in_progress` from `open`http://10.0.213.26/httpapi/incidents/03163934
Mar 29 15:50:28 10.0.213.26 : 2019-03-29T15:50:28Z:[critical]:Incident `Unauthorized_Host` changed status to `in_progress` from `open`http://10.0.213.26/httpapi/incidents/16633535
Mar 29 15:50:28 10.0.213.26 : 2019-03-29T15:50:28Z:[critical]:Incident `Unauthorized_Host` changed status to `in_progress` from `open`http://10.0.213.26/httpapi/incidents/70131028
Mar 29 15:50:28 10.0.213.26 : 2019-03-29T15:50:28Z:[critical]:Incident `Unauthorized_Host` changed status to `in_progress` from `open`http://10.0.213.26/httpapi/incidents/27554880
Mar 29 15:50:28 10.0.213.26 : 2019-03-29T15:50:28Z:[critical]:Incident `Unauthorized_Host` changed status to `in_progress` from `open`http://10.0.213.26/httpapi/incidents/60428762
Mar 29 15:51:23 10.0.213.26 : 2019-03-29T15:51:23Z:[critical]:Incident `Internet_Detect` changed status to `closed` from `open`http://10.0.213.26/httpapi/incidents/38265547
Mar 29 15:51:23 10.0.213.26 : 2019-03-29T15:51:23Z:[critical]:Incident `Internet_Detect` changed status to `closed` from `open`http://10.0.213.26/httpapi/incidents/62794884
Mar 29 15:51:23 10.0.213.26 : 2019-03-29T15:51:23Z:[critical]:Incident `Internet_Detect` changed status to `closed` from `open`http://10.0.213.26/httpapi/incidents/80060351
Mar 29 15:51:23 10.0.213.26 : 2019-03-29T15:51:23Z:[critical]:Incident `Internet_Detect` changed status to `closed` from `open`http://10.0.213.26/httpapi/incidents/24471691
Mar 29 15:52:17 10.0.213.26 : 2019-03-29T15:52:17Z:[critical]:Incident `Unauthorized_Host` changed status to `closed` from `in_progress`http://10.0.213.26/httpapi/incidents/03163934
Mar 29 15:52:17 10.0.213.26 : 2019-03-29T15:52:17Z:[critical]:Incident `Unauthorized_Host` changed status to `closed` from `in_progress`http://10.0.213.26/httpapi/incidents/16633535
Mar 29 15:52:17 10.0.213.26 : 2019-03-29T15:52:17Z:[critical]:Incident `Unauthorized_Host` changed status to `closed` from `in_progress`http://10.0.213.26/httpapi/incidents/70131028
Mar 29 15:52:17 10.0.213.26 : 2019-03-29T15:52:17Z:[critical]:Incident `Unauthorized_Host` changed status to `closed` from `in_progress`http://10.0.213.26/httpapi/incidents/27554880
Mar 29 15:52:17 10.0.213.26 : 2019-03-29T15:52:17Z:[critical]:Incident `Unauthorized_Host` changed status to `closed` from `in_progress`http://10.0.213.26/httpapi/incidents/60428762
```

Значение шаблонов по умолчанию можно посмотреть в Приложении 5.2

### Настройка отправки событий

Примечание. Эта инструкция разработана для ОС Debian 9. В других ОС названия служб и расположение конфигурационных файлов могут отличаться.

Для настройки отправки событий в SIEM нужно настроить сохранение событий источника на локальном syslog-сервере и настроить syslog-сервер для перенаправления событий на внешний syslog-сервер.

#### Настройка сохранения событий на локальный syslog-сервер

Чтобы настроить сохранение событий на локальном syslog-сервере:

1. Откройте конфигурационный файл /opt/ptisim/etc/ptisim.conf;

1. В секции core → features в параметре siem укажите true;

1. В секции core → siem в параметре mode укажите json;

1. Перезапустите службу ptisim-core:

```
sudo systemctl restart ptisim-core
```

Сохранение событий на локальный syslog-сервер настроено.

#### Настройка локального syslog-сервер для перенаправления событий

Чтобы на локальном syslog-сервере настроить перенаправление событий на внешний

syslog-сервер:

1. Откройте конфигурационный файл /etc/rsyslog.conf;

1. В секции Modules раскомментируйте строки:

- если нужно получать события на UDP-порт 514:

```
#module(load="imudp")
#input(type="imudp" port="514")
```

- если нужно получать события на TCP-порт 1468:

```
#module(load="imtcp")
#input(type="imtcp" port="1468")
```

1. Добавьте в файл строку с IP-адресом или именем узла, на котором установлен агент\коллектор SIEM:

- если события нужно отправлять на UDP-порт 514:

```
*.* @<IP-адрес агент\коллектор SIEM>:514
```

- если события нужно отправлять на TCP-порт 1468:

```
*.* @@<IP-адрес агент\коллектор SIEM>:1468
```

1. Сохраните конфигурационный файл;

1. Перезапустите службу rsyslog:

```
service rsyslog restsrt
```

#### Добавление порта в правила межсетевого экрана

Чтобы добавить порт TCP 1468 в правила межсетевого экрана источника:

1. Откройте файл /opt/ptisim/etc/secure-iptables.rules;

1. В секции syslog добавьте строки:

```
-A OUTPUT -p tcp --dport 1468 -j ACCEPT
-A INPUT -p tcp --sport 1468 -j ACCEPT
```

1. Перезапустите службу ptisim-firewall:

```
systemctl restart ptisim-firewall.service
```

Порт добавлен в правила межсетевого экрана.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий PT ISIM и агентом\коллектором SIEM необходимо разрешить доступ по 514 UDP или 1468 TCP. От источника событий к агенту\коллектору SIEM.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес PT ISIM | IP-адрес агент\коллектор SIEM | 514 (UDP)\1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие PT ISIM  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «PT ISIM» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Приложение

### Описание полей для сообщений

Оптимальный набор полей представлен ниже.

| Поле | Тип | Возможные значения | Описание |
| --- | --- | --- | --- |
| [incident.id](<https://eur02.safelinks.protection.outlook.com/?url=http%3A%2F%2Fincident.id%2F&data=02%7C01%7CAleksey.Kuzichkin%40se.com%7Cd9e8d903e31f4c5478ce08d6b75b138a%7C6e51e1adc54b4b39b5980ffe9ae68fef%7C0%7C0%7C636897999144101624&sdata=Xi%2B5Da9sADh3pHcKIrqZMQQDIny2fvC%2FKOzPPmA16SA%3D&reserved=0>) | string(8) | not null | цифровой код инцидента (восемь цифр, в виде строки) |
| incident.type | string(256) | not null | тип инцидента (его имя) |
| incident.status | string(16) | open, in_progress, closed, suspend | текущий статус инцидента |
| incident.progress | int | non-negative integer | (для многошаговых инцидентов) показывает текущий прогресс по заведению инцидента |
| incident.capacity | int | non-negative integer | (для многошаговых инцидентов) показывает количество шагов у инцидента |
| incident.critical | int | non-negative integer | (для многошаговых инцидентов) указывает на номер шага, с которого инцидент считается критичным |
| incident.severity | string(16) | default: medium | важность/уровень/значение инцидента (практически нигде не проставляется, и используется значение по умолчанию) |
| incident.impact | string |  | (для киоска) по сути является списком из строк, где описывается поведение киоска, при наличии данного инцидента (например, переход в режим «скомпроментирован»)<br><br>в данный момент находится на переработке, и будет убрано в ближайшее время |
| incident.events | string |  | список из json, содержащий в себе события, по которым был заведён данный инцидент |
| incident.start | timestamp | not null | время заведения инцидента |
| incident.end | timestamp | not null | В зависимости от поля ‘status’:<br>* время закрытия инцидента;<br>* время обновления инцидента; |
| incident.source | string(16) |  | ID из модели, указывающий на узел-источник |
| incident.destination | string(16) |  | ID из модели, указывающий на узел назначения |
| incident.model_state | int | non-negative integer | (?) ID указывающий на состояние модели, в момент заведения инцидента |
| incident.src_ip | string(15) |  | IP-адрес источника |
| incident.src_mac | string(17) |  | MAC-адрес источника |
| incident.dst_ip | string(15) |  | IP-адрес назначения |
| incident.dst_mac | string(17) |  | MAC-адрес назначения |
| incident.favorite | bool | default: false | добавлен инцидент в «избранное» или нет |
| incident.group | string(16) | attack, maintenance, alert; <br>default: attack | описывает к какой группе/типу инцидентов относится данный инцидент |
| incident.suspend_end | timestamp |  | время когда инцидент должен выйти из статуса (status) «suspend» |
| incident.suspend_start | timestamp |  | время, когда инцидент переведен в статус (status) «suspend» |
| change | timestamp | not null, default: now() | время последнего обновления инцидента |
| incident_url | string |  | прямая ссылка на инцидент в UI |
| station_name | string |  | имя станции, заданное при регистрации сенсора |
| now | string |  | текущее время |
| ip | string |  | IP-адрес сенсора |
| level | string | default: critical | с каким уровнем/важностью посылать сообщения в syslog |
| src_ip | string |  | IP-адрес источника (из события - поле «events[0]») |
| dst_ip | string |  | IP-адрес назначения (из события - поле «events[0]») |
| src_mac | string |  | MAC-адрес источника (из события - поле «events[0]») |
| dst_mac | string |  | MAC-адрес назначения (из события - поле «events[0]») |
| text | string |  | описание события (из события - поле «events[0]») |
| type | string |  | тип события (из события - поле «events[0]») |

### Значение шаблонов по умолчанию

По умолчанию шаблон для сообщения выглядит вот так:

en.html

```
{% include "incidents/notify/_syslog_base.html" %}Created `{{ incident.type }}` incident at step {{ incident.progress }}/{{ incident.capacity }} {{ incident_url }}
```

_syslog_base.html

```
{{ ip }} : {{ now }}:[{{ level }}]:
```

Для интеграции с различными SIEM или в зависимости от настроек формат сообщения может быть разный.

Пример шаблона интеграции с SIEM:

en.html

```
{% include "incidents/notify/_syslog_base.html" %}{"capacity": "{{ incident.capacity }}", "dst_ip": "{{ incident.dst_ip }}", "dst_mac": "{{ incident.dst_mac }}", "end": "{{ incident.end }}", "id": "{{ incident.incident_id }}", "progress": "{{ incident.progress }}", "severity": "MEDIUM", "src_ip": "{{ incident.src_ip }}", "src_mac": "{{ incident.src_mac }}", "start": "{{ incident.start }}", "status": "OPEN", "type": "{{ incident.type }}", "url": "https://10.46.ххх.ххх/#/incidents?id={{ incident.incident_id }}"}
```

_syslog_base.html

```
{{ now }}:PTISIM INC:ISIM-SK:
```

## Дополнительная документация

- <https://help.ptsecurity.com/ru-RU/projects/isim/latest/OverviewCenter/241200779>
