# AD CS — подключение к Solar SIEM и настройка аудита

## Введение

Документ содержит рекомендованные настройки подсистемы аудита Active Directory Certification Services (далее – AD CS) для мониторинга, регистрации событий и расследования инцидентов ИБ в Solar SIEM.

AD CS – это роль Windows Server, которая позволяет выписывать, отзывать или перевыпускать сертификаты PKI пользователям, компьютерам и службам. Сервер с ролью AD CS называется Certification Authority (далее – CA) или Центр Сертификации (далее – ЦС).

Windows Server поддерживает 4 типа CA:

- Enterprise Root CA.

- Enterprise Subordinate CA.

- Standalone Root CA.

- Standalone Subordinate CA.

Enterprise CA интегрирован с Active Directory Domain Services (далее – AD CS), поэтому требует его наличие. Основное отличие Standalone CA от Enterprise в том, что Standalone CA не требует наличия AD DS, в связи с чем все запросы на сертификат к Standalone CA по умолчанию находятся в очереди до тех пор, пока администратор CA не разрешит его выпуск.

Enterprise CA и Standalone CA могут быть настроены как Root CA, так и Subordinate CA. Наличие Root CA обязательно. Если в инфраструктуре используется более, чем 1 сервер с ролью AD CS, то другие сервера с ролью AD CS могут быть настроены как Subordinate (подчинённые). В свою очередь Subordinate CA в дальнейшем может быть настроен как Intermediate CA (промежуточный ЦС) или Issuing CA (выписывающий ЦС).

Root CA – главный ЦС, на котором завершается проверка цепочки сертификатов. Если на клиенте установлен сертификат от Root CA, то к нему безоговорочное доверие.

Intermediate CA – промежуточный ЦС, который работает как мост между Root CA и Issuing CA, гарантируя безопасность соединения.

Issuing CA – выписывающий ЦС, отвечает за выпуск сертификатов пользователям, компьютерам и приложениям.

Здесь и далее в документе указаны инструкции для сбора событий с Enterprise CA, т.е. ЦС, интегрированным с AD DS.

Настроенный аудит позволяет мониторить следующие типы событий:

| EventID | Описание |
| --- | --- |
| 4868 | The certificate manager denied a pending certificate request |
| 4869 | Certificate Services received a resubmitted certificate request |
| 4870 | Certificate Services revoked a certificate |
| 4871 | Certificate Services received a request to publish the certificate revocation list (CRL) |
| 4872 | Certificate Services published the certificate revocation list (CRL) |
| 4873 | A certificate request extension changed |
| 4874 | One or more certificate request attributes changed |
| 4875 | Certificate Services received a request to shut down |
| 4876 | Certificate Services backup started |
| 4877 | Certificate Services backup completed |
| 4878 | Certificate Services restore started |
| 4879 | Certificate Services restore completed |
| 4880 | Certificate Services started |
| 4881 | Certificate Services stopped |
| 4882 | The security permissions for Certificate Services changed |
| 4883 | Certificate Services retrieved an archived key |
| 4884 | Certificate Services imported a certificate into its database |
| 4885 | The audit filter for Certificate Services changed |
| 4886 | Certificate Services received a certificate request |
| 4887 | Certificate Services approved a certificate request and issued a certificate |
| 4888 | Certificate Services denied a certificate request |
| 4889 | Certificate Services set the status of a certificate request to pending |
| 4890 | The certificate manager settings for Certificate Services changed |
| 4891 | A configuration entry changed in Certificate Services |
| 4892 | A property of Certificate Services changed |
| 4893 | Certificate Services archived a key |
| 4894 | Certificate Services imported and archived a key |
| 4895 | Certificate Services published the CA certificate to Active Directory Domain Services |
| 4896 | One or more rows have been deleted from the certificate database |
| 4897 | Role separation enabled |
| 4898 | Certificate Services loaded a template |
| Список отправляемых событий. |  |

## Требования для подключения к Solar SIEM

Для подключения Active Directory Certificate Services к Solar SIEM необходимо выполнить следующие шаги:

- Создать новую или добавить в уже существующую групповую политику (GPO) аудит AD CS.

- Настроить аудит на AD CS серверах.

- Применить политику к AD CS.

- Настроить сетевое взаимодействие между сервером AD CS\WEC и коллектором SIEM.

## Настройка Active Directory Certificate Services

### Настройка групповых политик (GPO)

1. Войти на устройство с установленной оснасткой «Group Policy management console».

1. Запустить оснастку «Group Policy Management Console» под учётной записью с правами Domain Admin.

1. Создать новую групповую политику (далее - GPO) или запустить редактирование действующей.

1. Примечание: установленные политики должны линковаться на сервера AD CS.

1. Перейти в раздел «Computer Configuration» > «Policies» > «Windows Settings» > «Security Settings» > «Advanced Audit Policy Configuration» > «Audit Policies» > «Object Access».

