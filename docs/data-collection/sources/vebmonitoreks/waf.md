# WAF — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описаны настройки подсистемы аудита Вебмониторэкс WAF для сбора и анализа событий в Solar SIEM.

> Примечание

> Компания Вебмониторэкс ранее носила название Wallarm, в связи с чем в официальной документации остались упоминания старого названия, которые можно будет встретить и далее по тексту.

> Альтернативные названия продукта: Вебмониторэкс: ПроWAF, WebmonitorX WAF, Wallarm WAF.

Вебмониторэкс WAF — это решение для защиты веб‑приложений и API, выполняющее следующие функции:

- Защита от хакерских атак;

- Автоматический поиск уязвимостей.

Вебмониторэкс анализирует все входящие HTTP‑запросы, выявляет среди них вредоносные и блокирует их. Вебмониторэкс собирает метрики со всего сетевого трафика и обрабатывает их в Вычислительном кластере.

- Решение Вебмониторэкс состоит из следующих компонентов:

- Фильтрующая нода Вебмониторэкс. Осуществляет проверку всего сетевого трафика, устанавливается в инфраструктуру компании.

- Вычислительный кластер Вебмониторэкс. Обрабатывает полученные от фильтрующей ноды метрики трафика, сканирует ресурсы компании на наличие уязвимостей.

Вебмониторэкс WAF поддерживает несколько способов интеграции с SIEM-системами:

- Отправка уведомлений через Webhook по HTTPS (не поддерживается SIEM на момент версии 27.2);

- Для доступа к сведениям об атаках и отдельных запросах через API разрешите исходящие подключения от узла интеграции к `api.wallarm.ru` или `api.webmonitorx.ru` по TCP 443. Для описанного ниже приёма по Syslog этот доступ не требуется.

- Данный вариант не тестировался. Подробнее можно узнать в документации 1 - 3.

- Отправка событий WAF‑ноды по syslog.

В данной инструкции будет рассмотрен третий вариант: отправка событий WAF‑ноды по syslog. Данный вариант предполагает отправку событий только по обнаруженным хитам (отдельным запросам), при этом каждое событие содержит более подробную информацию об обработанном запросе (по сравнению со сбором событий по API).

## Требования для подключения Вебмониторэкс WAF к Solar SIEM

Для настройки отправки событий фильтрующей ноды Вебмониторэкс WAF по syslog необходимо:

- Задать расширенный формат логирования Nginx;

- Настроить параметры отправки событий по syslog;

- Проверить сетевую связанность между источником и коллектором SIEM.

## Инструкция по настройке Вебмониторэкс WAF

### Настройка формата логирования Nginx

1. Задать расширенный формат логирования, включающий информацию о типе атаки и другие дополнительные метрики, в блоке http конфигурационного файла nginx.conf:

> Примечание:

1. По умолчанию конфигурационный файл nginx.conf расположен в директории /etc/nginx/

```
log_format wallarm_combined escape=json '{'
'"hostname": "$hostname", '
'"host": "$host", '
'"remote_addr": "$remote_addr", '
'"remote_port": "$remote_port", '
'"remote_user": "$remote_user", '
'"time_local": "$time_local", '
'"request_uri": "$request_uri", '
'"server_protocol": "$server_protocol", '
'"request_method": "$request_method", '
'"request_id": "$request_id", '
'"status": "$status", '
'"body_bytes_sent": "$body_bytes_sent", '
'"upstream_status": "$upstream_status", '
'"upstream_addr": "$upstream_addr", '
'"server_name": "$server_name", '
'"http_host": "$http_host", '
'"http_referer": "$http_referer", '
'"http_user_agent": "$http_user_agent", '
'"http_x_forwarded_for": "$http_x_forwarded_for", '
'"request_time": "$request_time", '
'"upstream_response_time": "$upstream_response_time", '
'"http_content_type": "$http_content_type", '
'"wallarm_request_cpu_time": "$wallarm_request_cpu_time", '
'"wallarm_request_mono_time": "$wallarm_request_mono_time", '
'"wallarm_serialized_size": "$wallarm_serialized_size", '
'"wallarm_is_input_valid": "$wallarm_is_input_valid", '
'"wallarm_attack_type": "$wallarm_attack_type", '
'"wallarm_attack_type_list": "$wallarm_attack_type_list"'
'}';
```

### Настройка отправки событий по syslog

1. Начиная с версии 1.7.1 сервер Nginx самостоятельно отправляет сообщения на syslog-сервер. Для настройки отправки событий необходимо в том же блоке http добавить строку:

```
access_log syslog:server=<IP-адрес коллектора SIEM >, facility=local7, tag=WebmonitorX, severity=info wallarm_combined if=$wallarm_attack_type;
```

1. Перезапустить Nginx командой:

```
sudo systemctl restart nginx
```

Теперь логи обработанных запросов (в случае обнаружения в запросе атаки) будут отправляться в расширенном формате wallarm_combined на удаленный сервер по протоколу syslog.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Вебмониторэкс WAF и коллектором SIEM необходимо разрешить доступ от источника событий Вебмониторэкс WAF к коллектору SIEM по порту 514\UDP.

В виде таблицы:

Таблица 1

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес Вебмониторэкс WAF | IP-адрес коллектора SIEM | 514 (UDP) | Разрешить | Разрешить сетевое взаимодействие нода Вебмониторэкс WAF   коллектор SIEM |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «WAF» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://docs.webmonitorx.ru/user-guides/settings/integrations/webhook/>
- <https://docs.webmonitorx.ru/admin-ru/configure-logging/#%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8](>
- <https://docs.webmonitorx.ru/admin-ru/configure-logging/>
- <https://docs.wallarm.com/user-guides/events/check-attack/>
- <https://community.centminmod.com/threads/how-to-configure-nginx-for-json-based-access-logging.19641/>
