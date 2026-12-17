# Falco — подключение к Solar SIEM и настройка аудита

## Введение

Falco представляет собой инструмент для аудита системных событий Linux-систем с расширенными возможностями. На основе заданных пользователем правил он отслеживает подозрительные системные события и записывает информацию им в стандартный вывод, syslog или указанный пользователем файл.

Настройте передачу событий Falco в Solar SIEM и проверьте, что коллектор получает оповещения о срабатывании правил.

В инструкции описаны настройки подсистемы аудита Falco для сбора и анализа событий в Solar SIEM.

## Требования для подключения Falco к Solar SIEM

Для подключения Falco к Solar SIEM необходимо выполнить следующие шаги, ниже пример:

- Установить Falco на источник.

- Применить правила для Falco.

- Настроить трафик между узлом источника и коллектором SIEM через порты UDP 514 или TCP 1468 (в зависимости от используемого протокола) в направлении коллектора SIEM.

- Настроить SIEM для приема событий от источника.

## Настройка источника

### Установка и настройка Falco

1. Отключить auditd

Falco и auditd не конфликтуют друг с другом, так как у них разный принцип работы, но смысла их держать одновременно на хосте нет. Если необходим auditd для своих целей, то могут оставить его включенным, однако на свой страх и риск, так как длительных специальных тестов влияния на производительность системы не проводилось.

1. Скачать архив с исполняемыми файлами и распаковывать его:

```
curl -L -O https://download.falco.org/packages/bin/x86_64/falco-0.38.2-x86_64.tar.gz
tar -xvf falco-0.38.2-x86_64.tar.gz\
```

В случае отсутствия подключения к сети системы – передать архив вместе с инструкцией

1. Скопировать файлы в корневую директорию:

```
cp -R falco-0.38.2-x86_64/* /
```

1. Создать папку /var/log/falco:

```
mkdir /var/log/falco
```

1. Положить файлы falco.yaml и falco_rules.local.yaml в директорию /etc/falco/ (если файлы уже есть - заменить).

1. Устанавливаем драйвер:

```
falcoctl driver install
```

По умолчанию установка проводится для драйвера modern eBPF.

Если же в таком режиме установить его не получается (например, версия ядра ниже 5.8, и обновить его нет возможности), то нужно произвести установку в режиме модуля ядра:

```
falcoctl driver config --type kmod
falcoctl driver install
```

При такой конфигурации Falco пытается загрузить готовый драйвер из официального хранилища. Если драйвер там по какой-то причине не находится (либо с хоста нет доступа в сеть), то скрипт пытается скомпилировать драйвер локально. Для этого необходимо установить зависимости:

Debian:

```
apt update -y
apt install -y curl dkms make linux-headers-$(uname -r)
```

CentOS:

```
yum makecache --refresh
yum install -y epel-release curl dkms make kernel-devel-$(uname -r) #если пакет ядра не находится, необходимо выполнить yum distro-sync и перезагрузить хост
```

1. Положить файлы служб для автоматического запуска в директорию /lib/systemd/system.

Для стандартной установки (modern eBPF) - falco-modern-bpf.service, для модуля ядра - falco-kmod.service и falco-kmod-inject.service.

Проверить что они появились в системе:

```
systemctl list-unit-files "falco*"
```

Если копирование файлов производилось под обычным пользователем, то нужно сменить владельцев файла на root:

chown root:root /lib/systemd/system/falco-modern-bpf.service

chown root:root /lib/systemd/system/falco-kmod.service

chown root:root /lib/systemd/system/falco-kmod-inject.service

Если установка произведена в режиме модуля ядра, то также необходимо проверить, работает ли сервис falco-kmod-inject.service:

systemctl status falco-kmod-inject.service

Если falco-kmod-inject.service не работает, то заменить в нем строчку

ExecStart=/sbin/modprobe falco»

на

«ExecStart= falcoctl driver install»

И перезапустить его:

systemctl daemon-reload

systemctl restart falco-kmod-inject.service

1. Запустить службу:

```
systemctl enable falco-modern-bpf.service # для стандартной установки
systemctl enable falco-kmod.service # для установки в режиме модуля ядра
```

1. В директории /etc/logrotate.d создать файл falco.conf с содержимым::

```
/var/log/falco/falco_events.log
{
    missingok
    size 8M
    compress
    rotate 5
    notifempty
}
```

### Настройка rsyslog для передачи событий

В директории /etc/rsyslog.d создать файл falco.conf с содержимым:

```
module(load="imfile" PollingInterval="10")
input(type="imfile" File="/var/log/falco/falco_events.log" Tag="falco-events" Facility="local6")
auth.*;authpriv.*;local6.* @<remote syslog server IP>:<port>
```

И перезапустить службу:

```
systemctl restart rsyslog
```

Если после рестарта служба syslog не может прочитать файл с логами, то выполнить:

chown syslog:syslog -R /var/log/falco

### Настройка сетевого взаимодействия

Для сетевого взаимодействия между источником событий Falco и коллектором SIEM необходимо разрешить доступ по 514 UDP\1468 TCP. От источника событий Falco к коллектору SIEM.

В виде таблицы:

| IP адрес источника | IP адрес назначения | Порт (Протокол\Транспорт) назначения | Действия над сетевым трафиком | Дополнительная информация |
| --- | --- | --- | --- | --- |
| IP адрес Falco | IP адрес коллектора<br>SIEM | 514 (UDP), 1468 (TCP) | Разрешить | Разрешить сетевое взаимодействие Falco → коллектор<br>SIEM. |

## Подготовка Solar SIEM

### Приём по Syslog

1. Для источника «Falco» проверьте формат исходящего сообщения и протокол передачи. Для обычных сообщений создайте коллектор с транспортом «Syslog».
2. Если используется точка сбора, задайте в коллекторе её IP-адрес и порт. На отправителе укажите ту же пару и согласуйте TCP или UDP. Порт 514 из типовых примеров подходит только при наличии соответствующего слушателя.
3. При прямой отправке без точки сбора возьмите IP одного из узлов Kubernetes из раздела `hosts` инвентаря кластера. Для обычного Syslog используйте 5051/TCP или 5051/UDP. Для TLS предусмотрены 5053/TCP для Syslog и 5063/TCP для CEF.
4. Сформируйте тестовое событие на источнике и найдите его в Solar SIEM. Сверьте время, имя узла и разобранные поля с исходным сообщением.

**Документация Heftech**

[Syslog](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/nix/) · [Сетевые порты](https://docs.heftech.ru/instruktsiia-po-nastroike-istochnikov-sobytii/ports/)

## Дополнительная документация

- <https://falco.org/docs/install-operate/installation/>
