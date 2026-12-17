# Gaia OS — Expert Mode — подключение к Solar SIEM и настройка аудита

## Введение

В инструкции описаны настройки журналирования команд Expert mode в Gaia OS для сбора и анализа событий в Solar SIEM.

Expert mode в Gaia OS — это продвинутый режим CLI, который предоставляет доступ к более широкому диапазону команд и возможностей. Он предназначен для более опытных администраторов или инженеров, которым требуется больший контроль и гибкость над конфигурацией и управлением устройства.

## Требования для подключения Gaia OS при журналировании команд в режиме Expert mode к Solar SIEM

Для подключения Gaia OS при журналировании команд в Expert mode к Solar SIEM необходимо выполнить требования:

- Настроить журналирование событий в Expert mode Gaia OS.

- Настроить отправку событий по Syslog.

- Настройка сетевого взаимодействия между Gaia OS и SIEM.

При использовании в IT-инфраструктуре организации межсетевого экрана или других средств для контроля сетевого трафика требуется настроить в них правила, разрешающие трафик между узлом источника и коллектора SIEM через порты UDP 514 или TCP 1468 (в зависимости от используемого протокола) в направлении коллектора SIEM.

## Настройка источника

### Настройка журналирования команд в режиме Expert mode для Gaia OS

Источник событий Gaia OS поддерживает запись событий стандарта syslog и отправку их на внешний syslog-сервер. На Gaia OS нужно настроить журналирование, отправку событий, указав в нем IP-адрес коллектора SIEM.

#### Настройка аудита команд Expert mode в Gaia

1. Подключиться к Gaia OS по SSH.

1. Войти в Expert mode.

1. Изменить /etc/security/pam_env.conf.

- Сделать резервную копию /etc/security/pam_env.conf:

```
[Expert@HostName]# cp /etc/security/pam_env.conf_original_<тут дата YYYY-MM-DD>
```

- Добавить BASH_LOGGER в /etc/security/pam_env.conf file:

```
[Expert@HostName]# echo 'BASH_LOGGER DEFAULT="ON"' >> /etc/security/pam_env.conf
```

1. Изменить /etc/cli.sh file:

- Сделать резервную копию /etc/cli.sh file:

```
[Expert@HostName]# cp /etc/cli.sh_original_<тут дата YYYY-MM-DD>
```

- Добавить BASH_LOGGER в /etc/cli.sh file:

```
[Expert@HostName]# sed -i '/Now launch the shell/a export BASH_LOGGER="ON"' /etc/cli.sh
```

1. Изменить etc/profile file:

- Сделать резервную копию /etc/profile file:

```
[Expert@HostName]# cp /etc/profile_original_<тут дата YYYY-MM-DD>
```

- Редактируем LOGNAME в/etc/profile file:

```
[Expert@HostName]# sed -i 's/LOGNAME=/#LOGNAME=/' /etc/profile
```

1. Изменить /etc/sudoers file:

- Сделать резервную копию /etc/sudoers:

```
[Expert@HostName]# cp /etc/sudoers_<тут дата YYYY-MM-DD>
```

- Сделать временную копию /etc/sudoers для редактирования:

```
[Expert@HostName]# cp /etc/sudoers /tmp/sudoers
```

- Добавить BASH_LOGGER и LOGNAME во временный файл:

```
[Expert@HostName]# sed -i 's/XAUTHORITY/XAUTHORITY BASH_LOGGER LOGNAME/' /tmp/sudoers
```

- Заменить основной файл sudoers на временный и удалить временный:

```
[Expert@HostName]# cp /tmp/sudoers /etc/sudoers
[Expert@HostName]# rm /tmp/sudoers
```

1. Изменить /etc/bashrc file:

- Сделать резервную копию /etc/bashrc:

```
[Expert@HostName]# cp /etc/bashrc_<тут дата YYYY-MM-DD>
```

- Добавить строку 'echo -ne "";' в файла /etc/bashrc:

```
[Expert@HostName]# sed -i 's/HOSTNAME:`/HOSTNAME:`echo -ne "";/' /etc/bashrc
```

Примечание: Во второй команде п. 7 есть и символ ‘ и символ ` (см. Рисунок 1).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/e7bb05ab6c.png)

Наличие символов ‘ и ` в команде

В логе clish.log будут записи Start executing и Processing (когда команда будет реально выполнена, будет запись Processing).

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/7c412a11bf.png)

Записи в файле clish.log

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/e361f47af4.png)

Вход в Expert mode

#### Включение отправки логов в SIEM

На Gaia-портале шлюза в Remote System Logging указать IP Address коллектора SIEM для приема событий, уровень – Info.

![Иллюстрация к настройке](../../../assets/images/data-collection/sources/7b3b030500.png)

Окно включения отправки логов на Gaia

Если поставить галочку «Send Syslog messages to managent server», возможно, логи появятся в SIEM через managent server без указания ip-адреса коллектора SIEM в Remote System Logging.

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий шлюзом Gaia OS и коллектором SIEM необходимо разрешить доступ по 514 UDP или 1468 TCP. От источника событий шлюза Gaia OS к коллектору SIEM.

В виде таблицы:

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP-адрес шлюз Gaia OS | IP-адрес<br>коллектор<br>SIEM | 514 (UDP)\1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие Gaia OS → коллектор<br>SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «Gaia OS — Expert Mode» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://sc1.checkpoint.com/documents/R80.40/WebAdminGuides/EN/CP_R80.40_Gaia_AdminGuide/Topics-GAG/Expert-Mode.htm>
