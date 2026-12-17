# Windows — подключение к Solar SIEM и настройка аудита

## Введение

Настройте аудит Windows и передачу выбранных событий в Solar SIEM. По этим событиям можно отслеживать действия пользователей и расследовать инциденты.

## Требования для подключения к Solar SIEM

### Способы настройки аудита

В инструкции перечислены несколько способов настройки аудита и сбора событий с целевого хоста:

- С использованием групповой политики GPO.

- С использованием локальной политики на недоменном Windows хосте.

Для настройки аудита на недоменном хосте можно выполнить запуск скриптов на PowerShell или в CMD консоли, код скриптов в главе Приложение.

### Полномочия и инструменты

Могут понадобиться привилегированные полномочия и инструменты:

1. Права администратора на целевом хосте;

1. Оснастка управлениями пользователя и компьютерами Active Directory Users and Computers;

1. Оснастка управления групповыми политиками Group Policy Management Console;

1. Оснастка управления сертификатами;

1. Консоль CMD, PowerShell;

1. Встроенные утилиты: makecert, winrm, winrs, wecutil, wevtutil, winhttpcertcfg, telnet, Test-WSMan.

### Параметры для SIEM

Для подключения источника потребуется:

1. IP адрес или FQDN целевого Windows хоста;

1. Доменная или локальная учетная запись с полномочиями доступа на чтение журнала Windows на целевом хосте.

### Сетевая связность

- Потребуется настроить межсетевое взаимодействие между коллектором SIEM и источником событий:

- Протокол\порт: TCP 135, TCP 49152-65535.

- Целевой хост: WEC-сервер, клиент – хост источник событий.

- В некоторых случаях может потребоваться расширить список портов:

- Exchange 2010 порты: TCP 6005 – 58321.

- Exchange 2016/2019 порты: TCP 6400-6402.

- Если используется WEC сервер, потребуется настроить сетевую доступность от Windows хостов-источников до WEC сервера-сборщика по протоколам:

- HTTP TCP 5985 (Незашифрованное соединение);

- HTTPS TCP 5986 (Зашифрованное соединение).

- Настроить правила на хостовом брэндмауэре:

- Windows Firewall. Если целевой хост не в домене и Windows Firewall (брэндмауэр) включен, то в оснастке Windows брэндмауэра необходимо добавить правило, разрешающее входящее подключение от адреса коллектора SIEM.

- vGate. Если целевой хост защищен СЗИ vGate, то в оснастке СЗИ vGate необходимо разрешить межсетевое взаимодействие между коллектором SIEM и хостом.

- В виде таблицы:

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP адрес коллектора SIEM | IP адрес WEC сервера. | 135 (TCP), 49152—65535 (TCP) | Разрешить | Разрешить сетевое взаимодействие от коллектора SIEM  до источника событий WEC-сервера. |
| IP адрес коллектора SIEM | IP адрес хоста источник событий. | 135 (TCP), 49152—65535 (TCP) | Разрешить | Разрешить сетевое взаимодействие от коллектора SIEM  до хоста источника событий, сбор напрямую. |
| IP адрес коллектора SIEM | IP адрес exchange server 2010, IP адрес exchange 2016-2019 | 135 (TCP), TCP 49152—65535 (TCP), 6005 – 58321 (TCP), 6400-6402 (TCP) | Разрешить | Разрешить сетевое взаимодействие от коллектора SIEM  до Exchange сервера источника событий, |

## Настройка политик аудита

### Включение политик аудита через GPO

#### Добавление доменной учетной записи и политики

1. В оснастке управления «Пользователи и компьютеры Active Directory» (Active Directory Users and Computers) создать доменную учетную запись solar_siem_aduser с параметрами:

- Права учетной записи: по умолчанию группа Domain Users.

- Пароль: согласно требованиям парольной политики компании. Без смены при первом входе.

- Срок действия пароля: неограничен (опция Password Never Expires).

1. В консоли управления групповыми политиками выполните команду gpmc.msc. Откройте «Редактор управления групповыми политиками», создайте новую групповую политику solar_siem_auditpolicy. Настройте аудит из пункта «Настройка политик расширенного аудита».

1. В групповой политике solar_siem_auditpolicy добавьте учетную запись solar_siem_aduser в группу «Читатели журнала событий» (Event Log Readers).

Для централизованного назначения прав используйте параметр Restricted Groups в групповой политике.

Примечание: Restricted Groups полностью перезаписывает всех пользователей в указанной группе. После добавления права на чтение логов будут только у УЗ в этой группе. Поэтому рекомендуется добавлять, как минимум, УЗ администраторов на системах.

1. В политике solar_siem_auditpolicy включите параметр «Аудит: принудительно переопределяет параметры категории политики аудита параметрами подкатегории политики аудита» («Audit: Force audit policy subcategory settings»).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/eca5332ce0.png)

Настройка политики «Аудит: принудительно переопределяет параметры категории политики аудита параметрами подкатегории политики аудита»

1. Назначьте политику на целевые Windows хосты через Active Directory контейнер или другой фильтр.

1. Проверьте корректность созданной учетной записи и наличия необходимых прав.

- Удаленно подключиться к хосту через оснастку EventViewer под созданной учетной записью solar_siem_aduser и открыть журнал Security.

- Либо в командной строке CMD выполнить команду:

```
wevtutil query-events Security /count:1 /rd:true /format:text /q:"Event[System[(EventID=4624)]]"  /r:<hostname> /u:<domain>\solar_siem_aduser
```

Примечание: <hostname> – fqdn или IP адрес удаленного хоста, <domain> - домен учетной записи solar_siem_user

#### Настройка политик расширенного аудита

1. Откройте консоль управления групповыми политиками командой gpmc.msc.

1. Откройте Редактор управления групповыми политиками, выберите узел Конфигурация компьютера → Политики → Конфигурация Windows → Параметры безопасности → Конфигурация расширенной политики аудита → Политики аудита → <Название категории>.

1. Выберите подкатегорию политики аудита.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/a5045e8f3b.png)

Выбор подкатегории политики аудита

1. Внесите изменения согласно рекомендуемым настройкам политики аудита в таблице ниже.

- Успех и Отказ – означает включение соответствующих опций.

- Нет аудита – означает включение соответствующей категории, но при этом опции успех\отказ – пустые.

