# Active Directory — аудит GPO — подключение к Solar SIEM и настройка аудита

## Введение

В операционных системах Microsoft Windows механизм групповых политик играет ключевую роль в управлении настройками различных элементов инфраструктуры: операционных систем, приложений, пользователей. Данная инструкция описывает способы контроля изменений объектов групповых политик (Group Policy Object, далее GPO) в среде Active Directory. Аудит GPO, хранящихся локально на хостах, не входит в данную инструкцию.

## Требования для получения событий аудита GPO

События аудита GPO записываются в журнал Security на контроллерах домена, поэтому необходимым условием является настроенное получение событий аудита Microsoft Active Directory в SIEM. Настройка аудита на контроллерах домена описана в [инструкции для Windows](windows.md).

## Инструкция по настройке источника

### Общая информация по источнику

Все объекты GPO хранятся в Active Directory в каталоге CN=Policies,CN=System,DC=mydomain,DC=local, а соответствующие им конфигурационные файлы и скрипты, исполняемые во время применения политик на конечных хостах клиентскими расширениями (client side extensions, CSE), лежат в каталоге SYSVOL на контроллерах домена. На этих объектах должен быть включен аудит, что позволит контролировать любые возможные каналы модификации GPO.

Список событий, регистрируемых при изменении GPO, представлен в Таблица 1.

| Event ID | Название |
| --- | --- |
| 5136 | A directory service object was modified. |
| 5137 | A directory service object was created. |
| 5138 | A directory service object was undeleted. |
| 5139 | A directory service object was moved. |
| 5141 | A directory service object was deleted. |
| 4663 | An attempt was made to access an object. |
| Таблица 1 – События аудита GPO |  |

В этих событиях объект GPO идентифицируется по distinguishedName, состоящего из GUID, поэтому для получения читаемого имени политики из displayName необходимо скачивать по расписанию список всех групповых политик домена через общий скрипт импорта из Active Directory.

Значение версии групповой политики используется CSE для определения необходимости применения каждого конкретного объекта GPO. Текущая версия GPO хранится в атрибуте versionNumber объекта groupPolicyContainer в Active Directory и в файле GPT.ini в каталоге SYSVOL. Любое изменение параметров внутри групповой политики вызывает инкремент ее версии отдельно для раздела Computer Configuration и для User Configuration, и следом появление событий аудита Audit Directory Service Changes и Audit File System (см. Таблица 1)

### Настройка аудита контейнера GPO

1. При необходимости установить редактор ADSI (Active Directory Service Interface) через «Add/remove features»

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/5e52ee6d29.png)

Рисунок 1 – Установка оснасток и командлетов для работы с Active Directory

1. Открыть редактор ADSI ADSIEdit.msc и подключиться к Default Naming Context

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/234441d962.png)

Рисунок 2 – Подключение к Default Naming Context в интерфейсе ADSIEdit

1. После успешного подключения в левой панели отобразится дерево Default Naming Context

1. Двойным нажатием мыши по соответствующим узлам перейти в CN=Policies,CN=System,DC=mydomain,DC=local. После выбора CN=Policies в правой части отобразится список имеющихся групповых политик (Object Class groupPolicyContainer).

1. Правой кнопкой мыши открыть Properties объекта CN=Policies, переключиться на вкладку Security и нажать кнопку Advanced.

1. В окне Advanced Security Settings для CN=Policies открыть вкладку Audit.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/3bda4a4fb1.png)

Рисунок 3 – Настройка аудита контейнеров GPO

1. Добавить SACL (System Access Control List) для пользователя Everyone, область применения This object only для успешных доступов типа Create groupPolicyContainer:

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/71bf53b6d7.png)

Рисунок 4 – Настройка SACL для аудита GPO

1. Добавить SACL для пользователя Everyone, область применения Descendant groupPolicyContainer objects для успешных доступов типа Delete и Modify Permissions

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/23254cf084.png)

Рисунок 5 - Настройка SACL для аудита GPO (продолжение)

1. Добавить SACL для пользователя Everyone, область применения Descendant groupPolicyContainer objects для успешных доступов типа Write versionNumber

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/a3a56bdfbd.png)

Рисунок 6 - Настройка SACL для аудита GPO (продолжение)

Указанные параметры аудита являются минимально необходимыми и позволят выявить следующие активности:

- Создание GPO – событие 5137

- Модификация GPO – событие 5136 (изменяется атрибут versionNumber)

- Линковка GPO – событие 5136 (изменяемый атрибут gPLink, для которого аудит включается по умолчанию)

- Изменение разрешения «Applies to» GPO – событие 5136 (изменяемый атрибут nTSecurityDescriptor, необходимо добавить SACL, как указано выше)

- Удаление GPO – событие 5141

При необходимости, можно добавить контроль других атрибутов, например, displayName, что позволит отслеживать переименования GPO, или gPCMachineExtensionNames и gPCUserExtensionNames, которые могут редактироваться вручную в ADSI для изменения перечня используемых CSE.

### Настройка аудита шаблонов GPT

1. Убедиться, что на котроллерах домена включен аудит Success для категории Audit File System (в объекте GPO, настраивающем аудит на контроллерах, по пути Computer Configuration/Policies/Windows Settings/Advanced Audit Policy Configuration/Audit Policies/Object Access). Настройка аудита Windows выполняется по [инструкции для Windows](windows.md).

1. На котроллере домена открыть свойства каталога %systemroot%\SYSVOL, перейти на вкладку Security и нажать на кнопку Advanced.

1. В окне Advanced Security Settings for SYSVOL перейти на вкладку Auditing и нажать кнопку Edit.

1. Добавить SACL, которая отслеживает Успешные доступы для Everyone, применяется к This folder, subfolders and files, для следующих разрешений Create files / Write data, Create folders / append data, Delete subfolders and files, Delete, and Change permissions.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/ba446cac01.png)

Рисунок 7 – Добавление аудита на изменение файлов GPT

ВАЖНО! Не включать аудит любых операция, связанных с чтением файлов и атрибутов, иначе журнал Security будет переполнятся событиями аудита каждый раз, когда групповые политики будут применяться на каком-либо хосте.

Аудит изменений файлов GPT будет записывать событие 4663, в котором Object Name – путь до измененного файла (например, C:\Windows\SYSVOL\domain\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}\MACHINE\Some GPT file.xml) и выполненная операция Accesses (например, WriteData (or AddFile) AppendData (or AddSubdirectory or CreatePipeInstance)).

## Подготовка Solar SIEM

### Сбор из Windows

Выберите журнал Security контроллеров домена и проверьте регистрацию изменений GPO. Если нужные события уже поступают с этих хостов, проверьте действующий коллектор перед добавлением нового.

- **Локальный сбор.** Установите агент на источник. В коллекторе «Журнал событий Windows» укажите нужные каналы.
- **Через WEF.** Проверьте подписку на сервере WEC. Агент установите на этом сервере и направьте коллектор на журнал `Forwarded Events`.
- **Удалённый сбор.** На промежуточном сервере установите агент удалённого сбора и выберите «Журнал событий Windows (RPC)».

Выполните одно аудируемое действие и сравните идентификатор события, исходный компьютер и время в Windows и Solar SIEM.

**Документация Heftech**

[Журналы Windows](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/windows/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://learn.microsoft.com/en-us/archive/blogs/canberrapfe/auditing-group-policy-changes>
