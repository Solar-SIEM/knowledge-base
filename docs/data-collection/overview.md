# Сбор событий

Раздел описывает источники событий, настройку коллекторов, парсинг и нормализацию данных перед подачей в SIEM.

* [Категоризация нового источника под существующее правило корреляции](new_source_categorization.md)

## Подключение источников к Solar SIEM

Выберите продукт, чтобы настроить аудит на источнике, подключить коллектор и проверить поступление событий. Если для продукта есть несколько инструкций, выберите нужную версию или операционную систему.

### А–Я

| Вендор или проект | Инструкции |
| --- | --- |
| **АйТи Бастион** | [СКДПУ НТ](sources/ayti-bastion/skdpu-nt.md) |
| **Базальт СПО** | [Альт 10 СП](sources/bazal-t-spo/al-t-10-sp.md) · [Альт 8 СП](sources/bazal-t-spo/al-t-8-sp.md) |
| **Базис** | [Virtual Security 3.7.7](sources/bazis/virtual-security-3-7-7.md) |
| **Вебмониторэкс** | [WAF](sources/vebmonitoreks/waf.md) |
| **ГК Солар** | [Solar NGFW 1.4.1](sources/gk-solar/solar-ngfw-1-4-1.md) · [Solar SafeInspect](sources/gk-solar/solar-safeinspect.md) · [Solar webProxy 4.2.1](sources/gk-solar/solar-webproxy-4-2-1.md) |
| **ИнфоТеКС** | [ViPNet Coordinator](sources/infoteks/vipnet-coordinator.md) · [ViPNet IDS](sources/infoteks/vipnet-ids.md) |
| **Код Безопасности** | [Secret Net Studio 8.6](sources/kod-bezopasnosti/secret-net-studio-8-6.md) · [vGate R2 4.8](sources/kod-bezopasnosti/vgate-r2-4-8.md) · [Континент 3.7](sources/kod-bezopasnosti/kontinent-3-7.md) · [Континент 3.9](sources/kod-bezopasnosti/kontinent-3-9.md) · [Континент 4](sources/kod-bezopasnosti/kontinent-4.md) |
| **Лаборатория Касперского** | [Endpoint Security для Linux](sources/laboratoriya-kasperskogo/endpoint-security-dlya-linux.md) · [Secure Mail Gateway](sources/laboratoriya-kasperskogo/secure-mail-gateway.md) · [Security Center](sources/laboratoriya-kasperskogo/security-center.md) · [Security Center Linux 14](sources/laboratoriya-kasperskogo/security-center-linux-14.md) · [Web Traffic Security](sources/laboratoriya-kasperskogo/web-traffic-security.md) |
| **С-Терра** | [С-Терра](sources/s-terra/s-terra.md) |
| **Яндекс** | [Yandex Cloud](sources/yandeks/yandex-cloud.md) · [Яндекс Диск 360](sources/yandeks/yandeks-disk-360.md) |

### A–Z

| Вендор или проект | Инструкции |
| --- | --- |
| **Apache Software Foundation** | [Apache HTTP Server](sources/apache-software-foundation/apache-http-server.md) |
| **Arbor Networks** | [Pravail APS](sources/arbor-networks/pravail-aps.md) |
| **Arenadata** | [ADB](sources/arenadata/adb.md) · [ADCM](sources/arenadata/adcm.md) · [ADS](sources/arenadata/ads.md) · [QuickMarts](sources/arenadata/quickmarts.md) |
| **Check Point** | [Gaia OS — Expert Mode](sources/check-point/gaia-os-expert-mode.md) · [NGFW](sources/check-point/ngfw.md) |
| **Cisco** | [ASA](sources/cisco/asa.md) · [AsyncOS ESA](sources/cisco/asyncos-esa.md) · [AsyncOS WSA](sources/cisco/asyncos-wsa.md) · [Firepower](sources/cisco/firepower.md) · [IOS](sources/cisco/ios.md) |
| **Eltex** | [Коммутаторы Eltex](sources/eltex/kommutatory-eltex.md) |
| **Falco** | [Falco](sources/falco/falco.md) |
| **FreeIPA** | [FreeIPA](sources/freeipa/freeipa.md) |
| **FreeRADIUS** | [FreeRADIUS](sources/freeradius/freeradius.md) |
| **HashiCorp** | [Vault 1.15](sources/hashicorp/vault-1-15.md) |
| **ISC** | [BIND 9](sources/isc/bind-9.md) |
| **Keycloak** | [Keycloak 21.1.1](sources/keycloak/keycloak-21-1-1.md) · [Keycloak 26.2.2-alt](sources/keycloak/keycloak-26-2-2-alt.md) |
| **MariaDB** | [MariaDB — Unix](sources/mariadb/mariadb-unix.md) · [MariaDB — Windows](sources/mariadb/mariadb-windows.md) |
| **Microsoft** | [Active Directory — аудит GPO](sources/microsoft/active-directory-audit-gpo.md) · [AD CS](sources/microsoft/ad-cs.md) · [AD FS](sources/microsoft/ad-fs.md) · [DHCP](sources/microsoft/dhcp.md) · [DNS](sources/microsoft/dns.md) · [DNS и DHCP](sources/microsoft/dns-i-dhcp.md) · [IIS](sources/microsoft/iis.md) · [Network Policy Server](sources/microsoft/network-policy-server.md) · [SQL Server](sources/microsoft/sql-server.md) · [Windows](sources/microsoft/windows.md) · [Windows Sysmon](sources/microsoft/windows-sysmon.md) |
| **Netgate** | [pfSense](sources/netgate/pfsense.md) |
| **OpenConnect** | [OpenConnect VPN Server](sources/openconnect/openconnect-vpn-server.md) |
| **OpenLDAP** | [OpenLDAP](sources/openldap/openldap.md) |
| **Oracle** | [MySQL — Unix](sources/oracle/mysql-unix.md) · [MySQL — Windows](sources/oracle/mysql-windows.md) · [Oracle Database](sources/oracle/oracle-database.md) |
| **oVirt** | [oVirt](sources/ovirt/ovirt.md) |
| **Positive Technologies** | [PT AF PRO 4.1](sources/positive-technologies/pt-af-pro-4-1.md) · [PT Application Firewall](sources/positive-technologies/pt-application-firewall.md) · [PT ISIM](sources/positive-technologies/pt-isim.md) |
| **Postgres Professional** | [Postgres Pro Standard 16 — pg_proaudit](sources/postgres-professional/postgres-pro-standard-16-pg-proaudit.md) |
| **Radware** | [DefensePro](sources/radware/defensepro.md) |
| **Samba** | [Samba DC](sources/samba/samba-dc.md) |
| **Squid** | [Squid](sources/squid/squid.md) |
| **Stonesoft** | [StoneGate FW](sources/stonesoft/stonegate-fw.md) |
| **Tarantool** | [Tarantool](sources/tarantool/tarantool.md) |
| **VMware** | [ESXi](sources/vmware/esxi.md) · [vCenter](sources/vmware/vcenter.md) · [vCloud Director 10](sources/vmware/vcloud-director-10.md) |
| **WALLIX** | [AdminBastion](sources/wallix/adminbastion.md) |