1. В окне справа нажать правой кнопкой мыши по «Audit Certification Services» и в контекстном меню выбрать «Properties».

1. В открывшемся окне установить галочки напротив «Success» и «Failure» и нажать «Apply» и «OK».

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/9481a6485b.png)

Настройка GPO (настройка продвинутых политик).

1. Перейти в раздел Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options;

1. В окне справа нажать правой кнопкой мыши по «Audit: Force audit policy subcategory settings» и в контекстном меню выбрать «Properties»;

1. В открывшемся окне установить «тогл» на Enabled и нажать «Apply» и «OK».

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ef941f0e20.png)

Настройка GPO (форсирование продвинутых подкатегорий над устаревшими).

### Включение аудита на AD CS серверах

1. Подключиться к серверу AD CS.

1. Запустить утилиту командой строки (cmd) или PowerShell.

1. Выполнить команду для установки в реестре значений, отвечающих за включение аудита AD CS:

```
certutil -setreg CA\AuditFilter 127
```

1. Выполнить команду для повышения уровня логирования:

```
certutil -setreg ca\LogLevel 4
```

1. Выполнить команду для включения внесения изменений в шаблон:

```
certutil -setreg policy\EditFlags +EDITF_AUDITCERTTEMPLATELOAD
```

1. Выполнить команду для перезапуска службы AD CS:

```
net stop certsvc && net start certsvc
```

### Настройка SACL на контейнеры Certificate Templates и Enrollment Services

Важно: Для логирования событий 5136 нужен настроенный аудит «Audit Directory Service Changes» и «Audit Directory Service Access» на контроллерах домена

- Открыть ADSI Edit (adsiedit.msc) от имени Enterprise Admin

- Connect to → Configuration Naming Context

- Найти CN=Certificate Templates в CN=Public Key Services

- Properties → Security → Advanced → Auditing

- Добавить principal Everyone, тип Success, применить к This object and all descendant objects

- Выбрать права:

Write all properties

Create all child objects

Delete all child objects

Modify permissions

Modify owner

Delete

- Повторить для CN=Enrollment Services

## Настройка сетевого взаимодействия

Сервер коллектора SIEM читает журналы WinEventLog, источником которых может являться как WEC, так и отдельно расположенный Windows Server с ролью Active Directory Certification Services с помощью протокола RPC.

### Источник событий – WEC

Для сетевого взаимодействия между коллектором SIEM и источником событий WEC необходимо разрешить доступ по портам TCP 135, 49152 – 65535 от коллектора SIEM к источнику событий.

- Хост источник: Сервер коллектора SIEM.

- Протокол\порт: TCP 135, TCP 49152 – 65535 (TCP).

- Целевой хост: WEC.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес коллектора SIEM | IP-адрес WEC сервера | TCP 135, TCP 49152 – 65535 (TCP) | Разрешить | Разрешить сетевое взаимодействие коллектор SIEM  WEC сервер |

### Источник событий – Windows Server Active Directory Certification Services

Для сетевого взаимодействия между коллектором SIEM и сервером Windows Server с ролью Active Directory Certification Services напрямую необходимо разрешить доступ по портам TCP 135, 49152 – 65535 от коллектора SIEM к источнику событий.

- Хост источник: Сервер коллектора SIEM.

- Протокол\порт: TCP 135, TCP 49152 – 65535 (TCP).

- Целевой хост: Windows Server с ролью Active Directory Certification Services.

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес коллектора SIEM | IP-адрес Windows Server с ролью Active Directory Certification Services | TCP 135, TCP 49152 – 65535 (TCP) | Разрешить | Разрешить сетевое взаимодействие коллектор SIEM  Windows Server с ролью Active Directory Certification Services |

## Подготовка Solar SIEM

### Сбор из Windows

Выберите журнал Security на сервере центра сертификации. Если нужные события уже поступают с этих хостов, проверьте действующий коллектор перед добавлением нового.

- **Локальный сбор.** Установите агент на источник. В коллекторе «Журнал событий Windows» укажите нужные каналы.
- **Через WEF.** Проверьте подписку на сервере WEC. Агент установите на этом сервере и направьте коллектор на журнал `Forwarded Events`.
- **Удалённый сбор.** На промежуточном сервере установите агент удалённого сбора и выберите «Журнал событий Windows (RPC)».

Выполните одно аудируемое действие и сравните идентификатор события, исходный компьютер и время в Windows и Solar SIEM.

**Документация Heftech**

[Журналы Windows](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/windows/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-certification-services,>
- <https://www.pkisolutions.com/enabling-active-directory-certificate-services-adcs-advanced-audit/,>
- <https://www.manageengine.com/products/active-directory-audit/help/usecase/configure-adcs-audit.html,>
