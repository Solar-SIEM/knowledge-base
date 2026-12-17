# PT Application Firewall — подключение к Solar SIEM и настройка аудита

## Введение

PT Application Firewall - web application firewall (WAF), система защиты, которая обнаруживает и блокирует атаки, включая атаки из списка OWASP Top 10 и классификации WASC и атаки нулевого дня. PT AF обеспечивает непрерывную защиту приложений, пользователей и инфраструктуры.

## Требования для подключения к Solar SIEM

> ВАЖНО!

> При использовании в IT-инфраструктуре организации межсетевого экрана или

> других средств для контроля сетевого трафика требуется настроить в них правила,

> разрешающие трафик между узлом источника и узлом SIEM через порты UDP 514 или

> TCP 1468 (в зависимости от используемого протокола) в направлении узла SIEM.

Настройку источника нужно выполнять от имени учетной записи администратора источника.

Источник поддерживает запись событий стандарта syslog. Для настройки источника

необходимо:

- В PT AF настроить отправку инцидентов и событий ИБ на внешний syslog-сервер (в качестве которого выступает узел агент\коллектор SIEM);

- Если вы используете PT AF версии 3.7.3 — настроить отправку данных об уязвимостях на внешний syslog-сервер;

- В PT AF настроить отправку системных событий на внешний syslog-сервер.

## Инструкция по настройке

### Настройка PTAF v. 3.7.1 и старше

1. Создаем Actions;

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/82a5f1b4f2.png)

Рисунок 1

1. Заполняем получателя логов, указываем порт, тип сообщений «Attacks»;

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/95d018d104.png)

Рисунок 2

1. В строке Format указываем новый формат:

```
CEF:0|Positive Technologies|Application Firewall|2.0|attacks|%EVENT_ID|%EVENT_INT_SEVERITY|src=%CLIENT_IP act=%ACTION.TYPE deviceProcessName=%ACTION.NAME rt=%TIMESTAMP spt=%CLIENT_PORT app=%CLIENT_PROTO externalId=%TICKET_ID requestClientApplication=%CLIENT_BROWSER requestUserAgent=%CLIENT_USERAGENT cat=%EVENT_TAG.NAME requestMethod=%REQUEST_METHOD requestContext=%REQUEST_HEADERS.Referer bytesIn=%REQUEST_SIZE reason=%EVENT_SPEC request=%REQUEST_PATH suser=%CLIENT_USERNAME duid=%CLIENT_SESSION_ID dpt=%SERVER_PORT dhost=%REQUEST_HOST cs1=%POLICY_NAME cs1Label=POLICY_NAME cs4=%EVENT_TAG.TYPE cs4Label=EVENT_TAG.TYPE cn1=%RESPONSE_CODE cn1Label=ResonseCode flexString1=%POLICY_PROTECTOR flexString1Label=POLICY_PROTECTOR flexString2=%EVENT_DESCRIPTION flexString2Label=EVENT_DESCRIPTION clientCity=%CLIENT_CITY clientRegion=%CLIENT_REGION clientCountryName=%CLIENT_COUNTRY_NAME clientCountryCode=%CLIENT_COUNTRY_CODE flexString3Label=MATCHED.VALUE flexString3=%MATCHED.VALUE cs6Label=REQUEST_BODY cs6=%REQUEST_RAW_BODY
```

> ВАЖНО!

> В случае возникновения ошибки «Incorrect variables: %REQUEST_HEADERS.Referer» в момент

> указания формата необходимо изменить «Referer» на «REFERER» (заглавные буквы).

1. Если нужно применить на конкретную политику, то необходимо выбрать требуемую политику, если нет – сразу выбрать Operations on All;

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6f546f0a6f.png)

Рисунок 3

Для конкретных политик, выбрать необходимую:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/a8efd782c7.png)

Рисунок 4

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/0cc46d5dfd.png)

Рисунок 5

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/30922df103.png)

Рисунок 6

Далее выбираем созданный Action;

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/40a275a827.png)

Рисунок 7

### Настройка PTAF до v. 3.7.1

1. Создаем Actions;

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/f1d8ab6901.png)

Рисунок 8

1. Далее выбираем:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/25c1f56bb1.png)

Рисунок 9

1. Create;

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6b5e9bc76c.png)

Рисунок 10

Формат меняем на:

```
CEF:0|Positive Technologies|Application Firewall|2.0|%EVENT_ID|%EVENT_DESCRIPTION|%EVENT_INT_SEVERITY|src=%CLIENT_IP msg=%EVENT_TAG.DESCRIPTION
act=%ACTION.TYPE deviceProcessName=%ACTION.NAME rt=%TIMESTAMP spt=%CLIENT_PORT externalId=%EVENT_TAG.ID requestClientApplication=%CLIENT_BROWSER
cat=%EVENT_TAG.NAME requestMethod=%REQUEST_METHOD reason=%EVENT_SPEC request=%REQUEST_PATH duser=%CLIENT_USERNAME suser=%CLIENT_USERNAME
suid=%CLIENT_SESSION_ID dpt=%SERVER_PORT dhost=%REQUEST_HOST cs1=%POLICY_NAME cs1Label= POLICY NAME cs2=%POLICY_ID cs2Label=POLICY_ID
cs4=%EVENT_TAG.TYPE cs4Label= EVENT_TAG.TYPE cs5=%POLICY_RULE cs5Label=POLICY_RULE flexString1=%POLICY_PROTECTOR
flexString1Label=POLICY_PROTECTOR cs6Label=REQUEST_BODY cs6=%REQUEST_RAW_BODY
```

1. Далее для того, чтобы для каждого события логи направлять в созданный выше action:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/18402e2254.png)

Рисунок 11

1. Выбираем:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/78fb2148e8.png)

Рисунок 12

Выбираем созданный action.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий PT Application Firewall и агентом\коллектором SIEM необходимо разрешить доступ по 514 UDP и 1468 TCP. От источника событий к агенту\коллектору SIEM.

Таблица 1

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес PT Application Firewall | IP-адрес агент\коллектор SIEM | 514 (UDP), 1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие PT Application Firewall  агент\коллектор SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «PT Application Firewall» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog». Если источник выдаёт CEF, выберите «Syslog (CEF)» и используйте для прямой отправки порт 5061 вместо 5051.
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://help.ptsecurity.com/ru-RU/projects/af/latest/help/71660299>
- <https://www.ptsecurity.com/ru-ru/products/af/#materials>
