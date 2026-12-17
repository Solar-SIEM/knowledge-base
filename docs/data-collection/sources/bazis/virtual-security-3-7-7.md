# Virtual Security 3.7.7 — подключение к Solar SIEM и настройка аудита

## Введение

Инструкция предназначена для системного администратора для настройки журнала событий безопасности ПО Базис.Virtual Security версии 3.7.7 и отправки на СИЕМ коллектор по протоколу syslog.

В текущей версии ПО Базис.Virtual Security 3.7.7 установлено на системе Астра Линукс 1.7.6 Воронеж. Предыдущие версии могут быть установлены на Centos7, Ubuntu18.04, Altlinux 8 СП.

## Сетевые требования

Межсетевое взаимодействие между источником событий и СИЕМ коллектором:

- Порт по умолчанию UDP\514, можно изменить на другой.

- Целевой хост: СИЕМ коллектор

## Настройка источника

### Настройка событий в Virtual Security

1. На главной странице управления открыть Безопасность → События, выбрать «Настройки событий».

1. Для изменения настроек нажмите на кнопку «Изменить». Поля параметров станут доступными для редактирования.

1. В блоке «Настройки событий системы» отредактируйте строки:

- «Запись событий активна» – включить;

- «Время жизни» – задать 365 дней;

- «Сохраняемые типы событий» – выбрать все:

- Система;

- Безопасность;

- Конфигурация;

- Виртуализация.

- «Обработчики событий» – выбрать syslog-logging.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/32dc3d8048.png)

Рисунок 1 – Вкладка «Настройки событий»

1. В блоке «Настройки событий администрирования» отредактируйте строки:

- «Запись событий активна» – включить.

- «Сохранять детали события» – включить.

Нажмите «Сохранить» для завершения операций настройки.

### Настройка syslog для отправки событий

1. На главной странице управления открыть Домены, выбрать «Системный журнал».

1. Добавьте сетевые настройки СИЕМ коллектора:

- Сервер Syslog: хостнейм или IP адрес СИЕМ коллектора (если не указано, то «localhost»).

- Порт: порт СИЕМ коллектора, (если не указано, то 514).

- Протокол: UDP (или TCP или SSL)

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/108a7142e9.png)

Рисунок 2 – Вкладка «Системный журнал»

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «Virtual Security 3.7.7» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Приложение

### Примеры событий

```text
<14>Aug  5 14:59:09 virtual-security-01 system=vs, type=USER_INFO_REQUEST, realmId=master, clientId=security-admin-console, vmId=null, nodeId=null, integrityTaskId=null, hostName=virtual-security-01, userId=eac31569-b076-5179-888b-bf8f18a7a431, ipAddress=192.0.2.12, auth_method=validate_access_token, signature_algorithm=RS256, signature_required=true, username=admin, requestUri=https://security.example.org:8443/realms/master/protocol/openid-connect/userinfo, cookies=[]

<14>Aug  4 16:59:16 virtual-security-01 system=vs, type=VM_PREPARE, realmId=master, clientId=null, vmId=9581e1ca-5ae6-5299-9e46-f2db427e8433, nodeId=5409df61-fda0-5404-ab66-cddcc5e28690, integrityTaskId=null, hostName=virtual-security-01, userId=null, ipAddress=null, requestUri=https://security.example.org:8443/realms/master/events-consumer/send-event, cookies=[]

<14>Aug  4 16:59:47 virtual-security-01 system=vs, type=VM_STOPPED, realmId=master, clientId=null, vmId=b8b9400c-e602-57d4-9c24-ae1674e8bbe6, nodeId=5409df61-fda0-5404-ab66-cddcc5e28690, integrityTaskId=null, hostName=virtual-security-01, userId=null, ipAddress=null, requestUri=https://security.example.org:8443/realms/master/events-consumer/send-event, cookies=[]
```

### Формулы нормализаций

Расширенные формулы на коре EGISZ-FMBA:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/2e1c30339b.png)

Рисунок 4 – Кора EGISZ-FMBA

## Дополнительная документация

- <https://basistech.ru/docs>
- <https://basistech.ru/api/documents/downloads/e2139fe3-686d-416d-af72-5d40b455217d.pdf>