| Политика аудита | Роль сервера | Тип событий |  |
| --- | --- | --- | --- |
| Вход учетной записи (Account Logon) |  |  |  |
| Аудит событий проверки учетных данных | [Audit Credential Validation](<http://technet.microsoft.com/en-us/library/dn319049.aspx>) | Все | Успех и Отказ |
| Аудит службы проверки подлинности Kerberos | [Audit Kerberos Authentication Service](<http://technet.microsoft.com/en-us/library/dn319109.aspx>) | Все | Успех и Отказ |
| Аудит операций с билетами службы Kerberos | [Audit Kerberos Service Ticket Operations](<http://technet.microsoft.com/en-us/library/dn319105.aspx>) | Все | Успех и Отказ |
| Аудит других событий входа учетных записей | [Audit Other Logon/Logoff Events](<http://technet.microsoft.com/en-us/library/dn311470.aspx>) | Все | Успех и Отказ |
| Управление учетными записями (Account Management) |  |  |  |
| Аудит управления группами приложений | [Audit Application Group Management](<http://technet.microsoft.com/en-us/library/dn311463.aspx>) | Все | Успех и Отказ |
| Аудит управления учетными записями компьютеров | [Audit Computer Account Management](<http://technet.microsoft.com/en-us/library/dn319065.aspx>) | Все | Успех и Отказ |
| Аудит управления группами распространения | [Audit Distribution Group Management](<http://technet.microsoft.com/en-us/library/dn319059.aspx>) | Все | Успех и Отказ |
| Аудит других событий управления учетными записями | [Audit Other Account Management Events](<http://technet.microsoft.com/en-us/library/dn311462.aspx>) | Все | Успех и Отказ |
| Аудит управления группами безопасности | [Audit Security Group Management](<http://technet.microsoft.com/en-us/library/dn311500.aspx>) | Все | Успех и Отказ |
| Аудит управления учетными записями пользователей | [Audit User Account Management](<http://technet.microsoft.com/en-us/library/dn319091.aspx>) | Все | Успех и Отказ |
| Подробное отслеживание (Detailed Tracking) |  |  |  |
| Аудит активности DPAPI | [Audit DPAPI Activity](<http://technet.microsoft.com/en-us/library/dn319104.aspx>) | Все | Нет аудита |
| Аудит создания процессов | [Audit Process Creation](<http://technet.microsoft.com/en-us/library/dn319093.aspx>) | Все | Успех |
| Аудит завершения процессов | [Audit Process Termination](<http://technet.microsoft.com/en-us/library/dn319122.aspx>) | Все | Успех |
| Аудит событий RPC | [Audit RPC Events](<http://technet.microsoft.com/en-us/library/dn319083.aspx>) | Все | Нет аудита |
| Аудит активности PNP | Audit PNP Activity | Все | Успех |
| Проверка изменений прав маркера | Audit Token Right Adjusted | Все | Нет аудита |
| Доступ к службе каталогов (DS Access) |  |  |  |
| Аудит подробной репликации службы каталогов | [Audit Detailed Directory Service Replication](<http://technet.microsoft.com/en-us/library/dn311482.aspx>) | Контроллер Домена | Успех и Отказ |
| Аудит доступа к службе каталогов | [Audit Directory Service Access](<http://technet.microsoft.com/en-us/library/dn311490.aspx>) | Контроллер Домена | Успех и Отказ |
| Аудит изменения службы каталогов | [Audit Directory Service Changes](<http://technet.microsoft.com/en-us/library/dn319096.aspx>) | Контроллер Домена | Успех и Отказ |
| Аудит репликации службы каталогов | [Audit Directory Service Replication](<http://technet.microsoft.com/en-us/library/dn319121.aspx>) | Контроллер Домена | Успех и Отказ |
| Вход/выход (Logon/Logoff) |  |  |  |
| Аудит блокировки учетных записей | [Audit Account Lockout](<http://technet.microsoft.com/en-us/library/dn319074.aspx>) | Все | Успех и Отказ |
| Аудит расширенного режима IPsec | [Audit IPsec Extended Mode](<http://technet.microsoft.com/en-us/library/dn319077.aspx>) | Все | Нет аудита |
| Аудит основного режима IPsec | [Audit IPsec Main Mode](<http://technet.microsoft.com/en-us/library/dn319106.aspx>) | Все | Нет аудита |
| Аудит быстрого режима IPsec | [Audit IPsec Quick Mode](<http://technet.microsoft.com/en-us/library/dn319107.aspx>) | Все | Нет аудита |
| Аудит выхода из системы | [Audit Logoff](<http://technet.microsoft.com/en-us/library/dn319085.aspx>) | Все | Успех |
| Аудит входа в систему | [Audit Logon](<http://technet.microsoft.com/en-us/library/dn319080.aspx>) | Все | Успех и Отказ |
| Аудит сервера политики сети | [Audit Network Policy Server](<http://technet.microsoft.com/en-us/library/dn311469.aspx>) | Все | Нет аудита |
| Аудит других событий входа и выхода | [Audit Other Logon/Logoff Events](<http://technet.microsoft.com/en-us/library/dn311470.aspx>) | Все | Успех и Отказ |
| Аудит специального входа | [Audit Special Logon](<http://technet.microsoft.com/en-us/library/dn319088.aspx>) | Все | Успех |
| Аудит принадлежности к группе | Group membership information | Все | Нет аудита (См. примечание) |
| Доступ к объектам (Object Access) |  |  |  |
| Аудит событий, создаваемых приложениями | [Audit Application Generated](<http://technet.microsoft.com/en-us/library/dn319094.aspx>) | Все | Нет аудита |
| Аудит служб сертификации | [Audit Certification Services](<http://technet.microsoft.com/en-us/library/dn319076.aspx>) | Все | Успех и Отказ |
| Аудит сведений об общем файловом ресурсе | [Audit Detailed File Share](<http://technet.microsoft.com/en-us/library/dn319118.aspx>) | Все | Успех и Отказ |
| Аудит общих папок | [Audit File Share](<http://technet.microsoft.com/en-us/library/dn311489.aspx>) | Все | Успех и Отказ |
| Аудит файловой системы | [Audit File System](<http://technet.microsoft.com/en-us/library/dn319068.aspx>) | Все | Успех и Отказ |
| Аудит подключения платформы фильтрации | [Audit Filtering Platform Connection](<http://technet.microsoft.com/en-us/library/dn311466.aspx>) | Все | Нет аудита (См. примечание) |
| Аудит отбрасывания пакетов платформой фильтрации | [Audit Filtering Platform Packet Drop](<http://technet.microsoft.com/en-us/library/dn311496.aspx>) | Все | Нет аудита |
| Аудит работы с дескрипторами | [Audit Handle Manipulation](<http://technet.microsoft.com/en-us/library/dn319090.aspx>) | Все | Нет аудита |
| Аудит объектов ядра | [Audit Kernel Object](<http://technet.microsoft.com/en-us/library/dn319064.aspx>) | Все | Успех и Отказ |
| Аудит съемного носителя | Audit removable storage | Все | Нет аудита |
| Аудит других событий доступа к объектам | [Audit Other Object Access Events](<http://technet.microsoft.com/en-us/library/dn319119.aspx>) | Все | Успех |
| Аудит реестра | [Audit Registry](<http://technet.microsoft.com/en-us/library/dn311473.aspx>) | Все | Успех |
| Аудит диспетчера учетных записей безопасности | [Audit SAM](<http://technet.microsoft.com/en-us/library/dn319052.aspx>) | Все | Успех |
| Изменение политики (Policy Change) |  |  |  |
| Аудит изменения политики аудита | [Audit Audit Policy Change](<http://technet.microsoft.com/en-us/library/dn319116.aspx>) | Все | Успех и Отказ |
| Аудит изменения политики проверки подлинности | [Audit Authentication Policy Change](<http://technet.microsoft.com/en-us/library/dn319066.aspx>) | Все | Успех и Отказ |
| Аудит изменения политики авторизации | [Audit Authorization Policy Change](<http://technet.microsoft.com/en-us/library/dn319089.aspx>) | Все | Успех и Отказ |
| Аудит изменения политики платформы фильтрации | [Audit Filtering Platform Policy Change](<http://technet.microsoft.com/en-us/library/dn319087.aspx>) | Все | Успех и Отказ |
| Аудит изменения политики на уровне правил MPSSVC | [Audit MPSSVC Rule-Level Policy Change](<http://technet.microsoft.com/en-us/library/dn319069.aspx>) | Все | Нет аудита |
| Аудит других событий изменения политики | [Audit Other Policy Change Events](<http://technet.microsoft.com/en-us/library/dn311459.aspx>) | Все | Успех и Отказ |
| Использование прав (Privilege Use) |  |  |  |
| Аудит использования прав, не затрагивающих конфиденциальные данные | [Audit Non-Sensitive Privilege Use](<http://technet.microsoft.com/en-us/library/dn311481.aspx>) | Все | Нет аудита |
| Аудит использования прав, затрагивающих конфиденциальные данные | [Audit Sensitive Privilege Use](<http://technet.microsoft.com/en-us/library/dn319113.aspx>) | Все | Успех и Отказ |
| Аудит других событий использования прав | [Audit Other Privilege Use Events](<http://technet.microsoft.com/en-us/library/dn319092.aspx>) | Все | Нет аудита |
| Система (System) |  |  |  |
| Аудит драйвера IPsec | [Audit IPsec Driver](<http://technet.microsoft.com/en-us/library/dn319103.aspx>) | Все | Нет аудита |
| Аудит других системных событий | [Audit Other System Events](<http://technet.microsoft.com/en-us/library/dn319050.aspx>) | Все | Успех и Отказ |
| Аудит изменения состояния безопасности | [Audit Security State Change](<http://technet.microsoft.com/en-us/library/dn311493.aspx>) | Все | Успех и Отказ |
| Аудит расширения системы безопасности | [Audit Security System Extension](<http://technet.microsoft.com/en-us/library/dn311491.aspx>) | Все | Успех и Отказ |
| Аудит целостности системы | [Audit System Integrity](<http://technet.microsoft.com/en-us/library/dn319081.aspx>) | Все | Нет аудита |
| Политики аудита ОС Windows 2008\7 и выше. |  |  |  |

ВАЖНО: Подкатегория “Аудит принадлежности к группе” встречается на Windows 2016 и выше. Создает высокий поток событий, дублирующих события “[Audit Logon](<http://technet.microsoft.com/en-us/library/dn319080.aspx>)” с дополнительной информацией о членстве в группах домена.

Политику «Аудит подключения платформы фильтрации» рекомендуется включать, но только на тех хостах, где нет активного общения с сетью (условный АРМ-кбр, рабочая станция сотрудников бухгалтерии и т.д.).

#### Настройка размера журналов событий

Установите рекомендуемое значение размера журналов событий:

- Безопасность (Security) - 2048 Мб (2048000 Кб).

- Система\Приложение (System\Application) - 64 Мб (64000 Кб).

#### Включение аудита выполняемых команд

Настройка включения командной строки Windows в события создания процессов с помощью групповой политики.

В параметрах групповой политики Политика solar_siem_auditpolicy → Конфигурация компьютера → Политики → Административные шаблоны → Система → Аудит создания процессов включить параметр «Включать командную строку в события создания процессов» (Include command line in process creation events).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/0e69af3be5.png)

Выбор параметра «Включать командную строку в события создания процессов»

Примечание: Для того, чтобы настройки появились в Windows2008\7\Vista, необходимо установить следующие патчи на все хосты, на которых будет включаться аудит: Windows6.1-KB3004375-v3-x86.msu, Windows6.1-KB3004375-v3-x64.msu. После установки патчей необходима перезагрузка системы.

#### Включение логирования скриптов PowerShell

1. В параметрах групповой политики Политика solar_siem_auditpolicy → Конфигурация компьютера → Политики → Административные шаблоны → Компоненты Windows → Windows Powershell включить политики Включить ведение журнала модулей (Turn on Module Logging) и Включить регистрацию блоков сценариев PowerShell (Turn on PowerShell Script Block Logging).

1. Оставить пустым параметр «Log script block invocation start/stop events».

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/27d8ac223e.png)

Включение логирования Script-Block в PowerShell

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/0e9c3e36d6.png)

Включение логирования Module Logging в PowerShell

Примечание: Включение логирования PowerShell Script Block возможно на версии PowerShell не ниже версии 5.0 (входит в состав Windows Management Framework не ниже версии 5.0). Необходимая версия PowerShell входит в состав Windows Server 2016 и Windows 10. Для остальных версий Windows требуется установка обновления.

### Включение политик аудита на недоменном хосте

### Добавление локальной учетной записи

Примечание: Шаги ниже выполняются на целевом хосте, который не присоединен к домену и на который не применяется доменная политика аудита.

1. Создайте локальную учетную запись solar_siem_audituser на целевом хосте.

- Права учетной записи: по умолчанию группа Users.

- Пароль: согласно требованиям парольной политики компании. Без смены при первом входе.

- Срок действия пароля: неограничен (опция Password Never Expires).

1. Добавьте УЗ solar_siem_audituser в локальную группу «Читатели журнала событий» (Event Log Readers).

1. В локальной политике включите параметр «Аудит: принудительно переопределяет параметры категории политики аудита параметрами подкатегории политики аудита» («Audit: Force audit policy subcategory settings»).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/eca5332ce0.png)

Настройка «Аудит: принудительно переопределяет параметры категории политики аудита параметрами подкатегории политики аудита»

1. Проверьте корректность созданной учетной записи и наличия необходимых прав.

- Удаленно подключиться к хосту через оснастку EventViewer под созданной учетной записью solar_siem_aduser и открыть журнал Security.

- Либо в командной строке CMD выполнить команду:

```
wevtutil query-events Security /count:1 /rd:true /format:text /q:"Event[System[(EventID=4624)]]"  /r:<hostname> /u:<domain>\solar_siem_aduser
```

Примечание:  <hostname> – fqdn или IP адрес удаленного хоста, <domain> - домен учетной записи solar_siem_user

### Настройка политик расширенного аудита через скрипт

Примечание: Встроенная утилита auditpol позволяет управлять настройками политик на Windows хостах. Запуск скрипта осуществляется с помощью запуска BAT-файла. Вносятся изменения в подкатегории политик расширенного аудита.

Не рекомендуется выполнять вручную изменение политик в GUI консоли, так как это может сбросить все настройки аудита, примененные скриптом!

1. Создайте .bat файл с кодом скрипта, указано в Приложении «Код скрипта для настройки политик расширенного аудита».

1. В командной строке CMD запустите скрипт от имени Администратора.

1. Проверьте запись в лог-файле solar_siem_audit_log.txt из директории профиля администратора. Подкатегории политик будут изменены в соответствии с содержимым скрипта.

### Настройка изменения размера журнала и политик аудита

Примечание: Скрипт выполняет следующее: Увеличивает размер журналов, Включает аудит выполняемых команд, Включает логирование скриптов PowerShell.

1. Создайте .ps1 файл с кодом скрипта, указано в Приложении «Код скрипта для изменения размера журнала и включения политик».

1. В командной строке PowerShell запустите скрипт от имени Администратора.

### Настройка дополнительных параметров аудита для Контроллеров Домена

Аудит доступа к службе каталогов определяет, создает ли операционная система события аудита при доступе к объекту доменные службы Active Directory (AD DS).

Настройка выполняется на сервере с ролью Контроллер Домена.

Аудит предварительно включается в «Настройка политик расширенного аудита», категория «Доступ к службе каталогов» , подкатегория «Аудит изменения службы каталогов».

| ID события | Описание события | Журнал |
| --- | --- | --- |
| 4662 | Выполнена операция с объектом | Security |
| 4661 | Запрошен дескриптор объекта | Security |
| Регистрация событий доступа к службе каталогов |  |  |

Примечание: Событие 4662 «Выполнена операция с объектом» генерируется только для объектов Active Directory с настроенным system access control list (SACL). Событие 4661 «Запрошен дескриптор объекта» генерируется, если включен аудит успехов подкатегории Аудит работы с дескрипторами (Audit Handle Manipulation).

#### Включение аудита доступа к службе каталогов

1. В оснастке Пользователи и компьютеры Active Directory в разделе Вид установите флажок Дополнительные компоненты.

1. Перейти на корень домена (или в нужной OU) в контекстном меню выбрать Действие → Свойства -> Безопасность -> Дополнительно -> Аудит.

1. Нажмите кнопку Добавить. В открывшемся по ссылке Выберите субъект окне введите Everyone и нажмите кнопку ОК.

1. В раскрывающемся списке Тип выберите Все.

1. В раскрывающемся списке Применяется к выберите Этот объект и все дочерние.

1. В блоке параметров Разрешения установите флажки:

- Записать все свойства.

- Удаление.

- Удалить поддерево.

- Сменить разрешения.

- Сменить владельца.

- Создать все дочерние объекты.

- Удалить все дочерние объекты.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/143daf9fe4.png)

Включение аудита изменений атрибутов объектов домена.

#### Настройка логирования LDAP-запросов в домене

Примечание: При включении трассировки LDAP трафика сервер Домен Контроллер может испытывать высокую загрузку ЦП и медленное время отклика, если база данных превышает физическую память на сервере каталогов. Также может увеличиться число операций ввода-вывода на диске.

Настройка включает логирование LDAP-запросов в службе каталогов AD, когда просматриваются AD объекты.

Создается событие Event ID 1644 в журнале Directory Services. Для обнаружения трафика LDAP-запросов используют параметры:

- 15 Field Engineering - Уровень логирования для включения отладочной информации LDAP-запроса.

- Expensive Search Results Threshold - Верхний порог при превышении которого создается событие в журнале.

- Inefficient Search Results Threshold - Нижний порог, обычно это 10% от верхнего порога.

- Search Time Threshold - Длительность LDAP-запроса в миллисекундах.

Параметры устанавливают пороговые значения на количество записей в результате выполнения LDAP запросов клиентами к службе каталога на сервере Active Directory. Рекомендуемые настройки параметров:

1. Включение логирования LDAP запроса выполняется при изменении значения параметра '15 Field Engineering' с 0 на 5.

1. Можно ставить значение верхнего порога (Expensive Search Results Threshold), близкое к максимальному числу активных пользователей в домене.

1. Установить значение нижнего порога (Inefficient Search Results Threshold), равное 10% от верхнего порога.

1. Начните с большего значения параметра времени (Search Time Threshold), равное 120 миллисекундам, а затем постепенно уменьшайте это значение по мере оптимизации запросов, выполняемых в вашей среде. Если Search Time Threshold не задан или установлено в 0, то по умолчанию значение составляет 30 000 миллисекунд.

1. Для анализа производительности запросов LDAP можно воспользоваться скриптом Event1644Reader.ps1 из статьи:

```
https://learn.microsoft.com/ru-ru/troubleshoot/windows-server/active-directory/event1644reader-analyze-ldap-query-performance
```

Выполните настройку в реестре со среднестатистическими значениями параметров:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics\15 Field Engineering = 5
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Parameters\Expensive Search Results Threshold = 5000
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Parameters\Inefficient Search Results Threshold = 500
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Parameters\Search Time Threshold (msecs) = 120
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/312bf3b9f6.png)

Настройка логирования LDAP-запросов в домене

Либо в командной строке PowerShell:

```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Services\NTDS\Diagnostics' -Name '15 Field Engineering' -Value "5"
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Services\NTDS\Parameters' -Name 'Expensive Search Results Threshold' -Value "5000"
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Services\NTDS\Parameters' -Name 'Inefficient Search Results Threshold' -Value "500"
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Services\NTDS\Parameters' -Name 'Search Time Threshold (msecs)' -Value "120"
```

#### Настройка расширенного аудита NTLM-аутентификаций в домене

Настройка включает логирование дополнительных событий NTLM запросов Event ID 8004 на Контроллере домена в журнале Microsoft-Windows-NTLM/Operational

События позволяют увидеть на каком целевом хосте происходила попытка NTLM аутентификации под какой-либо УЗ с хоста источника

Для включения нужно перейти в групповой политике в ветку «Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options»

Нужная политика: Network security: Restrict NTLM: Audit NTLM authentication in this domain (Аудит NTLM-аутентификации в этом домене) – выбрать Enable all

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/f87fd1e6bf.jpeg)

Включение аудита NTLM-аутентификаций в домене

#### Настройка расширенного аудита создания DNS-записей

Настройка аудита создания DNS-записей нужна для детектирования некоторых атак и уязвимостей в AD. В частности, для детектирования попыток эксплуатация уязвимости CVE-2025-33073 (Kerberos Reflective Relay).

Для включения аудита создания DNS-записей необходимо установить SACL на доменные зоны через оснастку ADSI:

Заходим в ADSI → выбираем “Connect to” → в настройках выбираем “Select or type a Distinguished Name or Naming Context” → вводим DN

DN имеет следующий вид:

CN=MicrosoftDNS,DC=DomainDNSZones,DC=<домен>,DC=<домен>

Ввод DN в ADSI

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/c9377a8406.png)

После этого выбираем нужную\нужные DNS-зоны и открываем настройки SACL для них. В них нужно добавить следующую запись:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/0457850708.png)

Запись SACL

После этого должны при создании DNS-записи должны генерироваться события c Event ID 5137.

### Настройка дополнительных параметров аудита для Контроля доступа к файлам

##### Включение политики аудита доступа к объектам

Aудит предварительно включается в «Настройка политик расширенного аудита», категория «Доступ к объектам», подкатегория «Аудит файловой системы».

Настройка выполняется через групповую политику или на недоменном сервере с ролью «рядовой» сервер, или рабочая станция.

| ID события | Название события |
| --- | --- |
| 4656(S, F) | запрошен дескриптор объекта. |
| 4658(S) | дескриптор объекта закрыт. |
| 4660(S) | объект удален. |
| 4663(S) | предпринята попытка доступа к объекту. |
| 4664(S) | предпринята попытка создать жесткую связь. |
| 4985(S) | состояние транзакции изменилось. |
| 5051(-) | файл был виртуализирован. |
| 4670(S) | разрешения для объекта были изменены. |
| Регистрация событий файловой системы. |  |

##### Настройка контроля доступа к файлам

Включение аудита относится к любым каталогам, в том числе и на файловых серверах, где нужен контроль доступа к файлам. Аудит настраивается для каждого каталога отдельно.

Для включения аудита на доменных хостах необходимо перейти в групповой политики в ветку «Computer Configuration -> Policies -> Windows Settings -> Security Settings -> File Access» и в меню выбрать Action -> Add File.

1. Указать папку, для которой нужно включить аудит.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/26f0017d1e.png)

Включение контроля доступа к файлам в политике GPO

1. Для того, чтобы параметры прав доступа на папку не перезаписались – на вкладке Permissions (Разрешения) выключить Enable inheritance (Включить наследование).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b89915b209.png)

Выключение наследования

1. Настроить параметры аудита на вкладке Auditing (Аудит):

- Субъект (Principal) – выбрать группу Все для контроля действий всех пользователей.

- Тип (Type) – выбрать Успех.

- Применяется к (Applies to) – выбрать Только для этой папки и файлов (рекомендуется для системных каталогов) или Для этой папки, ее подпапок и файлов (рекомендуется для файловых серверов).

- Дополнительные разрешения (Advanced permissions) – выбрать Создание файлов, Создание папок, Запись атрибутов, Удаление подпапок и файлов, Удаление, Смена разрешений, Смена владельца (рекомендуется для системных каталогов) или дополнительно выбрать Траверс папок\выполнение файлов, Содержание папки\чтение данных (рекомендуется для файловых серверов).

- Применять этот аудит к объектам и контейнерам только внутри этого контейнера (Only apply this auditing settings to objects and/or containers within his container) – выбрать опцию (рекомендуется для системных каталогов) или не выбирать опцию (рекомендуется для файловых серверов).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/de28e74921.png)

Параметры аудита объекта файловой системы

1. Для включения аудита на не доменных хостах, настройка выполнятся непосредственно в свойствах каждого каталога. На каталоге выбрать Свойства → Безопасность → Дополнительно → Аудит и выполнить настройку в соответствии пункта 3 текущего раздела.

Рекомендации по настройке аудита на файлах для всех хостов:

- Системные файлы (с опцией «Только для этой папки и файлов» или «This folder and files»).

- Системные файлы (с опцией «Применять этот аудит к объектам и контейнерам только внутри этого контейнера» или «Only apply this auditing settings to objects and/or containers within his container»).

- Отключить наследование на вложенных каталогах (с опцией «Disable inheritance»).

- Аудит в этих каталогах включать только на изменения (с опциями «create…, write…, delete..., change..., take…»).

Список системных каталогов для включения аудита (на всех хостах по умолчанию):

```
C:\windows
C:\windows\system32
C:\windows\tasks
C:\Windows\SysWOW64
C:\windows\system32\drivers\etc\hosts
С:\windows\system32\Wbem
С:\windows\system
```

| Тип доступа | Английский вариант | Аудит |
| --- | --- | --- |
| Траверс папок\выполнение файлов | Traverse folder / execute file | Нет |
| Содержание папки\чтение данных | List folder / read data | Нет |
| Чтение атрибутов | Read attributes | Нет |
| Чтение дополнительных атрибутов | Read extended attributes | Нет |
| Создание файлов\запись данных | Create files / write data | Успех |
| Создание папок\дозапись данных | Create folders / append data | Успех |
| Запись атрибутов | Write attributes | Успех |
| Запись дополнительных атрибутов | Write extended attributes | Нет |
| Удаление подпапок и файлов | Delete subfolders and files | Успех |
| Удаление | Delete | Успех |
| Чтение разрешений | Read permissions | Нет |
| Смена разрешений | Change permissions | Успех |
| Смена владельца | Take ownership | Успех |
| Параметры расширенного доступа в свойствах аудита объекта файловой системы. |  |  |

##### Настройка контроля доступа к файлам на Файловых серверах

Настройка выполняется на файловых серверах в общих каталогах (сетевых шарах), где необходим контроль доступа к файлам.

1. В настройках аудита, на корневом каталоге выбрать опции:

- Субъект (Principal) – выбрать группу Все для контроля действий всех пользователей.

- Тип (Type) – выбрать Успех.

- Применяется к (Applies to) – выбрать «This folder, subfolder and files».

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/eba8689e1f.png)

Параметры аудита на общих каталогах файловых серверов

1. Настроить разрешения как в таблице ниже:

| Тип доступа | Английский вариант | Аудит |
| --- | --- | --- |
| Траверс папок\выполнение файлов | Traverse folder / execute file | Успех |
| Содержание папки\чтение данных | List folder / read data | Успех |
| Чтение атрибутов | Read attributes | Нет |
| Чтение дополнительных атрибутов | Read extended attributes | Нет |
| Создание файлов \ запись данных | Create files / write data | Успех |
| Создание папок \дозапись данных | Create folders / append data | Успех |
| Запись атрибутов | Write attributes | Успех |
| Запись дополнительных атрибутов | Write extended attributes | Успех |
| Удаление подпапок и файлов | Delete subfolders and files | Успех |
| Удаление | Delete | Успех |
| Чтение разрешений | Read permissions | Нет |
| Смена разрешений | Change permissions | Успех |
| Смена владельца | Take ownership | Успех |
| Параметры аудита на общих каталогах файловых серверов (для всех пользователей). |  |  |

Общие рекомендации для разных типов хостов:

- Файловые серверы (на корне общей папки, рекомендуется включать аудит на изменение и чтение, как в таблице выше).

- Критичные серверы и приложения (в каталогах с конфигурационными файлами\бинарными файлами приложений, включать аудит Traverse folder \Read attributes только по необходимости).

- Критичные АРМы (АРМ КБР, Платежные шлюзы, Бухгалтерия и т.д.) – рекомендуется включать аудит в любых критичных файлах, изменения\доступы к которым строго регламентированы и ограничены.

### Настройка дополнительных параметров аудита для Контроля доступа к веткам реестра

###### Включение политики аудита доступа к объектам реестра

Предварительно аудит включается в «Настройка политик расширенного аудита», категория «Доступ к объектам», подкатегория «Аудит реестра».

Настройка выполняется через групповую политику или на недоменном сервере с ролью «Контроллер Домена», или «Рядовой сервер», или «Рабочая станция».

Настройка на недоменном хосте выполняется через запуск PowerShell скрипта, указано в Приложении «Код скрипта для настройки аудита реестра».

| ID события | Название события |
| --- | --- |
| [4663(S)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-4663>) | предпринята попытка доступа к объекту. |
| [4656(S, F)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-4656>) | запрошен дескриптор объекта. |
| [4658(S)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-4658>) | дескриптор объекта закрыт. |
| [4660(S)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-4660>) | объект удален. |
| [4657 (S)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-4657>) | значение реестра было изменено. |
| [5039(-)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-5039>) | раздел реестра был виртуализирован. |
| [4670(S)](<https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/event-4670>) | разрешения для объекта были изменены. |
| Регистрация событий попыток доступа к объектам реестра. |  |

###### Настройка групповой политики для раздела реестра

1. В редакторе Управление групповой политикой выбрать политику, перейти в «Конфигурация компьютера → Политики → Конфигурация Windows → Параметры безопасности → Реестр», выбрать Действие -> Добавить раздел.

1. В окне Выбор раздела реестра указать путь к веткам реестра, для которых необходимо включить аудит.

1. Ветки реестра:

```
CLASSES_ROOT\exefile\shell
MACHINE\SAM\SAM\Domains\Account\Users
MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\Folder\Hidden\SHOWALL
MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\policies\Explorer
MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
MACHINE\SOFTWARE\Policies\Microsoft\Windows\Safer\CodeIdentifiers\0\Paths
MACHINE\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services
MACHINE\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint
MACHINE \SOFTWARE\Policies\Microsoft\Windows\PowerShell
MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows
MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore
MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options
MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\EMDMgmt
MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
MACHINE\SYSTEM\CurrentControlSet\Control\Lsa
MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR
MACHINE\SYSTEM\CurrentControlSet\Services
MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server
MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest
```

Примечание: При отсутствии каких-либо путей реестра, настройки на них не производятся.

1. В окне Безопасность базы данных для <ветка реестра> нажать Дополнительно.

1. В окне Дополнительные параметры безопасности для <ветка реестра> нажать Добавить.

1. В окне Элемент разрешения для <ветка реестра> выбрать:

- Субъект (Principal) – выбрать группу Все для контроля действий всех пользователей.

- Тип (Type) – выбрать Успех.

- Применяется к (Applies to) – выбрать Этот раздел и его подразделы.

- Дополнительные разрешения – выбрать Задание значения, Создание подраздела, Создание связи, Удаление, Запись DAC, Смена владельца.

- Применять аудит к объектам и контейнерам только внутри этого контейнера (Only apply this auditing settings to objects and/or containers within his container) – не выбирать опцию.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/f697048743.png)

Настройка разрешений на раздел реестра.

1. Настроить разрешения как в таблице ниже:

| Тип доступа | Английский вариант | Аудит |
| --- | --- | --- |
| Полный доступ | Full Control | Нет |
| Запрос значения | Query value | Нет |
| Задание значения | Set value | Разрешить |
| Создание подраздела | Create Subkey | Разрешить |
| Перечисление подразделов | Enumerate Subkey | Нет |
| Уведомление | Notify | Нет |
| Создание связи | Create Link | Разрешить |
| Удаление | Delete | Разрешить |
| Запись DAC | Write DAC | Разрешить |
| Смена владельца | Write Owner | Разрешить |
| Чтение разрешений | Read Control | Нет |
| Настройка разрешений на раздел реестра. |  |  |

### Настройка дополнительных параметров аудита для Служб сертификации

Аудит служб сертификации определяет, создает ли операционная система события при выполнении операций служб сертификатов Active Directory (AD CS).

Предварительно аудит включается групповой политикой в «Настройка политик расширенного аудита», категория «Доступ к объектам», подкатегория «Аудит служб сертификации».

Настройка выполняется на сервере с ролью «Контроллер Домена» или на «Рядовом сервере» с установленной ролью Службы Сертификатов Active Directory (AD CS).

| ID события | Название события |
| --- | --- |
| 4868 | диспетчер сертификатов отклонил ожидающий запрос на сертификат. |
| 4869 | службы сертификатов получили запрос на повторную отправку сертификата. |
| 4870 | службы сертификатов отозвали сертификат. |
| 4871 | службы сертификатов получили запрос на публикацию списка отзыва сертификатов (CRL). |
| 4872 | службы сертификатов опубликовали список отзыва сертификатов (CRL). |
| 4873 | изменено расширение запроса на сертификат. |
| 4874 | изменен один или несколько атрибутов запроса сертификата. |
| 4875 | службы сертификатов получили запрос на завершение работы. |
| 4876 | началось резервное копирование служб сертификатов. |
| 4877 | выполнено резервное копирование служб сертификатов. |
| 4878 | начато восстановление служб сертификатов. |
| 4879 | восстановление служб сертификатов завершено. |
| 4880 | запущены службы сертификатов. |
| 4881 | службы сертификатов остановлены. |
| 4882 | изменены разрешения безопасности для служб сертификатов. |
| 4883 | службы сертификатов извлекли архивный ключ. |
| 4884 | службы сертификатов импортировали сертификат в базу данных. |
| 4885 | изменен фильтр аудита для служб сертификатов. |
| 4886 | службы сертификатов получили запрос на сертификат. |
| 4887 | службы сертификатов утвердили запрос на сертификат и выдали сертификат. |
| 4888 | службы сертификатов отклонили запрос на сертификат. |
| 4889 | службы сертификатов устанавливают состояние запроса на сертификат в ожидании. |
| 4890 | изменены параметры диспетчера сертификатов для служб сертификатов. |
| 4891 | запись конфигурации, измененная в службах сертификатов. |
| 4892 | изменено свойство служб сертификатов. |
| 4893 | службы сертификатов заархивировали ключ. |
| 4894 | службы сертификатов импортировали и архивировали ключ. |
| 4895 | службы сертификатов опубликовали сертификат ЦС в доменные службы Active Directory. |
| 4896 | одна или несколько строк были удалены из базы данных сертификатов. |
| 4897 | включено разделение ролей. |
| 4898 | службы сертификатов загрузили шаблон. |
| Регистрация событий служб сертификации. |  |

###### Включение аудита AD CS

1. Включите аудит всех событий удостоверяющего центра в командной строке (cmd) или powershell

```
certutil –setreg CA\AuditFilter 127
```

1. Выполните команду для повышения уровня логирования:

```
certutil -setreg ca\LogLevel 4
```

1. Выполните команду для включения внесения изменений в шаблон:

```
certutil -setreg policy\EditFlags +EDITF_AUDITCERTTEMPLATELOAD
```

1. Перезапустите службу сертификации:

```
net stop certsvc && net start certsvc
```

###### Настройка аудита утилитой auditpol

В командной строке Windows выполните команду:

- Если в качестве языка операционной системы выбран английский:

```
auditpol /set /subcategory:"Certification Services" /success:enable /failure:enable
```

- Если в качестве языка операционной системы выбран русский:

```
auditpol /set /subcategory:"Службы сертификации" /success:enable /failure:enable
```

### Запрет на вход для учётной записи для сбора событий в Solar SIEM

Примечание: Данный пункт настройки не является обязательны к выполнению, а носит рекомендательный характер. Позволяет укрепить безопасность инфраструктуры Active Directory.

###### Запрет на вход через RDP для учётной записи для сбора событий в Solar SIEM

Политика Deny log on through Remote Desktop Services (Запретить вход в систему через службу с удаленного рабочего стола) позволяет явно запретить удаленный вход для пользователей на компьютеры через RDP. Рекомендуется запретить RDP доступ к хостам для доменной или локальной учетной записи solar_siem_aduser.

1. В параметрах групповой политики Политика solar_siem_auditpolicy  → Конфигурация компьютера → Политики → Конфигурация Windows → Параметры безопасности → Локальные политики → Назначение прав пользователя откройте параметр «Запретить вход в систему через службу удаленных рабочих столов» (Deny log on through Remote Desktop Services).

1. Добавьте в политику учетную запись пользователя solar_siem_aduser.

Примечание: Запрещающая политика имеет приоритет над политикой Allow log on through Remote Desktop Services (Разрешить вход в систему через службу удаленных рабочих столов). Если пользователь будет добавлен в обоих политиках, RDP доступ для него будет запрещен.

###### Ограничение списка хостов для входа

Учетная запись пользователя solar_siem_aduser автоматически добавляется в группу Domain Users в Active Directory. Группа Domain Users по умолчанию добавляется в локальную группу Users на доменном компьютере. Таким образом, рекомендуется ограничить вход учетной записи solar_siem_aduser на любой компьютер в сети организации, кроме явно заданного списка хостов.

1. На сервере с ролью Домен Контроллер создайте список хостов, на который разрешено входить для уз solar_siem_aduser, в текстовом файле computers.csv (в первой строке файла должно содержаться имя столбца – NetBIOSName).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/20ebb71e6a.png)

Список хостов для скрипта

1. В оснастке Windows Powershell ISE подготовьте скрипт:

```
Import-Module ActiveDirectory
$ADusername = ‘solar_siem_aduser’
$complist = Import-Csv -Path "C:\PS\computers.csv" | ForEach-Object {$_.NetBIOSName}
$comparray = $complist -join ","
Set-ADUser -Identity $ADusername -LogonWorkstations $comparray
Clear-Variable comparray
```

Примечание:

- Список компьютеров, на которые разрешено входить пользователю хранится в атрибуте пользователя в AD – LogonWorkstations.

- По умолчанию на сервере ДК установлен powershell модуль ActiveDirectory.

- Для изменения атрибутов пользователя AD используется командлет Set-ADUser.

1. Проверьте список компьютеров, на которые разрешено входить пользователю

```
Get-ADUser $ADusername -Properties LogonWorkstations | Format-List Name, LogonWorkstations
```

1. Чтобы добавить в список новый компьютер:

```
$Wks = (Get-ADUser solar_siem_aduser -Properties LogonWorkstations).LogonWorkstations
$Wks += ",newpc"
Set-ADUser solar_siem_aduser -LogonWorkstations $Wks
```

## Настройка службы WEC

### Хост-источник и сервер-сборщик в одном домене

Служба Windows Event Collector работает на сервере-сборщике и централизованно получает события из локальных журналов Windows на хостах-источниках (сервера, рабочие станции).

#### Общие требования к работе WEC

1. Настроена сетевая доступность от Windows хостов-источников до WEC сервера-сборщика по протоколам:

- HTTP TCP 5985 (для хостов внутри одного домена);

- HTTPS TCP 5986 (для взаимодействия хостов из разных доменов).

1. Настроена сетевая доступность от СИЕМ агента до WEC сервера-сборщика:

- по порту TCP 135;

- и динамическим портам TCP 49152-65535.

1. Запущена служба «Служба удаленного управления Windows» (Windows Remote Management) на хостах-источниках и сервере-сборщике.

1. Запущены службы на сервере-сборщике:

- Сборщик событий Windows (wecsvc).

- Служба удаленного управления Windows (winrm).

- Брандмауэр Windows (mpssvc) — если настроена подписка с типом «Инициировано сборщиком» (на недоменном хосте).

1. Запущены службы на хостах-источниках:

- Служба удаленного управления Windows (winrm).

- Брандмауэр Windows (mpssvc) — если настроена подписка с типом «Инициировано сборщиком» (на недоменном хосте).

1. Добавлена доменная группа solar_siem-WEC-group (применяется на хосты-источники).

1. Добавлена доменная политика solar_siem-WEC-policy (применяется на хосты-источники).

1. Добавлена учетная запись пользователя solar_siem-wec-user с полномочиями «Читатели журнала событий» (Event Log Readers) на сервере-сборщике и хостах-источниках.

#### Настройка сервера-сборщика

1. Настройка сервера-сборщика.

1. Запустить службу удаленного управления Windows. В командной строке CMD выполните команду:

```
winrm qc -q
```

Примечание: Включение службы WinRM предложит разрешить его в настройках Windows файервола, необходимо принять изменения!

Вывод:

```
WinRM already is set up to receive requests on this machine.
WinRM is not set up to allow remote access to this machine for management.
The following changes must be made:
Enable the WinRM firewall exception.
Make these changes [y/n]? y
WinRM has been updated for remote management.
WinRM firewall exception enabled.
```

1. Запустить службу сборщика событий Windows. В командной строке CMD выполните команду:

```
wecutil qc /q:true
```

1. Отключить Windows Remote Shell. В командной строке Powershell выполните команду:

```
winrm set winrm/config/Winrs @{AllowRemoteShellAccess="false"}
```

Вывод:

```
Winrs
    AllowRemoteShellAccess = false
    IdleTimeout = 7200000
    MaxConcurrentUsers = 10
    MaxShellRunTime = 2147483647
    MaxProcessesPerShell = 25
    MaxMemoryPerShellMB = 1024
    MaxShellsPerUser = 30
```

Примечание: Выполнение команды winrm qc одновременно включает Windows Remote Shell (WinRS) и разрешает принимать входящие соединения для удаленного управления через функционал WinRS.

Либо отключить WinRS можно через политику «Конфигурация компьютера / Административные шаблоны / Компоненты Windows / Удаленная оболочка Windows / Разрешить доступ к удаленной оболочке - Запретить» (Computer Configuration / Administrative Templates / Windows Components / Windows Remote Shell / Allow Remote Shell Access - Disabled).

1. Настройка новой подписки с типом «Инициировано исходным компьютером».

1. В панели управления Windows выбрать Администрирование → Просмотр событий.

1. В левой части окна выберите Подписки.

1. В главном меню выберите Действие → Создать подписку.

1. В открывшемся окне в поле Имя подписки введите название подписки.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/7007138181.png)

Настройка параметров подписки

1. В раскрывающемся списке Конечный журнал выберите Перенаправленные события.

1. В блоке параметров Тип подписки и исходные компьютеры выберите вариант Инициировано исходным компьютером.

1. Нажмите кнопку Выбрать группы компьютеров.

1. В открывшемся окне нажмите кнопку Добавить доменный компьютер.

1. В открывшемся окне в поле Введите имена выбираемых объектов введите имя компьютера и нажмите кнопку Проверить имена. Нажмите кнопку ОК.

1. В окне Группы компьютеры нажмите кнопку ОК.

1. В окне Свойства подписки нажмите кнопку Выбрать события.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/14ec07373a.png)

Настройка фильтра событий

1. В открывшемся окне настройте фильтр событий и нажмите кнопку ОК:

```
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="System">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Application">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-PowerShell/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-TaskScheduler/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Windows PowerShell">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Directory Service">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-NetworkProfile/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-Dhcp-Client/Admin">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-Windows Firewall With Advanced Security/Firewall">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-PrintService/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-DFSN-Server/Admin">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-Codeintegrity/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
  </Query>
</QueryList>
```

1. В окне Свойства подписки нажмите Дополнительно.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/bd3bd97a58.png)

Настройка дополнительных параметров подписки

1. В открывшемся окне в блоке параметров Оптимизация доставки событий выберите вариант «Уменьшенная задержка». Нажмите 2 раза кнопку ОК.

Примечание: Уменьшенная задержка - для доставки критически важных событий с минимальной задержкой. Интервал доставки событий составляет 30 секунд.

1. Настройка формата собираемых событий

1. В командной строке CMD выполнить команду:

```
wecutil ss <Название подписки> /cf:events
```

Примечание: Формата собираемых событий по умолчанию RenderedText будет изменен на формат Events. Это уменьшит нагрузку на процессор и размер события.

1. Для просмотра подписки выполните команду:

```
wecutil gs <Название подписки>
```

Для версии Windows Server 2016/2019 выполнить следующие команды в командной строке, запущенной с привилегиями Administrator:

```
netsh http delete urlacl url=http://+:5985/wsman/
netsh http add urlacl url=http://+:5985/wsman/ sddl=D:(A;;GX;;;S-1-5-80-569256582-2953403351-2909559716-1301513147-412116970)(A;;GX;;;S-1-5-80-4059739203-877974739-1245631912-527174227-2996563517)
netsh http delete urlacl url=https://+:5986/wsman/
netsh http add urlacl url=https://+:5986/wsman/ sddl=D:(A;;GX;;;S-1-5-80-569256582-2953403351-2909559716-1301513147-412116970)(A;;GX;;;S-1-5-80-4059739203-877974739-1245631912-527174227-2996563517)
```

#### Настройка групповой политики для хостов-источников

Примечание: Можно создать групповую политику и применить ее на доменную группу solar_siem-WEC-group, в которую будут добавляться все Windows хосты-источники событий. Либо применить групповую политику на соответствующих OU в домене.

1. Создание групповой политики.

Создать групповую политику solar_siem-WEC-policy (либо включать GPO на соответствующих OU в домене).

1. Настройка групповой политики для межсетевого экрана.

1. В редакторе управления групповыми политиками выберите Политика <Имя политики> → Конфигурация компьютера → Политики → Конфигурация Windows → Параметры безопасности → Брэндмауэр Windows → Брэндмауэр Windows → Правила для входящих подключений.

1. В главном меню выберите Действие → Создать правило.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/968a5dc635.png)

Выбор правила

1. На первом шаге выберите вариант Предопределенные. В раскрывающемся списке выберите Удаленное управление Windows и нажмите кнопку Далее.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/d82465a55b.png)

Выбор профиля для правила

1. На следующем шаге нажмите кнопку Далее.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b31e889e08.png)

Выбор действия при подключении

1. На следующем шаге выберите вариант Разрешить подключение и нажмите кнопку Готово.

1. В левой части окна выберите узел Политика <Имя политики> → Конфигурация компьютера → Политики → Конфигурация Windows → Параметры безопасности → Системные службы.

1. В правой части окна выберите Windows Firewall.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/35b003768e.png)

Выбор службы межсетевого экрана

1. В главном меню в разделе Действие выберите пункт Свойства.

1. В открывшемся окне установите флажок Определить следующий параметр политики.

1. Выберите автоматический режим запуска службы.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/c7220749cf.png)

Настройка параметров запуска службы межсетевого экрана

1. Настройка групповой политики для отправки событий на сервер-сборщик.

1. В редакторе управления групповыми политиками выберите «Политика <Имя политики> → Конфигурация компьютера → Политики → Административные шаблоны → Компоненты Windows → Пересылка событий (Event Forwarding)».

1. Выберите параметр Настроить конечный диспетчер подписки (Configure target subscription manager).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/934f52bc4a.png)

Выбор параметра настроить конечный диспетчер подписки

1. В главном меню выберите Действие → Изменить. В открывшемся окне выберите вариант Включено.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/295de58849.png)

Настройка конечного диспетчера подписки

1. В Нажмите кнопку Показать. В открывшемся окне введите имя сервера-сборщика в формате FQDN:

```
Server=http://<Имя сервера-сборщика>:5985/wsman/SubscriptionManager/WEC,Refresh=600,IssuerCA=<отпечаток сертификата хоста-источника>
```

1. Выберите параметр Настроить использование ресурсов сервера пересылки.

1. В главном меню выберите Действие → Изменить.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/828bcde33b.png)

Настройка использования ресурсов сервера пересылки

1. В открывшемся окне выберите вариант Включено.

1. В поле Максимальная скорость пересылки (событий/сек) разрешенная для сервера пересылки введите максимальное число событий, передаваемых за секунду.

Примечание: Вы можете узнать среднее число событий, сохраняемое за сутки в журнале безопасности ОС (Security), выполнив в Windows PowerShell команду: (Get-WinEvent -FilterXML "<QueryList><Query><Select Path='Security'>*[System[TimeCreated[timediff(@SystemTime)&lt;= 86400000]]]</Select></Query></QueryList>").count

1. В левой части окна выберите узел Политика <Имя политики> → Конфигурация компьютера → Политики → Конфигураци Windows → Параметры безопасности → Системные службы.

1. Выберите Служба удаленного управления Windows (WS-Management).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b49415219d.png)

Выбор службы удаленного управления Windows (WS-Management)

1. В главном меню в разделе Действие выберите пункт Свойства.

1. В открывшемся окне установите флажок Определить следующий параметр политики.

1. Выберите автоматический режим запуска службы.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/19a39b710d.png)

Настройка параметров запуска службы удаленного управления Windows (WS-Management)

1. Настройка групповой политики для параметров доступа к журналу.

1. В редакторе управления групповыми политиками выберите Политика <Имя политики> → Конфигурация компьютера → Политики → Административные шаблоны → Компоненты Windows → Служба журнала событий → Безопасность.

1. Выберите Настроить доступ к журналу.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/1d11b877e9.png)

Выбор параметра Настроить доступ к журналу

1. В главном меню выберите Действие → Изменить.

1. В открывшемся окне выберите вариант Включено.

1. В поле Доступ к журналу введите дескриптор безопасности журнала.

Примечание: Вы можете узнать дескриптор безопасности журнала, выполнив через интерфейс командной строки команду wevtutil gl <Имя журнала>.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/36b5f48c21.png)

Настройка доступ к журналу

1. Либо можно назначить права доступа на чтение журнала Security следующей командой CMD:

wevtutil sl security /ca:O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;01;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)

1. Проверить результат, запустить в командной строке:

```
wevtutil gl security
```

Вывод:

```
name: security
enabled: true
type: Admin
owningPublisher:
isolation: Custom
channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)
logging:
  logFileName: %SystemRoot%\System32\Winevt\Logs\security.evtx
  retention: false
  autoBackup: false
  maxSize: 20971520
publishing:
  fileMax: 1
```

1. Настройка групповой политики для учетной записи Network Service.

1. В редакторе управления групповыми политиками выберите Политика <Имя политики> → Конфигурация компьютера → Политики → Конфигурация Windows → Параметры безопасности → Группы с ограниченным доступом выберите узел Добавить группу.

1. В открывшемся окне в поле Группа введите Event Log Readers и нажмите кнопку OK.

1. В открывшемся окне справа от поля Члены этой группы нажмите кнопку Добавить.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/28b58ac187.png)

Добавление учетной записи в группу пользователей Event Log Readers

1. В открывшемся окне в поле Члены этой группы введите Network Service и нажмите кнопку OK.

Примечание: В некоторых случаях членства в данной группе может быть недостаточно, тогда придется добавлять учетки в группу администратора.

### Хост-источник и WEC-сервер не входят в домен сервера-сборщика

Если хост - источник и сервер-сборщик - WEC сервер не входят в домен, для настройки сбора событий нужно:

1. Установить клиентский сертификат проверки подлинности в локальное хранилище сертификатов сервера-сборщика. Поле Subject сертификата должно содержать имя сервера-сборщика (в формате FQDN);

1. Если клиентский сертификат выпущен сторонним центром сертификации:

- в локальное хранилище сертификатов дополнительно добавить корневой сертификат и промежуточный сертификат этого центра сертификации.

- для сопоставления сертификата создать локальную учетную запись пользователя сервера-сборщика и добавить ее в локальную группу пользователей Administrators.

- если на сервере-сборщике установлена ОС Windows Server версии 2012 и старше — в реестре Windows настроить требования сервера-сборщика к сертификату источника.

1. Настроить из командной строки сервер для сбора событий;

1. Настроить из командной строки прослушиватель службы удаленного управления Windows для протокола HTTPS;

1. Настроить подписку с типом «Инициировано исходным компьютером».

#### Настройка сертификата

Примечание:

Выберите любой сертификат с Server Authentication. FQDN cервера должен совпадать с CN в сертификате.

Во время установки сертификата расположите ключевой контейнер в хранилище Личное (Personal Store в Local Computer).

Открытый ключ положить в Trusted Root Certification Authorities Publishers в Local Computer.

1. Сгенерировать сертификат для сервера на хосте-источнике.

- Создать сертификат утилитой Makecert. В командной строке CMD выполните команду, например:

```
makecert -sk "EventCollectorContainer" -pe -ss My -sr LocalMachine -r -n "CN=EventCollectorCert, O=Solar, C=RU" -a sha1 -eku "1.3.6.1.5.5.7.3.1,1.3.6.1.5.5.7.3.2"
```

Примечание:

-sk (SubjectKey) - Указывает имя контейнера ключей субъекта, в котором хранится закрытый ключ.

-pe - Помечает закрытый ключ как экспортируемый.

-ss (SubjectCertStoreName) - имя хранилища сертификатов, в котором сохраняется созданный сертификат.

-sr (SubjectCertStoreLocation) - Расположение реестра хранилища сертификатов субъекта, например, LocalMachine это раздел реестра HKEY_LOCAL_MACHINE.

-r - создает самозаверяющий сертификат.

-n ("Name") - Имя сертификата издателя, которое соответствует стандарту X.500, например, формат CN=EventCollectorCert.

-a (Алгоритм) - Хэш-алгоритм со значением SHA-1.

-Eku (OID1,OID2 ...) -Вставляет в сертификат список из одного или нескольких идентификаторов объектов расширенного использования ключа (OID) с разделителем-запятыми. Например, -eku 1.3.6.1.5.5.7.3.1,1.3.6.1.5.5.7.3.2 вставляет идентификатор проверки подлинности клиента.

1. Проверить полученный сертификат. В командной строке Powershell выполните команду:

```
ls cert:\localmachine\my
```

Вывод:

```
124F592321C0712619FD3B619750231E06A6DE4F  CN=EventCollectorCert, O=Solar, C=RU
```

Примечание: 124F592321C0712619FD3B619750231E06A6DE4F это Отпечаток сертификата проверки подлинности сервера, EventCollectorCert – это название сертификата.

- Открыть оснастку управления сертификатами, выбрать Certificates -> Computer account –> Local Computer.

- В папке Personal -> Certificates выбрать созданный выше сертификат «EventCollectorCert» и экспортировать его с расширением *.cer (выбираем «Файлы X.509 (.CER) в кодировке DER»)  без ключевого контейнера.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/4586813259.png)

Экспорт сертификата

1. Добавить сертификат в Trusted Root Certification Authorities на сервере-сборщике.

1. Открыть оснастку управления сертификатами, выбрать Certificates -> Computer account –> Local Computer.

1. В папке Trusted Root Certification Authorities – Certificates импортировать полученный сертификат *.cer.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6d22487a1a.png)

Импорт сертификата

1. Настройка требований к сертификату на сервере-сборщике.

- Откройте окно Редактор реестра выполнил команду regedit.

- Выберите узел HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL.

- В главном меню выберите Правка → Создать → Параметр DWORD.

- Введите имя созданного параметра ClientAuthTrustMode.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b6d1920084.png)

Создание параметра ClientAuthTrustMode

- В главном меню выберите Правка → Изменить.

- В блоке параметров Система исчисления выберите вариант Десятичная.

- В поле Значение введите 2 и нажмите кнопку ОК.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/6dea6f2f6e.png)

Настройка параметра ClientAuthTrustMode

1. Настройка возможности аутентификации по сертификатам на сервере-сборщике.

- Включите аутентификацию по сертификату:

```
winrm set winrm/config/service/auth @{Certificate="true"}
```

- Проверьте статус настройки:

```
winrm g winrm/config/service/auth
```

Вывод:

```
Auth
    Basic = false
    Kerberos = true
    Negotiate = true
    Certificate = true
    CredSSP = false
    CbtHardeningLevel = Relaxed
```

- Проверьте статус прослушивателя:

```
winrm enumerate winrm/config/listener
```

Вывод:

```
Listener
    Address = *
    Transport = HTTPS
    Port = 5986
    Hostname = <Имя сервера-сборщика>
    Enabled = true
    URLPrefix = wsman
    CertificateThumbprint = 124F592321C0712619FD3B619750231E06A6DE4F
    ListeningOn = 10.199.24.18, 127.0.0.1, ::1, fe80::5efe:10.199.24.18%13, fe80::ffff:ffff:fffe%14
```

- Если прослушиватель был создан ранее, удалите его:

```
winrm delete winrm/config/Listener?Address=*+Transport=HTTPS
```

1. Удалите HTTP прослушиватель, если не используется:

```
winrm delete winrm/config/Listener?Address=*+Transport=HTTP
```

1. Создайте новый HTTPS прослушиватель и укажите отпечаток сертификата проверки подлинности:

```
winrm create winrm/config/Listener?Address=*+Transport=HTTPS @{Hostname="<FQDN сервера-сборщика>";CertificateThumbprint="<Отпечаток сертификата проверки подлинности сервера>"}
```

Примечание:

<Отпечаток сертификата проверки подлинности сервера> это, например,  124F592321C0712619FD3B619750231E06A6DE4F.

CertificateThumbprint – отпечаток сертификата EventCollectorCert. При копировании отпечатка из сертификата, необходимо удалить посторонние символы (они могут быть невидимые).

- Если используется сертификат корневого или промежуточного центра сертификации, создайте сопоставление сертификата:

```
winrm create winrm/config/service/certmapping?Issuer=<Отпечаток сертификата корневого или промежуточного центра сертификации>+Subject=*+URI=* @{UserName="<Логин>";Password="<Пароль>"} -remote:localhost
```

Примечание: Вы можете просмотреть настроенные сопоставления сертификатов, выполнив команду winrm enum winrm/config/service/certmapping

#### Настройка сервера-сборщика

1. Настройка сервера-сборщика.

1. Запустить службу удаленного управления Windows. В командной строке CMD выполните команду:

```
winrm qc -q
```

Примечание: Включение службы WinRM предложит разрешить его в настройках Windows файервола, необходимо принять изменения!

```
WinRM already is set up to receive requests on this machine.
WinRM is not set up to allow remote access to this machine for management.
The following changes must be made:
Enable the WinRM firewall exception.
Make these changes [y/n]? y
WinRM has been updated for remote management.
WinRM firewall exception enabled.
```

1. Запустить службу сборщика событий Windows. В командной строке CMD выполните команду:

```
wecutil qc /q:true
```

1. Отключить Windows Remote Shell. В командной строке Powershell выполните команду:

```
winrm set winrm/config/Winrs @{AllowRemoteShellAccess="false"}
```

Вывод:

```
Winrs
    AllowRemoteShellAccess = false
    IdleTimeout = 7200000
    MaxConcurrentUsers = 10
    MaxShellRunTime = 2147483647
    MaxProcessesPerShell = 25
    MaxMemoryPerShellMB = 1024
    MaxShellsPerUser = 30
```

Примечание: Выполнение команды winrm qc одновременно включает Windows Remote Shell (WinRS) и разрешает принимать входящие соединения для удаленного управления через функционал WinRS.

Либо отключить WinRS можно через политику «Конфигурация компьютера / Административные шаблоны / Компоненты Windows / Удаленная оболочка Windows / Разрешить доступ к удаленной оболочке - Запретить» (Computer Configuration / Administrative Templates / Windows Components / Windows Remote Shell / Allow Remote Shell Access - Disabled).

1. Настройка новой подписки с типом «Инициировано исходным компьютером».

1. В панели управления Windows выбрать Администрирование → Просмотр событий.

1. В левой части окна выберите Подписки.

1. В главном меню выберите Действие → Создать подписку.

1. В открывшемся окне в поле Имя подписки введите название подписки.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/7007138181.png)

Настройка параметров подписки

1. В раскрывающемся списке Конечный журнал выберите Перенаправленные события.

1. В блоке параметров Тип подписки и исходные компьютеры выберите вариант Инициировано исходным компьютером.

1. Нажмите кнопку Выбрать группы компьютеров.

1. В открывшемся окне нажмите кнопку Добавить не доменный компьютер.

- В открывшемся окне в поле Ввести имена компьютеров введите имя источника в формате FQDN и нажмите кнопку ОК.

Примечание: При вводе имени источника вы можете использовать символ звездочки (*) для замены любого слова, например *.contoso.com.

1. В окне Группы компьютеры нажмите кнопку Добавить сертификаты.

1. В открывшимся окне выберите сертификат источника и нажмите кнопку ОК.

1. В окне Группы компьютеров нажмите кнопку ОК.

1. В окне Свойства подписки нажмите кнопку Выбрать события.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/14ec07373a.png)

Настройка фильтра событий

1. В открывшемся окне настройте фильтр событий и нажмите кнопку ОК:

```
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="System">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Application">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-PowerShell/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-TaskScheduler/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Windows PowerShell">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Directory Service">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-NetworkProfile/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-Dhcp-Client/Admin">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-Windows Firewall With Advanced Security/Firewall">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-PrintService/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-DFSN-Server/Admin">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
    <Select Path="Microsoft-Windows-Codeintegrity/Operational">*[System[(Level=1  or Level=2 or Level=3 or Level=4 or Level=0 or Level=5)]]</Select>
  </Query>
</QueryList>
```

1. В окне Свойства подписки нажмите Дополнительно.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/b73adcb436.png)

Настройка дополнительных параметров подписки

1. В открывшемся окне в блоке параметров Оптимизация доставки событий выберите вариант «Уменьшенная задержка».

1. В раскрывающемся списке Протокол выберите HTTPS и нажмите кнопку ОК.

Примечание: Уменьшенная задержка - для доставки критически важных событий с минимальной задержкой. Интервал доставки событий составляет 30 секунд.

1. Настройка формата собираемых событий.

1. В командной строке CMD выполнить команду:

```
wecutil ss <Название подписки> /cf:events
```

Примечание: Формата собираемых событий по умолчанию RenderedText будет изменен на формат Events. Это уменьшит нагрузку на процессор и размер события.

1. Для просмотра подписки выполните команду:

```
wecutil gs <Название подписки>
```

1. Настройка доступа для учетной записи Network Service.

1. Добавьте учетную запись Network Service в локальную группу Event Log Readers. В командной строке CMD выполните команду:

```
net localgroup "Event Log Readers" "Network Service" /add
```

1. Проверьте наличие прав у Network Service на чтение журнала Security:

```
wevtutil gl security
```

Вывод:

```
name: security
enabled: true
type: Admin
owningPublisher:
isolation: Custom
channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)
logging:
  logFileName: %SystemRoot%\System32\Winevt\Logs\security.evtx
  retention: false
  autoBackup: false
  maxSize: 20971520
publishing:
  fileMax: 1
```

Примечание: Команда wevtutil gl security отображает информацию о правах доступа к журналу Security. Если параметр channelAccess содержит (A;;0x1;;;S-1-5-20), это означает у Network Service имеются необходимые права.

1. Установите права доступа на чтение журнала Security для NETWORK SERVICE следующей командой:

```
wevtutil sl security /ca:O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;01;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)
```

Вывод:

```
name: security
enabled: true
type: Admin
owningPublisher:
isolation: Custom
channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)
logging:
  logFileName: %SystemRoot%\System32\Winevt\Logs\security.evtx
  retention: false
  autoBackup: false
  maxSize: 20971520
publishing:
  fileMax: 1
```

1. Настройка брэндмауэра.

Добавьте разрешающее правило для брандмауэра, в командной строке CMD выполните команду:

```
netsh advfirewall firewall add rule name="WinRM-HTTPS" dir=in localport=5986 protocol=TCP action=allow
```

#### Настройка хоста-источника

1. Включить Windows Remote Management на хосте:

```
winrm qc
```

1. Включение аутентификации по сертификату.

1. Включить аутентификацию по сертификатам:

```
winrm set winrm/config/service/auth @{Certificate="true"}
```

- Проверьте статус настройки:

```
winrm g winrm/config/service/auth
```

Вывод:

```
Auth
    Basic = false
    Kerberos = true
    Negotiate = true
    Certificate = true
    CredSSP = false
    CbtHardeningLevel = Relaxed
```

1. Добавление полномочий сертификата.

- В оснастке «Сертификаты» перейти в (Local Computer) – Personal Store/Certificates.

- Выбрать сертификат с названием EventCollectorCert, выполнить All Tasks – Manage Private Keys, добавить УЗ Network Service

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/416cc2a91f.png)

Добавление полномочий

- Либо можно проверить текущие права и добавить права через утилиту winhttpcertcfg:

```
winhttpcertcfg -l -c LOCAL_MACHINE\my -s EventCollectorCert
winhttpcertcfg -g -c LOCAL_MACHINE\my –s EventCollectorCert -a NetworkService
```

Примечание:

-l - Указывает, что учетные записи с доступом к закрытому ключу перечислены.

-g - Указывает, что доступ предоставляется закрытому ключу.

-c - Указывает расположение и имя хранилища сертификатов, например, "LOCAL_MACHINE".

-s - Указывает строку поиска без учета регистра для поиска первого перечисленного сертификата с именем субъекта, содержащим эту подстроку.

-a - Указывает учетную запись пользователя на компьютере.

1. Настройка доступа для учетной записи Network Service.

1. Добавьте учетную запись Network Service в локальную группу Event Log Readers. В командной строке CMD выполните команду:

```
net localgroup "Event Log Readers" "Network Service" /add
```

1. Проверьте наличие прав у Network Service на чтение журнала Security:

```
wevtutil gl security
```

Вывод:

```
name: security
enabled: true
type: Admin
owningPublisher:
isolation: Custom
channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)
logging:
  logFileName: %SystemRoot%\System32\Winevt\Logs\security.evtx
  retention: false
  autoBackup: false
  maxSize: 20971520
publishing:
  fileMax: 1
```

Примечание: Команда wevtutil gl security отображает информацию о правах доступа к журналу Security. Если параметр channelAccess содержит (A;;0x1;;;S-1-5-20), это означает у Network Service имеются необходимые права.

1. Установите права доступа на чтение журнала Security для NETWORK SERVICE следующей командой:

```
wevtutil sl security /ca:O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;01;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)
```

Вывод:

```
name: security
enabled: true
type: Admin
owningPublisher:
isolation: Custom
channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)
logging:
  logFileName: %SystemRoot%\System32\Winevt\Logs\security.evtx
  retention: false
  autoBackup: false
  maxSize: 20971520
publishing:
  fileMax: 1
```

1. Настройка менеджера подписки.

- На хосте-источнике открыть редактор групповой политики утилитой gpedit.msc.

- Настроить сервер подписки: Local Computer Policy -> Computer Configuration -> Windows Components -> Event Forwarding,

- Включить параметр: Configure the server address, refresh interval, and issuer certificate authority of a target Subscription Manager.

- Указать значение:

```
Server=HTTPS://<FQDN сервера-сборщика>:5986/wsman/SubscriptionManager/WEC,Refresh=600,IssuerCA=<отпечаток сертификата хоста-источника>
```

Примечание: Пример отпечатка сертификата хоста-источника  B6E5EABA6772671D49965C6E25947AE5328C2F2B.

При копировании отпечатка из сертификата, необходимо удалить посторонние символы (они могут быть невидимые).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ebb161132e.png)

Настройка менеджера подписки

1. Удаление прослушивателя и отключение WinRM.

Удалить Listener WinRM и отключить RemoteShell (если WinRM не нужен для других задач) с помощью команды:

```
winrm delete winrm/config/Listener?Address=*+Transport=HTTP
winrm set winrm/config/Winrs @{AllowRemoteShellAccess="false"}
```

1. Обновление политики и перезагрузка хоста.

1. Выполнить команду для обновления политики:

```
gpupdate /force
```

1. Перезагрузить хост-источник.

### Проверка работоспособности WEC

1. Проверка сетевой доступности сервера-сборщика.

1. На хосте-источнике выполнить команду:

```
telnet <имя сервера-сборщика> 5986
```

Примечание: TCP 5986 для HTTPS протокола

1. Выполните запрос конфигурации прослушивателя на сервере-сборщике:

```
winrm g winrm/config -r:https://<FQDN сервера-сборщика>:5986 -a:certificate -certificate:"<Отпечаток сертификата корневого или промежуточного центра сертификации>"
```

- Либо выполните Powershell команду:

```
Enter-PSSession -computerName <FQDN сервера-сборщика> -CertificateThumbprint B6E5EABA6772671D49965C6E25947AE5328C2F2B
```

1. Проверка hosts файла на хосте-источнике.

1. В файле hosts проверить наличие записи:

```
<имя сервера-сборщика>  <IP адрес сервера-сборщика>.
```

1. Проверка событий на хосте-источнике.

1. Открыть журнал: Microsoft-Windows-Eventlog-ForwardingPlugin/Operational.

1. Проверить наличие событий с источником Source: Event Forwarding

Примеры событий:

- EventID = 100 (успешное создание подписки). The subscription test is created successfully.

- EventID = 101 (возможные проблемы). The subscription test is created, but one or more channels in the query could not be read at this time. - это, например, решалось добавлением прав на SecurityLog (п.6 в config source).

- EventID = 104 (статус коннекта к Collector). The forwarder has successfully connected to the subscription manager at address HTTPS://<FQDN сервера-сборщика>:5986/wsman/SubscriptionManager/WEC.

- EventID = 105 (доступ запрещен). Необходимо проверить корректность URL.

1. Проверка работы удаленного управления на хосте-источнике.

1. Выполнить CMD команду:

```
winrs -r:https://<FQDN сервера-сборщика>:5986 -usessl -u:<username> -p:<password>
```

Примечание: Команда должна работать при включенном RemoteShellAccess (winrm set winrm/config/Winrs @{AllowRemoteShellAccess="true"}). И не должна работать при выключенном.

1. Либо выполнить PowerShell команду:

```
Test-WSMan -ComputerName <FQDN сервера-сборщика> -UseSSL
```

1. Проверка ошибок в журнале WinRM на сервере-сборщике.

На сервере-сборщике проверку можно делать по журналу Microsoft-Windows-Windows Remote Management/Operational.

Пример ошибки:

```
EventID: 140
Sending HTTP error back to the client due to a transport failure.
The HTTP status code is 503
The error code is 995
В Details: extraErrorInfo1 Failed to retrieve client certificate
```

Причина ошибки: на EventSource не выполнен пункт «Добавить права на чтение ключевого контейнера для УЗ Network Service».

## Подготовка Solar SIEM

### Сбор из Windows

Выберите журналы, включённые политикой аудита, например Security и System. Если нужные события уже поступают с этих хостов, проверьте действующий коллектор перед добавлением нового.

- **Локальный сбор.** Установите агент на источник. В коллекторе «Журнал событий Windows» укажите нужные каналы.
- **Через WEF.** Проверьте подписку на сервере WEC. Агент установите на этом сервере и направьте коллектор на журнал `Forwarded Events`.
- **Удалённый сбор.** На промежуточном сервере установите агент удалённого сбора и выберите «Журнал событий Windows (RPC)».

Выполните одно аудируемое действие и сравните идентификатор события, исходный компьютер и время в Windows и Solar SIEM.

**Документация Heftech**

[Журналы Windows](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/windows/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Устранение неполадок

### Ошибка подключения к удаленному хосту

1. На агенте открыть EventViewer. Подключиться к удаленному Windows хосту. Появляется ошибка:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/c4028cea7a.png)

Ошибка

1. Проверить связность:

- На SIEM агенте выполнить команду telnet <ip хоста> <порт>;

- Или powershell команду Test-NetConnection -ComputerName <ip хоста> -Port <порт>;

- Выполнить трассировку tracert <ip хоста>.

1. Разрешить сетевое подключение между агентом и Windows хостом на порты TCP 135, 49152-65535. Также TCP 139, 445, и UDP 137, 138.

1. Для Exchange 2010 может потребоваться разрешить дополнительный порты: TCP 6005 – 58321

1. Для Exchange 2016/2019 требуется разрешить порты 6400-6402 (процесс wininit.exe слушает эти порты). TCP 6400-6402 (By default, the RPC Client Access service on an Exchange 2010 Client Access server uses the TCP End Point Mapper port (TCP/135) and the dynamic RPC port range (6005-59530) for outgoing connections).

### Ошибка с правами доступа (Access Denied)

1. На агенте открыть EventViewer. Подключиться к удаленному Windows хосту. Появляется сообщение Access Denied (5).

1. Возможная причина – УЗ не добавлена в группу «Event Log Readers». Указано в пункте «3.1.1 Добавление доменной учетной записи и политики».

1. Другая причина ошибки – слишком длинное название учетной записи. Для SAMAccountName существует ограничение в 20 символов.

### Отсутствие критический событий аудита (4688)

1. Если отсутствуют события создания процессов 4688. Причина: политика аудита не применяется.

1. Запросить RSOP отчет через выполнение команды на Windows хосте под Администратором: gpresult /r GPOReport_hostname.html.

1. Запросить отчет политики аудита, который выгружается из оснастки для управления политиками в домене. Проверить результат применения политики.

### Журналы и веб ссылки для диагностики проблем с WEC

Журналы:

- System.

- Application and Services Logs\ Microsoft\Windows\EventCollector\Operational.

- Application and Services Logs\ Microsoft\Windows\EventLog-ForwardingPlugin\Operational.

- Application and Services Logs\ Microsoft\Windows\Windows Remote Management\Operational.

Веб ссылки:

1. Setting up a Source Initiated Subscription on an Event Collector Computer.

```
https://blogs.technet.microsoft.com/supportingwindows/2016/07/18/setting-up-a-source-initiated-subscription-on-an-event-collector-computer/
```

1. How to enable WinRM (HTTP) via Group Policy.

```
http://www.vkernel.ro/blog/how-to-enable-winrm-http-via-group-policy
```

1. Troubleshooting.

```
https://support.logbinder.com/SuperchargerKB/50119/3-Troubleshooting-a-Problem-Forwarder
```

1. Error Code 2150859027.

```
https://docs.microsoft.com/en-us/troubleshoot/windows-server/admin-development/events-not-forwarded-by-windows-server-collector
```

1. Проблема с правами доступа до журнала Sysmon.

```
https://blog.2code-monte.co.uk/2019/07/06/set-up-windows-event-forwarding-with-sysmon-using-group-policy-free-siem-part-3/
```

1. Windows Firewall на WEC сервере блокирует подключения клиентов. Необходимо добавить правило, разрешающее доступ на порту TCP\5986

```
netsh firewall add portopening TCP 5986 "Winrm HTTPS Remote Management"
```

1. WEC-сервер и клиенты не могут обращаться к листу отзыва сертификатов. Необходимо проверить успешность обращения к листу отзыва сертификатов:

```
Certutil –verify -urlfetch –v certificate.cer (command line)
Certutil –url certname.cer (GUI)
```

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/8eed4f59cd.png)

Проверка успешности обращения к листу отзыва сертификатов

### Ошибки WEC с прослушивателем (2150859023/2150859029)

Ошибки 2150859023 и 2150859029 вызваны проблемой клиент-серверного взаимодействия, поэтому в первую очередь стоит проверить сетевую доступность сервера со стороны клиента по соответствующему порту (5985 для хостов внутри одного домена, 5986 для взаимодействия хостов из разных доменов), а потом проверить верными ли сертификатами шифруется трафик в случае HTTPS (TCP/5986).

## Приложение

### Код скрипта для настройки политик расширенного аудита

> Утилита auditpol позволяет изменять параметры локальной политики безопасности на хосте. Список всех категорий\подкатегорий можно посмотреть командой auditpol /list /subcategory:* -v.

> Что выполняет скрипт: записывает текущие настройки в файл solar_siem_audit_log.txt, изменяет параметры политики, записывает новые настройки в файл.

```
Echo ….Current status of policies > solar_siem_audit_log.txt
auditpol /get /category:* >> solar_siem_audit_log.txt
echo ….Configuring Advanced Audit policy >> solar_siem_audit_log.txt
echo ….Enabling Account Logon policy
::auditpol /set /category:”Account Logon” /failure:enable /success:enable
::auditpol /set /category:{69979850-797A-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Credential Validation” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE923F-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Kerberos Authentication Service” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9242-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Kerberos Service Ticket Operations” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9240-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Other Account Logon Events” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9241-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
echo ….Enabling Account Management policy
::auditpol /get /category:”Account Management” /failure:enable /success:enable
::auditpol /get /category:{6997984E-797A-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Computer Account Management” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9236-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Security Group Management” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9237-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Distribution Group Management” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9238-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Application Group Management” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9239-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Other Account Management Events” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE923A-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”User Account Management” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9235-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
echo ….Enabling Detailed Tracking policy
::auditpol /set /subcategory:”Process Creation” /success:enable
auditpol /set /subcategory:{0CCE922B-69AE-11D9-BED3-505054503030} /success:enable
::auditpol /set /subcategory:”Process Termination” /success:enable
auditpol /set /subcategory:{0CCE922C-69AE-11D9-BED3-505054503030} /success:enable
::auditpol /set /subcategory:”Plug and Play Events” /success:enable
auditpol /set /subcategory:{0CCE9248-69AE-11D9-BED3-505054503030} /success:enable
echo ….Enabling DS Access policy
::auditpol /set /category:”DS Access” /failure:enable /success:enable
::auditpol /set /category:{6997984F-797A-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Directory Service Changes” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE923C-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Directory Service Replication” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE923D-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Detailed Directory Service Replication” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE923E-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Directory Service Access” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE923B-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
echo ….Enabling Logon/Logoff policy
::auditpol /set /subcategory:”Account Lockout” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9217-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Logon” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9215-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Other Logon/Logoff Events” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE921C-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Logoff” /success:enable
auditpol /set /subcategory:{0CCE9216-69AE-11D9-BED3-505054503030} /success:enable
::auditpol /set /subcategory:”Special Logon” /success:enable
auditpol /set /subcategory:{0CCE921B-69AE-11D9-BED3-505054503030} /success:enable
echo ….Enabling Object Access policy
::auditpol /set /subcategory:”Certification Services” /success:enable /failure:enable
auditpol /set /subcategory:{0CCE9221-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Detailed File Share” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9244-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”File Share” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9224-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”File System” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE921D-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Kernel Object” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE921F-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Other Object Access Events” /success:enable
auditpol /set /subcategory:{0CCE9227-69AE-11D9-BED3-505054503030} /success:enable
::auditpol /set /subcategory:”Registry” /success:enable
auditpol /set /subcategory:{0CCE921E-69AE-11D9-BED3-505054503030} /success:enable
::auditpol /set /subcategory:”SAM” /success:enable
auditpol /set /subcategory:{0CCE9220-69AE-11D9-BED3-505054503030} /success:enable
echo ….Enabling Policy Change policy
::auditpol /set /subcategory:”Audit Policy Change” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE922F-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Authentication Policy Change” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9230-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Authorization Policy Change” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9231-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Filtering Platform Policy Change” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9233-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Other Policy Change Events” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9234-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
echo ….Enabling Privilege Use policy
::auditpol /set /subcategory:”Sensitive Privilege Use” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9228-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
echo ….Enabling System policy
::auditpol /set /subcategory:”Other System Events” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9214-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Security State Change” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9210-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
::auditpol /set /subcategory:”Security System Extension” /failure:enable /success:enable
auditpol /set /subcategory:{0CCE9211-69AE-11D9-BED3-505054503030} /failure:enable /success:enable
echo ….New status of policies >> solar_siem_audit_log.txt
auditpol /get /category:* >> solar_siem_audit_log.txt
```

### Код скрипта для изменения размера журнала и включения политик

> Скрипт PowerShell выполняет следующее: Увеличивает размер журналов и аудита команд, Включает аудит выполняемых команд, Включает логирование скриптов PowerShell.

```
##Increase Event Log size
wevtutil set-log Security /ms:2097152000
wevtutil set-log System /ms:64000
wevtutil set-log Application /ms:64000
##Include command line in process creation events
New-Item -Path “HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Policies\System\Audit” -Force
Set-ItemProperty -Path “HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Policies\System\Audit” -Name “ProcessCreationIncludeCmdLine_Enabled” -Value 1 -Force
##Turn on Script-Block Logging
New-Item -Path “HKLM:\SOFTWARE\Wow6432Node\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging” -Force
Set-ItemProperty -Path “HKLM:\SOFTWARE\Wow6432Node\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging” -Name “EnableScriptBlockLogging” -Value 1 -Force
#Turn on Module Logging
New-Item -Path “HKLM:\SOFTWARE\Wow6432Node\Policies\Microsoft\Windows\PowerShell\ ModuleLogging” -Force
Set-ItemProperty -Path “HKLM:\SOFTWARE\Wow6432Node\Policies\Microsoft\Windows\PowerShell\ModuleLogging” -Name “EnableModuleLogging” -Value 1 -Force
```

### Код скрипта для настройки аудита реестра

> Скрипт PowerShell выполняет следующее: добавляет ветки реестра, назначает разрешения для аудита доступа к объектам реестра.

```
function logWriteLine($logLine)
{
    Write-Output ("{0} {1}" -f (Get-Date -f "yyyy.MM.dd HH:mm:ss.ms"), $logLine)
}
#General Audit Policies
$regValues = (
("HKLM:SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging", "EnableScriptBlockLogging", 1, "DWORD"),
("HKLM:SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging", "EnableModuleLogging", 1, "DWORD"),
("HKLM:SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging\ModuleNames", "Microsoft.Powershell.*", "Microsoft.Powershell.*", "String"),
("HKLM:SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Channels\Microsoft-Windows-Authentication/ProtectedUser-Client", "Enabled", 1, "DWORD"),
("HKLM:SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Channels\Microsoft-Windows-Authentication User Interface/Operational", "Enabled", 1, "DWORD"),
("HKLM:SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit", "ProcessCreationIncludeCmdLine_Enabled", 1))`
| ForEach-Object {[pscustomobject]@{Key = $_[0]; Name = $_[1]; Value = $_[2]; PropertyType = $_[3]}}
$audit_reg_keys =
'HKCR:\exefile\shell',
'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced\Folder\Hidden\SHOWALL',
'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\policies\Explorer',
'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System',
'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run',
'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Run',
'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce',
'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\RunOnce',
'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services',
'HKLM:SOFTWARE\Policies\Microsoft\Windows\',
'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows',
'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon',
'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options',
'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run',
'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce',
'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa',
'HKLM:\SYSTEM\CurrentControlSet\Services',
'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders',
'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest',
'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server',
'HKLM:\SYSTEM\CurrentControlSet\Enum\USBSTOR',
'HKLM:\SOFTWARE\Policies\Microsoft\Windows\Safer\CodeIdentifiers\0\Paths',
'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore',
'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\EMDMgmt'
# Configure Registry settings for Auditing Policies
if($regValues)
{
    foreach($val in $regValues)
    {
        try
        {
            if (Test-Path $val.Key)
            {
                logWriteLine ("start processing of {0}\{1}" -f $val.Key, $val.Name)
                $currentValue = Get-ItemProperty -Path $val.Key -Name $val.Name -ErrorAction SilentlyContinue
                $oldValue = $currentValue.("{0}" -f $val.Name)
                if($oldValue -ne $val.Value)
                {
                    set-itemproperty -Path $val.Key -Name $val.Name -Value $val.Value
                    logWriteLine ("Desired value successfully set")
                }
                else
                {
                    logWriteLine ("Current value is already ok. Just move forward")
                }
            }
            else
            {
                New-Item -Path $val.Key -Force | Out-Null
                New-ItemProperty -Path $val.Key -Name $val.Name -PropertyType $val.PropertyType -Force | Out-Null
                logWriteLine ("start processing of {0}\{1}" -f $val.Key, $val.Name)
                $currentValue = Get-ItemProperty -Path $val.Key -Name $val.Name -ErrorAction SilentlyContinue
                $oldValue = $currentValue.("{0}" -f $val.Name)
                if($oldValue -ne $val.Value)
                {
                    set-itemproperty -Path $val.Key -Name $val.Name -Value $val.Value
                    logWriteLine ("Desired value successfully set")
                }
            }
        }
        catch {
            logWriteLine ("some problems during processing:{0}" -f $_.Exception.Message)
        }
    }
}
#Configure Audit Settings on the critical registry keys
New-PSDrive -Name HKCR -PSProvider Registry -Root "HKEY_CLASSES_ROOT"
Foreach($key in $audit_reg_keys) {
	if (Test-Path $key)
		{
			logWriteLine ("start processing of {0}" -f $key)
			$path = $key
			$user = 'Everyone'
			$auditRules = "CreateSubKey", "CreateLink", "SetValue", "Delete", "ChangePermissions"
			$inheritType = 'ContainerInherit'
			$propagationFlags = 'None'
			$auditType = "Success,Failure"
			$rule = New-Object System.Security.AccessControl.RegistryAuditRule($user,$auditRules,$inheritType,$propagationFlags,$auditType)
			$acl = Get-Acl $path -Audit
			$acl.AddAuditRule($rule)
            try
            {
			    Set-Acl -AclObject $acl -Path $path
                write-host "Success" -Foregroundcolor green
            }
            catch
            {
            }
		}
	else
		{
			logWriteLine ("Registry key {0} does not exists. Skipping..." -f $key)
		}
}
```

## Дополнительная документация

- <https://www.anti-malware.ru/practice/methods/Setting-up-auditing-in-Windows-for-full-SOC-monitoring>
- <https://learn.microsoft.com/ru-ru/windows/security/threat-protection/auditing/advanced-security-auditing>
