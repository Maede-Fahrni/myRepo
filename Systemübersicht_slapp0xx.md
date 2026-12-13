# DWH Webservices · Produktion und Qual

**Server:** `slapp053` · `slapp072` · `migzm922`  
**Dokumenttyp:** Einführung, Betriebsübersicht und Referenz · Basisstand 17.11.2026 · Qual-Bonbackend 02.12.2026

---

## Inhaltsverzeichnis

1. [Einstieg und Betriebsstand](#1-einstieg-und-betriebsstand)
2. [Software und Laufzeit](#2-software-und-laufzeit)
3. [Verarbeitung eines Aufrufs](#3-verarbeitung-eines-aufrufs)
4. [Webservices, URLs und Dateien](#4-webservices-urls-und-dateien)
5. [Ports und Zugriffskontrolle](#5-ports-und-zugriffskontrolle)
6. [SSH und lokale Tests](#6-ssh-und-lokale-tests)
7. [Verzeichnisse, Symlinks und Rechte](#7-verzeichnisse-symlinks-und-rechte)
8. [Dienste und Autostart](#8-dienste-und-autostart)
9. [Massgebliche Konfigurationen](#9-massgebliche-konfigurationen)
10. [PHP-FPM und Anwendungseinstellungen](#10-php-fpm-und-anwendungseinstellungen)
11. [Datenbanken, LDAP und Tlog-Backend](#11-datenbanken-ldap-und-tlog-backend)
12. [KUF-Betrieb und Passwörter](#12-kuf-betrieb-und-passwörter)
13. [Mailversand](#13-mailversand)
14. [Zertifikate und Vertrauensanker](#14-zertifikate-und-vertrauensanker)
15. [Logs, Diagnose und Administration](#15-logs-diagnose-und-administration)
16. [Nachgewiesener Stand und Qual-Abschluss](#16-nachgewiesener-stand-und-qual-abschluss)
17. [Sicherungen und Dokumentationsablage](#17-sicherungen-und-dokumentationsablage)

---

## 1. Einstieg und Betriebsstand

Diese zentrale Setup-Referenz beschreibt die DWH-Webservices in Produktion auf `slapp053`/`slapp072` und in Qual auf `migzm922`. Sie dient zum Auffinden von Anwendungen und Konfigurationen sowie zur Diagnose und Administration.

* **Stand:** 17. November 2026 (Basisinventar vom 9. November; produktive Tlog-Kontextweiterleitung und öffentliche Antworten am 10. November geprüft).
* **KUF:** Zusätzlich über Wsdwh auf beiden Slapps erreichbar. NAB-Suchbereiche, Anmeldediagnose und Konfigurationsrechte beider Slapps wurden am 17. November abgeglichen und geprüft.
* **Qual-HTTPS:** Am 9. November aktiviert und anschliessend geprüft.

### Einstieg für neue Mitarbeitende

1. Die Umgebung unterscheiden: Produktion besteht aus `slapp053` und `slapp072`, Qual aus `migzm922`.
2. In [Abschnitt 4](#4-webservices-urls-und-dateien) die Anwendung mit öffentlicher URL, Verzeichnis und Verarbeitung finden.
3. Mit der Architekturübersicht in [Abschnitt 3](#3-verarbeitung-eines-aufrufs) den Weg über Apache, PHP-FPM oder Tomcat nachvollziehen.
4. Den [Testablauf in Abschnitt 6](#6-ssh-und-lokale-tests) verwenden: SSH-Tunnel, Healthcheck, Loginseite und fachlicher Test für die gewählte Umgebung.
5. Für Einstellungen und Fehlerdiagnose [Abschnitt 9](#9-massgebliche-konfigurationen) und [Abschnitt 15](#15-logs-diagnose-und-administration) öffnen. Noch offene Abnahmen stehen in [Abschnitt 16](#16-nachgewiesener-stand-und-qual-abschluss).

### Serverübersicht

| Merkmal | slapp053 | slapp072 | migzm922 |
| :--- | :--- | :--- | :--- |
| **Umgebung** | Produktion / Referenzserver | Produktion / zweiter Backendserver | Qual / separate Datenbankziele |
| **Hostname** | `slapp053.dc.migros.ch` | `slapp072.dc.migros.ch` | `migzm922.migros.ch` |
| **Server-IP** | `146.67.40.52` | `146.67.40.57` | `146.67.41.22` |
| **Betriebsstatus** | Live über F5 | Live über F5 | DWH-Dienste aktiv; Qual-Gesamtabnahme offen |
| **Dienstkonto** | `admindwh:mdd` | `admindwh:mdd` | `admindwh:mdd` |
| **Home** | `/home/mdd/admindwh` | `/home/mdd/admindwh` | `/home/mdd/admindwh` |
| **CUNB Browser-Titel** | Cumulus Notbeleg · slapp053 | Cumulus Notbeleg · slapp072 | Cumulus Notbeleg · migzm922 |

Produktion ist über `webdwh.migros.net` und `wsdwh.migros.net` erreichbar. Felix hat die erfolgreichen Aufrufe nach der F5-Umschaltung bestätigt. Die Webdienste auf `migzm920` und `migzm921` sind gestoppt. Diese Altserver sind keine aktiven Webservice-Backends mehr.

`slapp053` bleibt die Verhaltensreferenz für `slapp072`. Qual übernimmt die moderne Verzeichnisstruktur, verwendet aber eigene URL-Namen, Ports und Datenbankziele. LDAP und CUNB-SMTP sind gemeinsam genutzte Infrastruktur.

> **Hinweis:** Qual-Apache verwendet HTTPS 2311/2280. Die öffentlichen Healthcheck- und Tlog-Kontextaufrufe über `webdwhq.migros.net` und `wsdwhq.migros.net` sind am 10. November erfolgreich geprüft. Die konkreten F5-Zertifikatsprüf- und Monitorprofile sind nicht direkt eingesehen. Qual-Tlog ist per HTTPS an `migzm773` angebunden und öffentlich erreichbar; ein fachlicher Qual-Bonabruf und die `getData`-Backendzuordnung bleiben offen.

---

## 2. Software und Laufzeit

### Installierte Komponenten (identisch auf `slapp053`, `slapp072` und `migzm922`)

| Komponente | Version / Stand |
| :--- | :--- |
| **SLES** | SUSE Linux Enterprise Server 15 SP7 |
| **Apache** | `2.4.66` |
| **PHP CLI** | `8.3.36` |
| **PHP-FPM** | `8.3.36` |
| **OpenJDK / Java** | `25.0.4.1` |
| **Tomcat** | `11.0.26` |
| **unixODBC** | `2.3.12-150600.1.4` |
| **Teradata ODBC** | `20.00.00.66-1` |
| **Postfix** | `3.8.4-150700.6.3.1` |

Apache verwendet `/usr/sbin/httpd2-prefork`, PHP `/usr/bin/php` und PHP-FPM `/usr/sbin/php-fpm`. Die Tomcat-Herstellerlaufzeit liegt unter `/usr/share/tomcat`; die Bibliotheken unter `/usr/share/java/tomcat`. Der historische Instanzname `m10_apache-tomcat-7.0.27` bezeichnet ausschliesslich den beibehaltenen Verzeichnispfad: Es läuft **Tomcat 11**, keine Tomcat-7-Laufzeit.

### Bibliotheken & Pfade

| Bibliothek / Verwendung | Pfad / Stand |
| :--- | :--- |
| **CUNB** | `/opt/dwh/software/cunb/dependencies/C05-20261016/` |
| **ZMV** | `/opt/dwh/software/zmv/dependencies/Z01-20261019/vendor/` |
| **Java-Webapp-Bibliotheken** | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/<Kontext>/WEB-INF/lib/` |
| **MySQL Connector/J** | `/opt/dwh/software/m10_apache-tomcat-7.0.27/lib/mysql-connector-j-26.7.0.jar` |
| **KUF** | Jakarta Faces 4.1.18; Weld 6.0.4.Final; Bouncy Castle 1.86 / Argon2id |
| **Teradata-Treiber** | `/opt/teradata/client/20.00/odbc_64/lib/tdataodbc_sb64.so`; UTF8 |

### PHP-Bibliotheken (identisch auf allen drei Servern)

* **CUNB:**
  * `paragonie/constant_time_encoding` v3.1.3
  * `phpmailer/phpmailer` v7.1.1
  * `phpseclib/phpseclib` 4.0.2
  * `symfony/polyfill-php82` v1.43.0
* **ZMV:**
  * `composer/pcre` 3.4.0
  * `maennchen/zipstream-php` 3.2.2
  * `markbaker/complex` 3.0.2
  * `markbaker/matrix` 3.0.1
  * `phpoffice/phpspreadsheet` 5.10.0
  * `psr/simple-cache` 3.0.0
  * `setasign/fpdf` 1.9.0

---

## 3. Verarbeitung eines Aufrufs

```text
[Client] ──(HTTPS)──▶ [F5 Frontend]
                           │
        ┌──────────────────┴──────────────────┐
        ▼ (Produktion: HTTPS 2310 / 2280)     ▼ (Qual: HTTPS 2311 / 2280)
[Apache: slapp053 / slapp072]           [Apache: migzm922]
        │                                     │
        ├────(Unix-Socket)───▶ [PHP-FPM: CUNB · NAB · ZMV · getData]
        │
        └────(AJP 127.0.0.1:17027 mit Secret)───▶ [Tomcat: KUF · Tlog]
```

* **Produktion (`slapp053` / `slapp072`):** Der Client verbindet sich mit dem öffentlichen F5-Frontend. F5 öffnet eine zweite TLS-Verbindung zum Apache des ausgewählten Produktionsservers. Apache `2310` bedient die Webanwendungen; Apache `2280` bedient `isalive`, Tlog und KUF auf beiden Slapps. Die Java-Anwendungen werden intern über AJP angesprochen. F5 benötigt keinen direkten Tomcat-Zugriff auf `7027`.
* **ARTS (`slapp053` / `slapp072`):** Verwendet zusätzlich einen eigenen HTTPS-VHost auf Port `2510` im Web-Apache. Er bedient ausschliesslich die Tlogprod-Weiterleitung und den `isalive`-Healthcheck. Nach der HTTP-302-Antwort ruft der Client den öffentlichen Wsdwh-Tlog-Endpunkt auf; der Bonabruf läuft über den vorhandenen Apache `2280` und Tomcat.
* **Qual (`migzm922`):** Apache lauscht ausschliesslich mit HTTPS auf `2311` und `2280`. Die F5-Ziele sind `webdwhq.migros.net` an `146.67.41.22:2311` und `wsdwhq.migros.net` an `146.67.41.22:2280` mit Server-SSL. Öffentliche Kontext- und Healthcheck-Antworten sind erfolgreich geprüft. Tomcat HTTP `7027` und AJP `17027` sind dort nur an `127.0.0.1` gebunden.
* **Sitzungs-Persistenz:** Sessions, CUNB-PIN-Zustände und Exporte sind hostlokal. Bei der Verwaltung der F5-Pools muss die Zuordnung einer laufenden Sitzung zum selben Backend berücksichtigt werden. Die konkrete F5-Persistenzkonfiguration ist nicht Bestandteil dieser Serverinventarisierung.

---

## 4. Webservices, URLs und Dateien

### Übersicht Webservices

| Anwendung / Zweck | Produktion: öffentlicher Einstieg | Qual: öffentlicher Einstieg | Physischer Anwendungspfad | Verarbeitung |
| :--- | :--- | :--- | :--- | :--- |
| **isalive** – Statischer Healthcheck | `https://webdwh.migros.net/isalive` | `https://webdwhq.migros.net/isalive` | `/opt/dwhweb/htdocs/isalive/index.html` | Apache, statisches HTML |
| **CUNB** – Cumulus-Notbelegprogramm | `https://webdwh.migros.net/cunb/` | `https://webdwhq.migros.net/cunb/` | `/opt/dwhweb/htdocs/crm/cunb` | Apache → `cunb.sock` → PHP-FPM |
| **NAB**<br>Notbelegauskunft / Mitarbeiterpunkte | `https://webdwh.migros.net/nab/` | `https://webdwhq.migros.net/nabq/` | `/opt/dwhweb/htdocs/crm/nab` | Apache → `nab.sock` → PHP-FPM |
| **ZMV**<br>Kontoversand / Datenfreigabe / Druck | `https://webdwh.migros.net/zmv/` | `https://webdwhq.migros.net/zmvq/` | `/opt/dwhweb/htdocs/crm/zmv` | Apache → `zmv.sock` → PHP-FPM |
| **COM / getData**<br>Auswertung KundenFrequenz | `https://webdwh.migros.net/com/ws/getData.php` | `https://webdwhq.migros.net/web/ws/getData.php` | `/opt/dwhweb/htdocs/com/ws/getData.php` | Apache → `com.sock` → PHP-FPM |
| **KUF**<br>Kassenumsätze und Kundenfrequenzen | `https://webdwh.migros.net/KUF/` | `https://webdwhq.migros.net/KUF-EDU/` | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/{KUF \| KUF-EDU}` | Apache → AJP `17027` → Tomcat → MySQL/TLS |
| **Tlog**<br>Kundenbon abrufen | `https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon` | `https://wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon` | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/{ws-tlog-v4 \| wsq-tlog-v4}` | Apache → AJP `17027` → Tomcat → SOAP/HTTPS |

### Produktive Weiterleitungen (`slapp053` & `slapp072`)

| Produktive Weiterleitung | Öffentlicher Einstieg | Ziel | Apache-Konfiguration |
| :--- | :--- | :--- | :--- |
| **DWH short_news** | `https://webdwh.migros.net/dwh/short_news.php` | `https://coredata.migros.net/ccqs/mddstatusmeldung/show` | `/opt/dwh/software/apache/web/prod/conf/extra/applications.conf` |
| **Tlogprod / ARTS** | `https://artsweb.migros.net/tlogprod/` | `https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon` | `/opt/dwh/software/apache/web/prod/conf/extra/arts.conf` (HTTPS 2510)<br>`.../extra/applications.conf` (zusätzlicher Zugang über HTTPS 2310) |

* **DWH short_news:** Apache-Weiterleitung mit HTTP `302` für exakt `/dwh/short_news.php`. Benötigt keine PHP-Datei oder eigene Anwendung. `GET` und `HEAD` über HTTPS `2310` sind für den F5 und den exakten lokalen Loopback zugelassen; Queryparameter werden nicht an Coredata weitergegeben. Die übrigen `/dwh`-Pfade sind nicht bereitgestellt.
* **Tlogprod:** Auf beiden Slapps als Apache-Weiterleitung mit HTTP `302` für `/tlogprod`, `/tlogprod/` und `/tlogprod/index.php` eingerichtet. `GET` und `HEAD` sind über HTTPS `2510` ausschliesslich aus dem F5-Netz zugelassen. Der zusätzliche Zugang über HTTPS `2310` erlaubt das F5-Netz und den exakten Loopback. Alle `GET`-Parameter werden unverändert an den bestehenden Tlog-Endpunkt weitergegeben. `Cache-Control: no-store` und `Referrer-Policy: no-referrer` gelten für diese Einstiege. Apache-Accesslogs enthalten den Pfad ohne Querywerte.

> **Hinweis zu ARTS (`artsweb.migros.net`):** Für `artsweb.migros.net` muss der zuständige F5-Pool mit Server-SSL auf `slapp053` (`146.67.40.52:2510`) und `slapp072` (`146.67.40.57:2510`) zeigen. Das öffentliche Frontend bleibt HTTPS `443`. Port `2510` entspricht der historischen ARTS-Zuordnung; auf den Slapps verwendet er ausschliesslich HTTPS. Die serverseitige Einrichtung ist abgeschlossen; die Umstellung des ARTS-F5-Pools ist separat erforderlich. Healthcheck: HTTPS `2510` `/isalive` mit HTTP `200`.

Die Webdwh-Adressen verwenden standardmässig HTTPS `443`. Wsdwh verwendet öffentlich HTTPS `8080`, intern zum Apache jedoch HTTPS `2280`. Zusätzlich steht `https://wsdwh.migros.net:8080/isalive/` als Healthcheck bereit. Port `8080` am F5 ist kein Tomcat-Port auf den Slapp-Servern.

### Zusätzliche KUF-Adresse (Produktion)

| Zusätzliche KUF-Adresse | slapp053 | slapp072 | Verarbeitung |
| :--- | :--- | :--- | :--- |
| `https://wsdwh.migros.net:8080/KUF` | Aktiv: `/KUF` → HTTP `308` nach `/KUF/`; Index und Login liefern HTTP `200`. | Aktiv: `/KUF` → HTTP `308` nach `/KUF/`; Index und Login liefern HTTP `200`. | F5 HTTPS `8080` → Apache HTTPS `2280` → AJP `127.0.0.1:17027` → vorhandene Anwendung KUF. |

KUF ist über Webdwh und zusätzlich über Wsdwh auf beiden Produktionsservern eingerichtet (Konfiguration: `/opt/dwh/software/apache/conf/extra/httpd-vhosts.conf`). Der KUF-Anwendungscode und das Datenbankziel sind bei beiden Zugriffswegen identisch. Stamm- und Loginseite der Wsdwh-Adresse wurden am 17.11.2026 öffentlich mit gültiger TLS-Prüfung erfolgreich aufgerufen.

### Tlog-Routen

Apache leitet auf beiden Produktionsservern den vollständigen Kontext `/ws-tlog-v4` einschliesslich Unterpfaden über AJP an die jeweils eigene Tomcat-Instanz auf `127.0.0.1:17027` weiter (mit internem AJP-Secret). Konfigurationsdateien: `/opt/dwh/software/apache/conf/extra/httpd-vhosts.conf` und `/opt/dwh/software/apache/web/prod/conf/extra/tlog.conf`. Zugelassen sind `GET`, `HEAD` und `POST` aus dem F5-Netz `164.14.176.0/23` oder vom exakten Loopback. `WEB-INF`, `META-INF` und Implementierungsdateien bleiben gesperrt.

**Produktive Tlog-Routen (`slapp053` / `slapp072`):**

| Produktive Tlog-Route | Erwartete Antwort | Verwendung |
| :--- | :--- | :--- |
| `https://wsdwh.migros.net:8080/ws-tlog-v4` | HTTP `302` nach `/ws-tlog-v4/` | Tomcat-Kontextweiterleitung; keine eigene Startseite |
| `https://wsdwh.migros.net:8080/ws-tlog-v4/` | HTTP `404` | Tomcat-Antwort, da kein Index bereitgestellt ist; kein Healthcheck |
| `https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon` | HTTP `400` ohne Pflichtparameter | Fachlicher Servlet-Endpunkt |
| `https://wsdwh.migros.net:8080/isalive/` | HTTP `200` | F5-Healthcheck |

**Qual-Tlog-Routen (`migzm922`):**  
Auf `migzm922` leitet `/opt/dwh/software/apache/web/qual/conf/extra/tlog.conf` den Kontext `/wsq-tlog-v4` an `ajp://127.0.0.1:17027/wsq-tlog-v4` weiter (beide Apache-Instanzen binden diese Datei ein).

| Qual-Tlog-Route | Erwartete Antwort | Verwendung |
| :--- | :--- | :--- |
| `https://wsdwhq.migros.net:8080/wsq-tlog-v4` | HTTP `302` nach `/wsq-tlog-v4/` | Tomcat-Kontextweiterleitung |
| `https://wsdwhq.migros.net:8080/wsq-tlog-v4/` | HTTP `404` | Keine Kontextstartseite; kein Healthcheck |
| `https://wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon` | HTTP `400` ohne Pflichtparameter | Servlet erreichbar; fachliches Qual-Backend separat konfigurieren |
| `https://wsdwhq.migros.net:8080/isalive/` | HTTP `200` | Healthcheck |

* **Pfad-Hinweise:** NAB/ZMV starten über `index.php` im jeweiligen Verzeichnis. Die Qual-URLs `/nabq/` und `/zmvq/` werden durch Apache-Aliase auf `crm/nab` und `crm/zmv` abgebildet. `getData` liegt physisch immer unter `com/ws`, in Qual lautet die Route `/web/ws/getData.php`.
* **CUNB-Titel:** CUNB setzt den Browser-Tabtitel als festen Text in `/opt/dwhweb/htdocs/crm/cunb/view/header.php`, Zeile 7. Der Zusatz lautet auf jedem Server wie dessen Name.

### Java-Deployments & Funktionsübersicht

| Java-Anwendung | Produktion: Deployment | Qual: Deployment |
| :--- | :--- | :--- |
| **KUF** | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/KUF` | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/KUF-EDU` |
| **Tlog** | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/ws-tlog-v4` | `/opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/wsq-tlog-v4` |
| **KUF JNDI-Kontext** | `/opt/dwh/software/m10_apache-tomcat-7.0.27/conf/Catalina/localhost/KUF.xml` | `/opt/dwh/software/m10_apache-tomcat-7.0.27/conf/Catalina/localhost/KUF-EDU.xml` |

| Anwendung | Anmeldung / Eingabe | Funktionseinstellungen |
| :--- | :--- | :--- |
| **CUNB** | Eigener Login mit PIN-Mail, Session und CSRF-Schutz | Mail und DB-Schreiben aktiv. `stores.php`/`transfer.php` sowie SFTP zu `migzm780` deaktiviert. Punkte: zwei Nachkommastellen. |
| **NAB** | LDAPS-Anmeldung und Rollenprüfung | Auskunft und freigegebene Schreibfunktionen; Migros-Login/API-Komponente deaktiviert (`api.available=false`). |
| **ZMV** | LDAPS-Anmeldung und Rollenprüfung | DB-Schreiben aktiv; XLSX/PDF-Druck. |
| **getData** | `sId`, `table`, `sharedPassword`; Tageshash aus Shared Secret + `YYYYMMDD`, Europe/Zurich | `KundenFrequenz`. XML-Inhalt mit `text/html; charset=ISO-8859-1` für bestehende Konsumenten. `FrequenzClassic` ist nicht verfügbar und liefert `99999 / Unbekannte Auswertung`. |
| **Tlog** | GET-Query oder POST-Formular: `user`, `password`, `date`, `storeid`, `term`, `trxnum` | Werte URL-kodieren; führende Nullen bei `storeid` erhalten. Ohne vollständige Parameter HTTP `400`. |
| **KUF** | DB-Benutzer, Argon2id-Hash, Session und JSF-ViewState | Reguläre Erfassung mit `verarbeitungsCode=0`; kein Demo-Login. Produktionspasswörter sind gehasht. |

---

## 5. Ports und Zugriffskontrolle

### Produktion (`slapp053` / `slapp072`)

| Port / Protokoll | Listener | Zugelassene Verwendung |
| :--- | :--- | :--- |
| `2310` / HTTPS | Eigene Server-IP und `127.0.0.1` | F5-Netz `164.14.176.0/23` → Server-IP; lokal exakt `127.0.0.1` → `127.0.0.1`. Sieben Anwendungspfade sowie `/dwh/short_news.php` und `/tlogprod/`. |
| `2510` / HTTPS | Nur eigene Server-IP | ARTS: nur F5-Netz `164.14.176.0/23`. `/tlogprod`, `/tlogprod/` und `/tlogprod/index.php` liefern HTTP `302`; `/isalive` liefert `200`. Kein Loopback-Listener auf `2510`. |
| `2280` / HTTPS | Eigene Server-IP und `127.0.0.1` | F5-Netz → Server-IP und lokaler Loopback. `isalive`, Tlog und KUF auf beiden Slapps. Interne Diagnose nur lokal. |
| `7027` / HTTPS | Eigene Server-IP und `127.0.0.1` | Nur lokaler Loopback erlaubt. Der Server-IP-Listener besteht, ist für F5 und andere direkte Quellen gesperrt. |
| `17027` / AJP | `127.0.0.1` | Interner Apache→Tomcat-Proxy mit Secret. |
| `37027` / Shutdown | `127.0.0.1` | Internes Tomcat-Shutdown-Signal mit Token. |
| `8443` | Kein Serverlistener | Nur möglicher Arbeitsplatzport eines SSH-Tunnels. |
| ICMP Echo-Request, Typ 8 | Eigene Server-IP | F5-Netz `164.14.176.0/23` für den Node-Monitor; kein weiterer Webport. |

Auf den Slapps ist F5 ausschliesslich für HTTPS `2310`/`2280`/`2510` und den gezielten ICMP-Echo-Monitor zugelassen. HTTP und andere von F5 initiierte TCP-/UDP-Zugriffe, einschliesslich `7027`, werden gesperrt. Andere direkte Quellen auf den Webports und IPv6-Webzugriffe sind gesperrt.

Die persistente Slapp-Regelung wird von `/opt/dwh/bin/apply-web-tls-access` über `dwh-web-tls-access.service` installiert (`DWH_F5_IN` filtert das F5-Quellnetz, `DWH_WEB_TLS` die Webportzugänge). Apache prüft zusätzlich die tatsächliche Socket-Quelle (`CONN_REMOTE_ADDR`); Forwarded-Header erteilen keine Zugriffsfreigabe.

### Qual (`migzm922`)

| Port / Protokoll | Listener | Verwendung |
| :--- | :--- | :--- |
| `2311` / HTTPS | `146.67.41.22` und `127.0.0.1` | Qual-Web-Apache; sieben Anwendungspfade. Apache lässt F5-Netz und Loopback zu. Klartext-HTTP wird mit `400` abgewiesen. |
| `2280` / HTTPS | `146.67.41.22` und `127.0.0.1` | Zentraler Apache; `isalive` und Java-Routen. F5-Netz und Loopback; Klartext-HTTP wird mit `400` abgewiesen. |
| `7027` / HTTP | `127.0.0.1` | Interner direkter Tomcat-Zugang. |
| `17027` / AJP | `127.0.0.1` | Apache→Tomcat mit Secret. |
| `37027` / Shutdown | `127.0.0.1` | Internes Tomcat-Shutdown-Signal. |
| `8443` | Kein Serverlistener | HTTPS über Arbeitsplatz-Tunnel zu `2311`/`2280` möglich. |

> **Hinweis:** Qual-Cookies sind `Secure`. Browseranmeldungen verwenden das HTTPS-Frontend am Qual-F5 oder einen HTTPS-SSH-Tunnel. Auf Apache sind nur TLS 1.2/1.3 aktiviert; direkte Nicht-F5-Quellen erhalten `403`. Die Slapp-Firewall-Unit ist auf `migzm922` nicht installiert.

### Aktive Bindungen (Webports)

| Server | Aktive Listener |
| :--- | :--- |
| **slapp053** | `127.0.0.1:2310`, `127.0.0.1:2280`, `146.67.40.52:2280`, `146.67.40.52:2510`, `146.67.40.52:2310`, `[::ffff:146.67.40.52]:7027`, `[::ffff:127.0.0.1]:17027`, `[::ffff:127.0.0.1]:37027`, `[::ffff:127.0.0.1]:7027` |
| **slapp072** | `127.0.0.1:2280`, `127.0.0.1:2310`, `146.67.40.57:2310`, `146.67.40.57:2510`, `146.67.40.57:2280`, `[::ffff:146.67.40.57]:7027`, `[::ffff:127.0.0.1]:17027`, `[::ffff:127.0.0.1]:7027`, `[::ffff:127.0.0.1]:37027` |
| **migzm922** | `146.67.41.22:2280`, `127.0.0.1:2311`, `127.0.0.1:2280`, `146.67.41.22:2311`, `[::ffff:127.0.0.1]:17027`, `[::ffff:127.0.0.1]:37027`, `[::ffff:127.0.0.1]:7027` |

---

## 6. SSH und lokale Tests

### Zwei Testwege

```text
                [Browser oder curl auf dem Arbeitsplatz]
                           │
         ┌─────────────────┴─────────────────┐
         ▼ (Öffentliche HTTPS-Adresse)       ▼ (HTTPS an localhost mit SSH-Tunnel)
[Produktion: webdwh:443 / wsdwh:8080]   [slapp053: localhost:8443 -> 127.0.0.1:2310]
[Qual:       webdwhq:443 / wsdwhq:8080] [slapp072: localhost:8444 -> 127.0.0.1:2310]
         │                              [migzm922: localhost:2312 -> 127.0.0.1:2311]
         ▼                                   │
[F5 -> HTTPS zum ausgewählten Backend]       ▼
         │                              [SSH-Verbindung transportiert HTTPS]
         ▼                                   │
[Anwendung auf dem Server] ◀─────────────────┘
```

Die Tunnel auf dem Arbeitsplatz in getrennten Terminals öffnen (`admindwh`). Vor einem Wechsel den bisherigen Tunnel mit `Ctrl+C` beenden.

### SSH-Tunnel-Befehle (Arbeitsplatz)

**Produktion: `slapp053` und `slapp072`**

```bash
# Tunnel zu slapp053 (CUNB unter https://localhost:8443/cunb/)
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:8443:127.0.0.1:2310 \
  -L 127.0.0.1:8445:127.0.0.1:2280 \
  -L 127.0.0.1:7027:127.0.0.1:7027 \
  admindwh@slapp053.dc.migros.ch

# Tunnel zu slapp072 über slapp053 (CUNB unter https://localhost:8444/cunb/)
ssh -J admindwh@slapp053.dc.migros.ch \
  -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:8444:127.0.0.1:2310 \
  -L 127.0.0.1:8446:127.0.0.1:2280 \
  -L 127.0.0.1:7028:127.0.0.1:7027 \
  admindwh@slapp072.dc.migros.ch
```

**Qual: `migzm922` (direkt & erweitert)**

```bash
# Einfacher direkter Tunnel (CUNB unter https://localhost:2312/cunb/)
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:2312:127.0.0.1:2311 \
  admindwh@migzm922.migros.ch

# Erweiterter direkter Tunnel (Web, zentraler Apache und Tomcat)
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:2312:127.0.0.1:2311 \
  -L 127.0.0.1:2282:127.0.0.1:2280 \
  -L 127.0.0.1:7029:127.0.0.1:7027 \
  admindwh@migzm922.migros.ch

# Alternativer Tunnel über slapp053 als SSH-Zwischenserver
ssh -J admindwh@slapp053.dc.migros.ch \
  -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:2312:127.0.0.1:2311 \
  -L 127.0.0.1:2282:127.0.0.1:2280 \
  -L 127.0.0.1:7029:127.0.0.1:7027 \
  admindwh@migzm922.migros.ch
```

| Qual: Port am Arbeitsplatz | Ziel auf `migzm922` | Verwendung |
| :--- | :--- | :--- |
| `2312` | `127.0.0.1:2311` / HTTPS | Qual-Webanwendungen, z. B. CUNB; in allen Qual-Tunnelvarianten enthalten. |
| `2282` | `127.0.0.1:2280` / HTTPS | Zentraler Apache / `isalive` / Tlog; erweiterter Tunnel erforderlich. |
| `7029` | `127.0.0.1:7027` / HTTP | Interne Tomcat-Diagnose; erweiterter Tunnel erforderlich. |

### URL-Matrix über Arbeitsplatz-Tunnel

| Anwendung / Diagnoseweg | slapp053 | slapp072 | migzm922 |
| :--- | :--- | :--- | :--- |
| **isalive** | `https://localhost:8443/isalive` | `https://localhost:8444/isalive` | `https://localhost:2312/isalive` |
| **CUNB** | `https://localhost:8443/cunb/` | `https://localhost:8444/cunb/` | `https://localhost:2312/cunb/` |
| **NAB** | `https://localhost:8443/nab/` | `https://localhost:8444/nab/` | `https://localhost:2312/nabq/` |
| **ZMV** | `https://localhost:8443/zmv/` | `https://localhost:8444/zmv/` | `https://localhost:2312/zmvq/` |
| **COM / getData** | `https://localhost:8443/com/ws/getData.php` | `https://localhost:8444/com/ws/getData.php` | `https://localhost:2312/web/ws/getData.php` |
| **KUF** | `https://localhost:8443/KUF/` | `https://localhost:8444/KUF/` | `https://localhost:2312/KUF-EDU/` |
| **Tlog** | `https://localhost:8443/ws-tlog-v4/getKundenBon` | `https://localhost:8444/ws-tlog-v4/getKundenBon` | `https://localhost:2312/wsq-tlog-v4/getKundenBon` |
| **Zentraler Apache / isalive** | `https://localhost:8445/isalive/` | `https://localhost:8446/isalive/` | `https://localhost:2282/isalive/` |
| **Zentraler Apache / Tlog** | `https://localhost:8445/ws-tlog-v4/getKundenBon` | `https://localhost:8446/ws-tlog-v4/getKundenBon` | `https://localhost:2282/wsq-tlog-v4/getKundenBon` |
| **Tomcat / KUF** | `https://localhost:7027/KUF/login.jsf` | `https://localhost:7028/KUF/login.jsf` | `http://localhost:7029/KUF-EDU/login.jsf` |
| **Tomcat / Tlog** | `https://localhost:7027/ws-tlog-v4/getKundenBon` | `https://localhost:7028/ws-tlog-v4/getKundenBon` | `http://localhost:7029/wsq-tlog-v4/getKundenBon` |

### Testablauf und Healthcheck-Befehle

**Tlogprod-Weiterleitung testen (`slapp053` / `slapp072`):**

* `https://localhost:8443/tlogprod/` (`slapp053`) bzw. `https://localhost:8444/tlogprod/` (`slapp072`) → HTTP `302` zum öffentlichen `getKundenBon`-Endpunkt; `GET`-Parameter unverändert.
* `https://webdwh.migros.net/tlogprod/` → HTTP `302`; öffentlich am 17.11.2026 mit TLS-Prüfung bestätigt.
* *Hinweis:* Port `2510` ist nur an die Server-IP gebunden und nur für das F5-Netz freigegeben; ein SSH-Tunnel auf `127.0.0.1:2510` funktioniert nicht. Lokale Tests verwenden HTTPS `2310`.

```bash
# Tlogprod-Weiterleitung direkt auf einem Slapp prüfen
curl --silent --show-error --head \
  --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem \
  -H "Host: artsweb.migros.net" \
  [https://127.0.0.1:2310/tlogprod/](https://127.0.0.1:2310/tlogprod/)

# Produktion: HTTPS-Healthchecks über die Arbeitsplatz-Tunnel
curl --fail --silent --show-error \
  --cacert F5_Backend_Zertifikate_2026-11-04_142741/slapp053-f5-backend-cert.pem \
  --output /dev/null --write-out "HTTP %{http_code}\n" \
  https://localhost:8443/isalive

curl --fail --silent --show-error \
  --cacert F5_Backend_Zertifikate_2026-11-04_142741/slapp072-f5-backend-cert.pem \
  --output /dev/null --write-out "HTTP %{http_code}\n" \
  https://localhost:8444/isalive

# Qual: HTTPS-Healthchecks auf dem Arbeitsplatz mit erweitertem Tunnel
curl --fail --silent --show-error \
  --cacert migzm922_F5_Backend_Zertifikat/cert.pem \
  https://localhost:2312/isalive

curl --fail --silent --show-error \
  --cacert migzm922_F5_Backend_Zertifikat/cert.pem \
  https://localhost:2282/isalive/

# Produktion und Qual: öffentliche F5-Healthchecks
curl --fail --silent --show-error --output /dev/null \
  --write-out "HTTP %{http_code}\n" [https://webdwh.migros.net/isalive](https://webdwh.migros.net/isalive)

curl --fail --silent --show-error --output /dev/null \
  --write-out "HTTP %{http_code}\n" [https://webdwhq.migros.net/isalive](https://webdwhq.migros.net/isalive)

# Direkt auf einem Slapp-Server (per SSH)
curl --fail --silent --show-error --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem [https://127.0.0.1:2310/isalive](https://127.0.0.1:2310/isalive)

# Direkt auf migzm922 (per SSH)
curl --fail --silent --show-error --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem [https://127.0.0.1:2311/isalive](https://127.0.0.1:2311/isalive)
curl --fail --silent --show-error --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem [https://127.0.0.1:2280/isalive/](https://127.0.0.1:2280/isalive/)
```

**Vorgehen beim Testen:**

1. Umgebung und Anwendung auswählen; für gezielten Servertest Tunnel starten und Terminal offen lassen.
2. Öffentliche Zertifikatskopie des gewählten Servers als Vertrauensanker verwenden (siehe [Abschnitt 14](#14-zertifikate-und-vertrauensanker)).
3. Healthcheck aufrufen (`HTTP 200` prüfen), anschliessend Anwendung mit passender URL öffnen.
4. Login mit freigegebenem Konto prüfen (CUNB: PIN-Mail + Anmeldung; NAB/ZMV: Anmeldung + Berechtigung; KUF: Login + Erfassungsfall).
5. Ergebnis dokumentieren (Umgebung, Server, URL, Uhrzeit, Status) und Tunnel mit `Ctrl+C` beenden.

**Erwartete Testantworten:**

| Test | Produktion | Qual | Erwartete Antwort / Bedeutung |
| :--- | :--- | :--- | :--- |
| **Healthcheck** | `/isalive`, zentral auch `/isalive/` | `/isalive`, zentral auch `/isalive/` | HTTP `200`; Apache und der geprüfte Zugriffsweg sind erreichbar. |
| **CUNB / NAB / ZMV** | `/cunb/`; `/nab/`; `/zmv/` | `/cunb/`; `/nabq/`; `/zmvq/` | HTTP `200` mit Einstieg oder Login. |
| **KUF** | `/KUF/` | `/KUF-EDU/` | Index und Browserweiterleitungen führen zur Loginseite. |
| **Tlog ohne Parameter** | `/ws-tlog-v4/getKundenBon` | `/wsq-tlog-v4/getKundenBon` | HTTP `400` mit fehlenden Pflichtparametern ist die erwartete Validierungsantwort. |
| **Tlog mit Testfall** | `user`, `password`, `date`, `storeid`, `term`, `trxnum` | Dieselben Parameter; Qual-Bonbackend noch abzunehmen | Produktion: HTTP `200` mit Boninhalt. |
| **getData / KundenFrequenz** | `sId`, `table=KundenFrequenz`, `sharedPassword` | Qual-Schema und Zugang noch zuzuordnen | Produktion: XML `responseCode 0 / OK`. |

**Schnell-Diagnose bei Testfehlern:**

| Beobachtung beim Test | Prüfung |
| :--- | :--- |
| `Connection refused` / keine Verbindung | Tunnel läuft, Arbeitsplatzport ist frei und Browserport passt zum `-L`-Befehl (Produktion: `2310`, Qual: `2311`). |
| HTTP `400` auf einem HTTPS-Port | URL beginnt mit `https://`. Bei Tlog zusätzlich prüfen, ob Pflichtparameter fehlen. |
| HTTP `403` | Gewählten Server, aktive Apache-Route und Zugriffsregeln prüfen. |
| Loginseite erreichbar, Anmeldung scheitert | Konto, Passwort und anwendungsspezifische Berechtigung prüfen; bei NAB `NAB_AUTH`-Logs verwenden. |
| HTTP `502`/`503` oder DB-Fehlermeldung | Backendkonfiguration, Dienstzustände und Anwendungslogs prüfen. |

---

## 7. Verzeichnisse, Symlinks und Rechte

### Verzeichnisstruktur

| Pfad | Bedeutung |
| :--- | :--- |
| `/opt/dwhweb/htdocs/` | Gemeinsamer Webroot: `isalive`, `crm/cunb`, `crm/nab`, `crm/zmv`, `com/ws`. |
| `/opt/dwh/software/apache/` | Zentraler Apache und Webinstanz unter `web/prod` bzw. `web/qual`. |
| `/opt/dwh/software/php-fpm/web/{prod \| qual}/` | Eigene FPM-Konfiguration, Diagnosepool und Laufzeitpfade. |
| `/opt/dwh/software/m10_apache-tomcat-7.0.27` | Tomcat-Instanzbasis mit `conf`, `lib`, `webapps`, `temp`, `work` und `logs`. |
| `/opt/dwh/etc/{cunb,nab,zmv,com,tlog,kuf}/` | Private Anwendungskonfiguration und Vertrauensanker. |
| `/opt/dwh/var/{cunb,nab,zmv,com}/` | Hostlokale Sockets, Sessions, temporäre Daten, Logs und Exporte. |
| `/opt/dwh/log/` | Apache-, PHP-FPM- und Tomcat-Logs. |
| `/opt/dwh/bin/` | Start-/Testwrapper und Administrationswerkzeuge. |

### Symlinks

**Gemeinsame Symlinks (`slapp053`, `slapp072`, `migzm922`):**

| Symlink | Ziel |
| :--- | :--- |
| `/opt/dwh/software/apache-tomcat-7.0.27` | `/opt/dwh/software/m10_apache-tomcat-7.0.27` |
| `/opt/dwh/software/apache/log` | `/opt/dwh/log/apache` |
| `/opt/dwh/software/m10_apache-tomcat-7.0.27/conf/catalina.properties` | `/etc/tomcat/catalina.properties` |
| `/opt/dwh/software/m10_apache-tomcat-7.0.27/conf/web.xml` | `/etc/tomcat/web.xml` |
| `/opt/dwh/software/m10_apache-tomcat-7.0.27/logs` | `/opt/dwh/log/apache-tomcat-7.0.27` |
| `/usr/share/tomcat/lib` | `../java/tomcat` |

**Umgebungsspezifische Symlinks:**

| Umgebung | Zusätzlicher Symlink | Ziel |
| :--- | :--- | :--- |
| **Produktion: beide Slapps** | `/opt/dwh/software/apache/www/htdocs` | `/opt/dwhweb/htdocs` |
| **Produktion: beide Slapps** | `/opt/dwh/software/apache/web/prod/www/htdocs` | `/opt/dwhweb/htdocs` |
| **Produktion: beide Slapps** | `/opt/dwh/software/apache/web/prod/log` | `/opt/dwh/log/apache/web/prod` |
| **Qual: migzm922** | `/opt/dwh/software/apache/web/qual/log` | `/opt/dwh/log/apache/web/qual` |

### Berechtigungen und Schutzmechanismen

Alle privaten Konfigurationsdateien (`/opt/dwh/etc/{cunb,nab,zmv,com}/config.json`, KUF JNDI-Datei, TLS-Privatschlüssel, AJP-Secrets) gehören **`admindwh:mdd`** mit Modus **`0600`**.

* **Dienstschutz:** Apache-, PHP-FPM- und Tomcat-Dienste laufen mit `ProtectSystem=strict`; Konfigurationspfade sind innerhalb der Dienstprozesse schreibgeschützt.
* **Admin-Zugriff:** `admindwh` kann Konfigurationen aus seiner SSH-Sitzung bearbeiten und atomar ersetzen. Keine pauschale rekursive Eigentümeränderung unter `/opt/dwh` oder `/etc` durchführen!
* **Root-Verwaltung:** Installierte systemd-Units, Firewallregeln (`apply-web-tls-access`), Herstellerdateien unter `/etc/tomcat` und der noch root-eigene NAB-PHP-Code bleiben root-verwaltet (Änderungen erfordern `sudo`).

---

## 8. Dienste und Autostart

### Systemd-Units

| Systemd-Unit | slapp053 | slapp072 | migzm922 |
| :--- | :--- | :--- | :--- |
| `dwh-apache-central.service` | `active / running / enabled` | `active / running / enabled` | `active / running / enabled` |
| `dwh-apache-web.service` | `active / running / enabled` | `active / running / enabled` | `active / running / enabled` |
| `dwh-php-fpm-web.service` | `active / running / enabled` | `active / running / enabled` | `active / running / enabled` |
| `dwh-tomcat-main.service` | `active / running / enabled` | `active / running / enabled` | `active / running / enabled` |
| `dwh-web-tls-access.service` | `active / exited / enabled` | `active / exited / enabled` | Nicht installiert |
| `postfix.service` | `active / running / enabled` | `active / running / enabled` | `active / running / enabled` |
| `apache2.service` | `inactive / dead / disabled` | `inactive / dead / disabled` | `inactive / dead / disabled` |
| `tomcat.service` | `inactive / dead / disabled` | `inactive / dead / disabled` | `inactive / dead / disabled` |
| `php-fpm.service` | `inactive / dead / disabled` | `inactive / dead / disabled` | `inactive / dead / disabled` |

### Aktive DWH-Drop-in-Pfade (`/etc/systemd/system/`)

* **slapp053 & slapp072:**
  * `dwh-apache-central.service.d/f5-apache-2280.conf`
  * `dwh-apache-central.service.d/web-tls-access.conf`
  * `dwh-apache-web.service.d/web-tls-access.conf`
  * `dwh-php-fpm-web.service.d/com.conf`
  * `dwh-php-fpm-web.service.d/nab-zmv.conf`
  * `dwh-tomcat-main.service.d/tlog-t02-test.conf`
  * `dwh-tomcat-main.service.d/web-tls-access.conf`
  * `dwh-tomcat-main.service.d/kuf-local.conf`
* **migzm922:**
  * `dwh-php-fpm-web.service.d/com.conf`
  * `dwh-php-fpm-web.service.d/nab-zmv.conf`
  * `dwh-tomcat-main.service.d/qual.conf`

*Hinweis zu `sudo`:* Am 17.11.2026 wurden auf beiden Slapps volle `sudo`-Rechte ohne Passwort bestätigt. Bei der Analyse am 07.12.2026 wurde `sudo -n` auf `slapp053` mit einer Passwortanforderung abgewiesen. Auf `migzm922` besitzt `admindwh` volle `sudo`-Rechte ohne Passwort.

### Services gezielt neu starten

Vor einem Neustart immer zuerst den Konfigurationstest als `admindwh` ausführen (`/opt/dwh/bin/tomcat-main test`, `/opt/dwh/bin/apache-central test` oder `/opt/dwh/bin/apache-web test`). In Produktion die Slapps nacheinander behandeln und den F5-Poolmember zuvor abstimmen.

```bash
# Tomcat: KUF und Tlog (in Qual: KUF-EDU und wsq-tlog-v4) -> beendet aktive Sitzungen!
sudo -n systemctl restart dwh-tomcat-main.service

# Zentraler Apache: Wsdwh-Einstieg auf HTTPS 2280, inklusive KUF/Tlog
sudo -n systemctl restart dwh-apache-central.service

# Web-Apache: Webdwh-Einstieg auf HTTPS 2310 (Produktion) / 2311 (Qual)
sudo -n systemctl restart dwh-apache-web.service

# Nachher: Status aller drei Dienste anzeigen
systemctl --no-pager --full status dwh-tomcat-main.service dwh-apache-central.service dwh-apache-web.service

# Bei Fehlern: Journal der letzten zehn Minuten prüfen
journalctl --no-pager -u dwh-tomcat-main.service -u dwh-apache-central.service -u dwh-apache-web.service --since "10 minutes ago"
```

---

## 9. Massgebliche Konfigurationen

### System- & Dienstkonfigurationen

| Komponente / Wrapper | Produktion (`slapp053` / `slapp072`) | Qual (`migzm922`) |
| :--- | :--- | :--- |
| **Apache zentral** (`apache-central`) | `/opt/dwh/software/apache/conf/httpd.conf`<br>`/opt/dwh/software/apache/conf/extra/httpd-vhosts.conf` | `/opt/dwh/software/apache/conf/httpd.conf`<br>`/opt/dwh/software/apache/conf/extra/httpd-vhosts.conf` |
| **Apache Web** (`apache-web`) | `/opt/dwh/software/apache/web/prod/conf/httpd.conf`<br>`.../extra/{httpd-vhosts,applications,arts,nab-zmv,com,tlog,local-https}.conf` | `/opt/dwh/software/apache/web/qual/conf/httpd.conf`<br>`.../extra/{httpd-vhosts,nab-zmv,com,tlog,local-https}.conf` |
| **PHP-FPM** (`php-fpm-web`) | `/opt/dwh/software/php-fpm/web/prod/conf/php-fpm.conf`<br>`.../conf/php.ini`<br>`.../conf/php-fpm.d/{web,cunb,nab,zmv,com}.conf` | `/opt/dwh/software/php-fpm/web/qual/conf/php-fpm.conf`<br>`.../conf/php.ini`<br>`.../conf/php-fpm.d/{web,cunb,nab,zmv,com}.conf` |
| **Tomcat** (`tomcat-main`) | `/opt/dwh/software/m10_apache-tomcat-7.0.27/conf/server.xml`<br>`.../conf/context.xml`<br>`.../conf/logging.properties`<br>`.../conf/Catalina/localhost/{ROOT,KUF}.xml` | `/opt/dwh/software/m10_apache-tomcat-7.0.27/conf/server.xml`<br>`.../conf/context.xml`<br>`.../conf/logging.properties`<br>`.../conf/Catalina/localhost/{ROOT,KUF-EDU}.xml` |
| **Tlog-JVM-Einstellungen** | `/etc/systemd/system/dwh-tomcat-main.service.d/tlog-t02-test.conf` | `/etc/systemd/system/dwh-tomcat-main.service.d/qual.conf` |
| **Webzugriffsregeln** | `/opt/dwh/bin/apply-web-tls-access`<br>`/etc/systemd/system/dwh-web-tls-access.service`<br>`.../dwh-apache-central.service.d/f5-apache-2280.conf` | Apache-Quellfreigabe in Qual-VHost-Konfiguration |
| **PHP AppArmor** | `/etc/apparmor.d/php-fpm`<br>`/etc/apparmor.d/local/php-fpm` | `/etc/apparmor.d/php-fpm`<br>`/etc/apparmor.d/local/php-fpm` |

### Private Anwendungskonfigurationen

| Anwendung | Private Datei / Ort | Relevante Schlüsselnamen |
| :--- | :--- | :--- |
| **CUNB** | `/opt/dwh/etc/cunb/config.json` | `login_username`/`login_password_hash`; `app_key`; `db_username`/`db_password`; `mail_from`; `smtp_username`/`smtp_password`; Freigabeflags |
| **NAB / ZMV** | `/opt/dwh/etc/{nab,zmv}/config.json` | `database.tdDsn`/`tdLogin`/`tdPassword`/`db`/`instanz`; `ldap.url`/`ca_file`/`bind_dn`/`bind_password`/`group_dn`; `api.available` bzw. `database_writes_enabled` |
| **getData** | `/opt/dwh/etc/com/config.json` | `database.odbc_dsn`/`odbc_login`/`odbc_password`/`proddb`/`viewdb`; `clients.<sId>` / Shared Secret |
| **ODBC** | `/opt/dwh/etc/{cunb,nab,zmv,com}/{odbc.ini,odbcinst.ini}` | `DSN`, `DBCName`, `CharacterSet` und `Driver` |
| **KUF** | JNDI-Kontext `KUF.xml` bzw. `KUF-EDU.xml` | `jdbc/MySQL`; JDBC-`url`, `username`, `password`; `VERIFY_IDENTITY` |
| **Tlog** | `/opt/dwh/etc/tlog/` und Tomcat-Drop-in | `tlog.backend.endpoint`, Truststore und XML-Verarbeitung; WS-Credentials kommen mit dem Aufruf |
| **AJP / Shutdown** | `/opt/dwh/etc/web-services/ajp-secrets.env`<br>`/opt/dwh/etc/tlog/apache-ajp.conf` | Private interne Secrets; niemals als Konfigurationsauszug weitergeben |

---

## 10. PHP-FPM und Anwendungseinstellungen

### FPM-Pools & Sockets

Alle inventarisierten Pools verwenden `pm=ondemand`, `pm.max_children=2` und Unix-Sockets mit Modus `0600`.

| FPM-Pool | Socket (Produktion: `slapp053` / `slapp072`) | Socket (Qual: `migzm922`) | Timeout / Memory / `open_basedir` |
| :--- | :--- | :--- | :--- |
| `web.conf` | `/opt/dwh/software/php-fpm/web/prod/run/php-fpm.sock` | `/opt/dwh/software/php-fpm/web/qual/run/php-fpm.sock` | `45s` · `.../probe:.../sessions:.../tmp` |
| `cunb.conf` | `/opt/dwh/var/cunb/run/cunb.sock` | `/opt/dwh/var/cunb/run/cunb.sock` | `45s` · `.../dependencies/C05-20261016:/opt/dwhweb/htdocs/crm/cunb:/opt/dwh/etc/cunb:/opt/dwh/var/cunb` |
| `nab.conf` | `/opt/dwh/var/nab/run/nab.sock` | `/opt/dwh/var/nab/run/nab.sock` | `90s` · `256M` · `.../crm/nab:/opt/dwh/var/nab:/opt/dwh/etc/nab:/opt/teradata/client/20.00` |
| `zmv.conf` | `/opt/dwh/var/zmv/run/zmv.sock` | `/opt/dwh/var/zmv/run/zmv.sock` | `90s` · `512M` · `.../crm/zmv:/opt/dwh/var/zmv:/opt/dwh/etc/zmv:.../Z01-20261019/vendor:/opt/teradata/client/20.00` |
| `com.conf` | `/opt/dwh/var/com/run/com.sock` | `/opt/dwh/var/com/run/com.sock` | `90s` · `256M` · `.../com/ws:/opt/dwh/etc/com:/opt/dwh/var/com:/opt/teradata/client/20.00` |

### Globale `php.ini`-Einstellungen (identisch auf allen drei Servern)

* `allow_url_fopen = Off` / `allow_url_include = Off`
* `disable_functions = exec,passthru,shell_exec,system,proc_open,popen,mail`
* `display_errors = Off` / `expose_php = Off` / `log_errors = On`
* `max_execution_time = 30` / `memory_limit = 128M` / `opcache.enable = 0`
* `session.cookie_httponly = 1` / `session.cookie_samesite = Lax` / `session.cookie_secure = 1`

### Anwendungsspezifische Einstellungen (`config.json`)

**CUNB:**

| Einstellung | Produktion (`slapp053` / `slapp072`) | Qual (`migzm922`) |
| :--- | :--- | :--- |
| `data_dir` | `/opt/dwh/var/cunb/outbox` | `/opt/dwh/var/cunb/outbox` |
| `database_writes_enabled` | aktiv | aktiv |
| `db_username` | `crmmgb_loader` | `crmx5_loader` |
| `mail_enabled` | aktiv | aktiv |
| `mail_from` | `support.cccrm@mgb.ch` | `support.cccrm@mgb.ch` |
| `odbc_dsn` | `dbp` | `dbp` |
| `receipts_table` | `crmmgb_proddb.CumulusNotbeleg` | `crmx5_proddb.CumulusNotbeleg` |
| `sftp_enabled` | inaktiv | inaktiv |
| `state_db` | `/opt/dwh/var/cunb/state/state.sqlite` | `/opt/dwh/var/cunb/state/state.sqlite` |
| `stores_table` | `crmmgb_tdstviews.ProfitKSTCRM` | `crmx5_tdstviews.ProfitKSTCRM` |

**NAB:**

| Einstellung | Produktion (`slapp053` / `slapp072`) | Qual (`migzm922`) |
| :--- | :--- | :--- |
| `api.available` | inaktiv | inaktiv |
| `database.db` | `CRMmgb_CUMViews` | `CRMx6_ProdDB` |
| `database.instanz` | `mgb` | `x6` |
| `database.instanzList` | `{"x5": "TEST x5", "x6": "TEST x6", "mgb": ""}` | `{"x6": "CRMx6_ProdDB"}` |
| `database.tdDsn` | `dbp` | `dbp` |
| `database.tdLogin` | `CRMmgb_admin` | `crmx6_admin` |
| `ldap.ca_file` | `/opt/dwh/etc/nab/ca-bundle.pem` | `/opt/dwh/etc/nab/ca-bundle.pem` |
| `ldap.url` | `ldaps://dc.corp.ads.migros.ch:636` | `ldaps://dc.corp.ads.migros.ch:636` |

**ZMV:**

| Einstellung | Produktion (`slapp053` / `slapp072`) | Qual (`migzm922`) |
| :--- | :--- | :--- |
| `database.db` | `CRMmgb_ProdDB` | `CRMx6_ProdDB` |
| `database.instanz` | `mgb` | `x6` |
| `database.instanzList` | `{"x6": "TEST ", "mgb": ""}` | `{"x6": "CRMx6_ProdDB"}` |
| `database.tdDsn` | `dbp` | `dbp` |
| `database.tdLogin` | `crmmgb_admin` | `crmx6_admin` |
| `database_writes_enabled` | aktiv | aktiv |
| `ldap.ca_file` | `/opt/dwh/etc/zmv/ca-bundle.pem` | `/opt/dwh/etc/zmv/ca-bundle.pem` |
| `ldap.url` | `ldaps://dc.corp.ads.migros.ch:636` | `ldaps://dc.corp.ads.migros.ch:636` |

**COM (`getData`):**

| Einstellung | Produktion (`slapp053` / `slapp072`) | Qual (`migzm922`) |
| :--- | :--- | :--- |
| `database.odbc_dsn` | `dbp` | `QUAL_UNCONFIGURED` |
| `database.odbc_login` | `TBIMGB_ADMINDWH` | *(leer)* |
| `database.proddb` | `TBImgb_ProdDB` | *(leer)* |
| `database.viewdb` | `CRMx5_ProdDB` | *(leer)* |

---

## 11. Datenbanken, LDAP und Tlog-Backend

### Backend-Verbindungen

| Verbindung | Produktion (`slapp053` / `slapp072`) | Qual (`migzm922`) |
| :--- | :--- | :--- |
| **Teradata: DSN / Host** | `dbp` / `teradata.dc.migros.ch` | `dbp` / `tdunity.dc.migros.ch` |
| **CUNB** | `crmmgb_proddb.CumulusNotbeleg`<br>Filialen: `crmmgb_tdstviews.ProfitKSTCRM`<br>Konto: `crmmgb_loader` | `crmx5_proddb.CumulusNotbeleg`<br>Filialen: `crmx5_tdstviews.ProfitKSTCRM`<br>Konto: `crmx5_loader` |
| **NAB** | `CRMmgb_CUMViews` · Instanz: `mgb` · Konto: `CRMmgb_admin` | `CRMx6_ProdDB` · Instanz: `x6` · Konto: `crmx6_admin` |
| **ZMV** | `CRMmgb_ProdDB` · Instanz: `mgb` · Konto: `crmmgb_admin`<br>CUMViews: `CRMmgb_CUMViews` | `CRMx6_ProdDB` · Instanz: `x6` · Konto: `crmx6_admin`<br>CUMViews: `CRMx6_CUMViews` |
| **getData** | `TBImgb_ProdDB`, `CRMx5_ProdDB` · Konto: `TBIMGB_ADMINDWH` | Qual-Zuordnung offen; keine DB-Credentials aktiviert |
| **KUF / MySQL** | `migzm87d.migros.ch:3306`<br>DB: `kundenumsatz` · Konto: `kufprod_loader`<br>`sslMode=VERIFY_IDENTITY` | `migzm88d.migros.ch:3306`<br>DB: `kundenumsatzedu` · Konto: `kufedu_loader`<br>`sslMode=VERIFY_IDENTITY` |
| **NAB/ZMV LDAP** | `ldaps://dc.corp.ads.migros.ch:636` | `ldaps://dc.corp.ads.migros.ch:636` |
| **Tlog / SOAP** | `https://migzm772.dc.migros.ch:8443/DocumentService2009` | `https://migzm773.dc.migros.ch:8443/DocumentService2009`<br>HTTPS-Anbindung und Java-Vertrauensanker aktiv |

> **Hinweis:** Qual-`getData` hat DSN `QUAL_UNCONFIGURED`, leere Schemazuordnungen und keine aktivierten Datenbank-Credentials. Qual-Tlog verwendet `tlog.backend.endpoint` mit HTTPS zu `migzm773:8443` und einem eigenen Java-Truststore. HTTP-Backend-Adressen und unverschlüsselte `getKundenBon`-Aufrufe werden abgewiesen.

### Details zu Tlog & Qual-Bonbackend (`migzm773`)

* **Tlog-Parameter:** Akzeptiert `GET` oder `POST` (`application/x-www-form-urlencoded`) mit Pflichtfeldern `user`, `password`, `date` (`yyyy-MM-dd` → wird zu `dd.MM.yyyy`), `storeid` (wird auf 7 Ziffern ergänzt), `term` und `trxnum`.
* **Produktives Tlog:** Zertifikatsgeprüftes HTTPS zu `migzm772`; Truststore unter `/opt/dwh/etc/tlog/tls/T05-20261023/truststore.p12`.
* **Qual-Bonbackend (`migzm773`):** Seit 02.12.2026 per HTTPS `8443` aktiv.

```text
[migzm922 · wsq-tlog-v4] ──(HTTPS 8443)──▶ [migzm773 · HAProxy] ──(HTTP 127.0.0.1:8680)──▶ [DocumentService2009]
```

| Qual-Bonbackend auf `migzm773` | Betriebsangabe |
| :--- | :--- |
| **Hostname / IP** | `migzm773.dc.migros.ch` / `164.14.222.173` |
| **SOAP-Endpoint / WSDL** | `https://migzm773.dc.migros.ch:8443/DocumentService2009` (`?wsdl`) |
| **Verarbeitung** | HAProxy beendet TLS; feste Weiterleitung an `127.0.0.1:8680` auf demselben Server |
| **Quell-IP-Freigabe** | `migzm922`: `146.67.41.22/32`; `migzm773` selbst: `164.14.222.173/32` und `127.0.0.1/32` |
| **Dienstwurzel** | `/home/dwh/artsdwh/.local/dwh-https-8443` (`conf/haproxy.cfg`, `supervisor.py`, `manifest.json`) |
| **Dateisystemidentität** | UUID `8eb08fa4-1057-4401-8559-6402c506e1f5` plus Inode und Eigentümer |
| **Betrieb / Autostart** | `artsdwh`; benutzereigener HAProxy 3.2.26; Cron `@reboot` und minütlicher Wiederanlauf |
| **Zertifikat / Fingerprint** | `tls/server.pem` (selbst signiert RSA3072, SAN `migzm773.dc.migros.ch`, gültig bis `02.12.2027`)<br>SHA256: `46:14:79:F5:AA:04:27:2F:B8:C4:9A:69:82:AE:53:41:75:04:0B:59:24:6F:57:86:91:20:29:08:11:36:E7:74` |
| **Log** | `log/runtime.log`, begrenzt und mit Rotation; keine Query-, Auth- oder Boninhalte |

**Qual-Tlog-Konfiguration auf `migzm922`:**

* **Runtime-Environment:** `/opt/dwh/etc/tlog/qual-backend.env` (`admindwh:mdd` / `0600`)
* **Systemd-Anbindung:** `/etc/systemd/system/dwh-tomcat-main.service.d/tlog-https.conf` (`root:root` / `0644`)
* **Java-Truststore:** `/opt/dwh/etc/tlog/tls/qual-migzm773-20261202/truststore.p12` (PKCS12, 124 Zertifikate inkl. `migzm773`)

```bash
# migzm773: Dienstverwaltung und technischer HTTPS-Test als artsdwh
/usr/bin/python3 -I /home/dwh/artsdwh/.local/dwh-https-8443/supervisor.py check
/usr/bin/python3 -I /home/dwh/artsdwh/.local/dwh-https-8443/supervisor.py stop    # unterbindet auch Cron
/usr/bin/python3 -I /home/dwh/artsdwh/.local/dwh-https-8443/supervisor.py resume  # gibt frei & startet

curl --noproxy "*" --cacert /home/dwh/artsdwh/.local/dwh-https-8443/tls/root-ca.pem \
  --fail --silent --show-error --output /dev/null --write-out "HTTP=%{http_code}\n" \
  "[https://migzm773.dc.migros.ch:8443/DocumentService2009?wsdl](https://migzm773.dc.migros.ch:8443/DocumentService2009?wsdl)"
```

> **Hinweis zu `migzm773`:** Vorübergehend genehmigte Ausnahme bis zum beantragten Sticky-Bit (`chmod +t /home/dwh`), da Elternpfad `0777` ist. Zertifikat rechtzeitig vor `02.12.2027` erneuern und Vertrauensanker auf `migzm922` aktualisieren.

---

## 12. KUF-Betrieb und Passwörter

* **Datenbanken:** Produktives KUF auf beiden Slapps verwendet `kundenumsatz` auf `migzm87d`. KUF-EDU auf `migzm922` verwendet `kundenumsatzedu` auf `migzm88d` (`sslMode=VERIFY_IDENTITY`).
* **Passwort-Hashing:** Argon2id (Version 19, 65536 KiB Speicher, 3 Durchläufe, Parallelität 1, 16 Byte Salt, 32 Byte Hash; Passwortlänge 16–128 UTF-16-Codeeinheiten).
* **Tomcat-JVM:** `-Xms64m`, `-Xmx256m`, `-XX:MaxMetaspaceSize=128m`, `Europe/Zurich`, `autoDeploy=false`, `deployOnStartup=true`.

```bash
# Passwort-Hash auf dem Server generieren (schreibt nicht in die DB)
/opt/dwh/bin/kuf-password-hash

# Bei direktem SSH-Aufruf interaktives Terminal anfordern
ssh -t admindwh@slapp053.dc.migros.ch /opt/dwh/bin/kuf-password-hash
```

```sql
-- Produktion: Benutzer-ID und Hash in kundenumsatz.benutzer (migzm87d) eintragen
UPDATE kundenumsatz.benutzer SET passwort = '<ARGON2ID-HASH>' WHERE userId = '<BENUTZER-ID>';

-- Qual verwendet stattdessen kundenumsatzedu.benutzer auf migzm88d.
```

> **Hinweis:** Auf `migzm922` ist `/opt/dwh/bin/kuf-password-golive` als gesondertes EDU-Konvertierungswerkzeug vorhanden. Es wurde nicht ausgeführt und darf nicht mit einer Produktionsumstellung verwechselt werden.

---

## 13. Mailversand

| Mailweg / Einstellung | slapp053 | slapp072 | migzm922 |
| :--- | :--- | :--- | :--- |
| **CUNB-PIN-Mail** | SMTP AUTH + obligatorisches STARTTLS / `587` | SMTP AUTH + obligatorisches STARTTLS / `587` | SMTP AUTH + obligatorisches STARTTLS / `587` |
| **CUNB-Relay / Absender** | `smtp.migros.net:587` / `support.cccrm@mgb.ch` | `smtp.migros.net:587` / `support.cccrm@mgb.ch` | `smtp.migros.net:587` / `support.cccrm@mgb.ch` |
| **CUNB-Credentials / CA** | `/opt/dwh/etc/cunb/config.json`<br>`/opt/dwh/etc/cunb/smtp-ca-bundle.pem` | `/opt/dwh/etc/cunb/config.json`<br>`/opt/dwh/etc/cunb/smtp-ca-bundle.pem` | `/opt/dwh/etc/cunb/config.json`<br>`/opt/dwh/etc/cunb/smtp-ca-bundle.pem` |
| **Postfix `relayhost`** | `smtp.migros.net:587` | `smtp.migros.net:587` | `mxswitch.mgb.ch` |
| **`smtp_tls_security_level`** | `verify` | `verify` | *(nicht gesetzt)* |
| **`smtp_sasl_auth_enable`** | `yes` | `yes` | `no` |
| **`smtp_sasl_password_maps`** | `lmdb:/etc/postfix/sasl_passwd` | `lmdb:/etc/postfix/dwh-cunb-sasl-passwd`, `lmdb:/etc/postfix/sasl_passwd` | *(nicht gesetzt)* |
| **`smtp_sender_dependent_authentication`** | `no` | `yes` | `no` |
| **`smtp_tls_CAfile`** | `/var/lib/ca-certificates/ca-bundle.pem` | `/var/lib/ca-certificates/ca-bundle.pem` | *(nicht gesetzt)* |
| **`smtp_tls_verify_cert_match`** | `nexthop` | `nexthop` | `hostname` |
| **`authorized_submit_users`** | `root` | `root` | `static:anyone` |

* **CUNB:** Sendet direkt über PHPMailer (durchläuft keine lokale Postfix-Queue).
* **System-Postfix:** Auf beiden Slapps kein TCP-SMTP-Listener; lokale `sendmail`-Einlieferung auf `root` beschränkt. Auf `migzm922` ist System-Postfix noch unauthentisiert über `mxswitch.mgb.ch` konfiguriert (Umstellung separat zu beauftragen).

---

## 14. Zertifikate und Vertrauensanker

| TLS-Strecke | Zertifikat / Vertrauensanker | Verwendung |
| :--- | :--- | :--- |
| **Client → Produktions-F5** | Öffentliches Serverzertifikat und CA-Kette in der F5-Verwaltung | `webdwh.migros.net:443`; `wsdwh.migros.net:8080` |
| **F5 → Apache** | `/opt/dwh/etc/web-services/tls/f5-backend/cert.pem`<br>Key: `/opt/dwh/etc/web-services/tls/f5-backend/key.pem` | Selbstsigniert je Host (`admindwh:mdd` / `0600`); Produktion HTTPS `2310`/`2280`/`2510`, Qual HTTPS `2311`/`2280`. |
| **Lokaler Slapp-Tomcat** | Dieselben hosteigenen PEM-Dateien wie Apache | HTTPS `7027` nur für lokale Diagnose. |
| **Tlog → `migzm772`** | `/opt/dwh/etc/tlog/tls/T05-20261023/{root.pem,intermediate.pem,server.pem,truststore.p12}` | Verifizierte HTTPS-Backendverbindung; Serverzertifikat gültig bis `22.10.2028`. |
| **KUF → MySQL** | Vertrauenswürdige Java-CA-Kette; JDBC `VERIFY_IDENTITY` | Produktiv `migzm87d`; Qual `migzm88d`. |
| **PHP → LDAP / SMTP** | `/opt/dwh/etc/{nab,zmv}/ca-bundle.pem`<br>`/opt/dwh/etc/cunb/smtp-ca-bundle.pem` | LDAPS bzw. STARTTLS mit Zertifikatsprüfung. |

### Details der Backend-Zertifikate (RSA 3072 / SHA256)

* **slapp053:** `CN=webdwh.migros.net`, gültig `04.11.2026` bis `04.11.2027`. SANs: `webdwh.migros.net`, `wsdwh.migros.net`, `slapp053.dc.migros.ch`, `localhost`, `146.67.40.52`, `127.0.0.1`.
* **slapp072:** `CN=webdwh.migros.net`, gültig `04.11.2026` bis `04.11.2027`. SANs: `webdwh.migros.net`, `wsdwh.migros.net`, `slapp072.dc.migros.ch`, `localhost`, `146.67.40.57`, `127.0.0.1`.
* **migzm922:** `CN=migzm922.migros.ch`, gültig `09.11.2026` bis `11.12.2027`. SANs: `migzm922.migros.ch`, `migzm922`, `webdwhq.migros.net`, `wsdwhq.migros.net`, `localhost`, `146.67.41.22`, `127.0.0.1`.

---

## 15. Logs, Diagnose und Administration

### Logrotation & Cronjobs (`slapp053` & `slapp072`)

Aktiviert seit 10.11.2026 (`Europe/Zurich`, `MAILTO=""`). Statusdateien unter `/opt/dwh/var/logreorganisation/*.json` (mit `operation.lock`).

| Cronzeit | Job / Umfang |
| :--- | :--- |
| `00:01` | `run_logrotate.py apache2`: zentraler Apache, Access-/Error-Log (30 Rotationen, gzip, `SIGUSR1`). |
| `00:03` | `run_logrotate.py tomcat7`: optionales `catalina.out` der Hauptinstanz (30 Rotationen, `copytruncate`). |
| `00:05` | `run_logrotate.py apache2_web`: Web-Apache `prod`, Access-/Error-Log. |
| `00:06` | `run_logrotate.py php_fpm`: FPM-Master/Diagnosepool und CUNB/NAB/ZMV/COM-Poollogs. |
| `04:10` | `/opt/dwh/software/itcumulus/itc/logfilesreorg_start.sh`: datierte Tomcat-Logs (> 2 Tage gzip, > 60 Tage löschen; JULI `maxDays=14`). |

```bash
# Als admindwh auf einem Slapp: aktive Jobs und letzten Status prüfen
crontab -l
cat /opt/dwh/var/logreorganisation/*.json

# Trockenlauf ohne Änderungen
/usr/bin/python3 /opt/dwh/software/logrotate/run_logrotate.py apache2 --dry-run
/opt/dwh/software/itcumulus/itc/logfilesreorg_start.sh --dry-run
```

### Wichtige Log- und Laufzeitpfade

| Bereich | Pfad / Befehl |
| :--- | :--- |
| **Zentraler Apache** | `/opt/dwh/log/apache/{access_log,error_log}` |
| **Web-Apache** | `/opt/dwh/log/apache/web/{prod \| qual}/{access_log,error_log}` |
| **FPM-Master / Diagnosepool** | `/opt/dwh/log/php-fpm/web/{prod \| qual}/{fpm-error.log,fpm-access.log,php-error.log}` |
| **Anwendungs-PHP/FPM** | `/opt/dwh/var/{cunb,nab,zmv,com}/log/{access.log,php-error.log}` |
| **Tomcat** | `/opt/dwh/log/apache-tomcat-7.0.27/{catalina.<Datum>.log,localhost_access_log.*}` |
| **Systemd / Postfix** | `journalctl -u dwh-<dienst>.service`; `journalctl -u postfix.service`; `postqueue -p` |
| **Sessions / Temp** | `/opt/dwh/var/{cunb,nab,zmv}/sessions`; `/opt/dwh/var/{cunb,nab,zmv,com}/tmp` |
| **CUNB-Zustand / Outbox** | `/opt/dwh/var/cunb/state/state.sqlite`; `/opt/dwh/var/cunb/outbox` |
| **ZMV-Exporte** | `/opt/dwh/var/zmv/exports` |

### NAB-Anmeldediagnose & AD-Zuordnung (`slapp053` & `slapp072`)

* **Differenzierte Events:** `NAB_AUTH` JSON in `/opt/dwh/var/nab/log/php-error.log` (verknüpfbar über HTTP-Header `X-NAB-Request-Id` = `request_id`). Enthält keine Passwörter oder Cookies.
* **Aktive Suchbereiche (`ldap.bases`):** `OU=MGB` und `OU=MSMAG` unter `OU=Users,OU=Accounts,OU=M-Workplace,DC=corp,DC=ADS,DC=Migros,DC=ch` (Suche über `mail`, direkte Mitgliedschaft in Gruppe `grpmra34S` erforderlich).

```bash
# NAB: Anmeldetest und Logzuordnung als admindwh
/usr/bin/python3 /opt/dwh/bin/nab-login-test
rg "NAB_AUTH " /opt/dwh/var/nab/log/php-error.log
rg -F "REQUEST_ID_AUS_DEM_RESPONSE_HEADER" /opt/dwh/var/nab/log/php-error.log
```

### Standard-Diagnose & Reload-Befehle

```bash
systemctl status dwh-apache-central dwh-apache-web dwh-php-fpm-web dwh-tomcat-main
ss -ltn

# Konfigurationstests als admindwh
/opt/dwh/bin/apache-central test
/opt/dwh/bin/apache-web test
/opt/dwh/bin/php-fpm-web test
/opt/dwh/bin/tomcat-main test

# Kontrolliertes Neuladen (nach erfolgreichem Test)
sudo systemctl reload dwh-apache-web
sudo systemctl kill --kill-who=main --signal=USR1 dwh-apache-central.service  # graceful reload (kein ExecReload)
sudo systemctl reload dwh-php-fpm-web

# Nur Slapps: persistente Zugriffsregeln lesend prüfen
sudo iptables -S DWH_F5_IN
sudo iptables -S DWH_WEB_TLS
```

### Troubleshooting-Matrix

| Symptom | Einordnung / nächster Schritt |
| :--- | :--- |
| **HTTP 403 Forbidden** | Socket-Quelle, Apache-VHost-/Route-/Methodenfreigabe und Zielport prüfen. |
| **Öffentlich HTTP 503** | F5-Node-/Poolstatus, HTTPS-Healthcheck `/isalive` und freigegebenen ICMP-Node-Monitor prüfen. |
| **HTTP 502** | Apache-Proxyfehler, lokales AJP und Tomcat sowie Tlog-Backend/TLS prüfen. |
| **Tlog HTTP 400 ohne Parameter** | Erwartete Parameterprüfung; `user`/`password`/`date`/`storeid`/`term`/`trxnum` korrekt und URL-kodiert übergeben. |
| **Tlog-Kontextstamm HTTP 404** | Keine Kontextstartseite (`/ws-tlog-v4/` bzw. `/wsq-tlog-v4/`). Healthcheck: `/isalive/`; Bonabruf über `getKundenBon`. |
| **getData 10000 / 10001 / 10002** | `10000`: Auth/Tageshash prüfen · `10001`: DB-Verbindung/DSN prüfen · `10002`: SQL-Fehler / PHP-App-Log prüfen. |
| **CUNB-PIN-Mail fehlt** | CUNB-Mailklasse, AUTH/STARTTLS, Send-As-Berechtigung und App-Log prüfen; keine lokale Postfix-Queue beteiligt. |
| **Qual-Login verliert Session** | HTTPS-Frontend oder HTTPS-Apache-Tunnel sowie `Secure`-Cookie-Verhalten prüfen. |
| **HTTP 400: plain HTTP to SSL-enabled server port** | Backend verwendet HTTPS; F5-Server-SSL-Profil und HTTPS-Monitore aktivieren. Klartext-HTTP bleibt gesperrt. |

---

## 16. Nachgewiesener Stand und Qual-Abschluss

### Geprüfte Produktions-Endpunkte (09./10.11.2026 & 17.11.2026)

* **HTTP 200:** `webdwh.migros.net/isalive`, `/zmv/`, `/nab/`, `/KUF/login.jsf`, `/cunb/`, `/com/ws/getData.php`, `/isalive/`, `wsdwh.migros.net:8080/isalive/`, `wsdwh.migros.net:8080/KUF/`
* **HTTP 302:** `wsdwh.migros.net:8080/ws-tlog-v4`, `webdwh.migros.net/ws-tlog-v4`, `webdwh.migros.net/tlogprod/`
* **HTTP 400:** `wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon`, `webdwh.migros.net/ws-tlog-v4/getKundenBon` (erwartet ohne Parameter)
* **HTTP 404:** `wsdwh.migros.net:8080/ws-tlog-v4/`, `webdwh.migros.net/ws-tlog-v4/` (kein Index vorhanden)
* **Fachlicher Stand Produktion:** KUF im regulären Status-0-Betrieb; CUNB-PIN und Buchung bestätigt; NAB/ZMV auf `slapp053` abgenommen, auf `slapp072` soweit i.O. (Sonderzeichen-Nachtest auf `slapp072` noch offen). ARTS-VHost `2510` eingerichtet (F5-Pool-Umstellung von `artsweb.migros.net` noch offen).

### Geprüfte Qual-Endpunkte (`migzm922`, 10.11.2026)

* **HTTP 200:** `wsdwhq.migros.net:8080/isalive/`, `webdwhq.migros.net/isalive/`
* **HTTP 302:** `wsdwhq.migros.net:8080/wsq-tlog-v4`, `webdwhq.migros.net/wsq-tlog-v4`
* **HTTP 400:** `wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon`, `webdwhq.migros.net/wsq-tlog-v4/getKundenBon`
* **HTTP 404:** `wsdwhq.migros.net:8080/wsq-tlog-v4/`, `webdwhq.migros.net/wsq-tlog-v4/`

### Offene Punkte für Qual-Abschluss (`migzm922`)

| Bereich | Konkreter Abschluss |
| :--- | :--- |
| **getData** | Qual-Schema, Konto und Credentials in `/opt/dwh/etc/com/config.json` festlegen; `KundenFrequenz` testen. |
| **Tlog** | HTTPS-Backend (`migzm773`), eigener Java-Truststore und HTTPS-Pflicht sind eingerichtet. Fachlichen Abruf eines echten Qual-Bons mit gültigen Zugangsdaten und Bondaten testen. |
| **Qual-F5 / HTTPS-Sessions** | Konkrete F5-Zertifikatsprüf- und HTTPS-Monitorprofile mit Administration bestätigen; neue Browseranmeldungen und Sessionverhalten testen. |
| **Fachliche Qual-Abnahme** | CUNB-PIN/Buchung, NAB/ZMV inklusive Sonderzeichen sowie KUF-EDU Login/Erfassung prüfen. |
| **Qual-Systemmail** | Bei gefordertem authentisiertem Systemmailversand Postfix separat auf SMTP AUTH + verpflichtendes STARTTLS umstellen. |

---

## 17. Sicherungen und Dokumentationsablage

| Ort | Inhalt |
| :--- | :--- |
| `slapp053:/opt/dwh/originalquellen/` | Original-Anwendungssourcen für Vergleich/Diff; ausserhalb des Webroots. |
| `migzm922:/opt/dwh/data/backup_migzm920/nicht_migriert_20261102T135217Z` | Archiv der nicht migrierten `migzm920`-Webservices mit Manifest, Metadaten und Readme. |
| `migzm922:/opt/dwh/data/backup_migzm922/migrierte_ws_20261106T165640` | Sicherung des früheren Qual-Bestands der sieben Anwendungsgruppen. |
| `migzm922:/opt/dwh/data/backup_migzm922/restbestaende_20261106` | Zusätzlich gesicherte frühere Serverbestände mit Archiv, Manifest, Readme und verschobenen Altbäumen unter `relocated`. |
| `migzm922:/opt/dwh/etc/web-services/journal/Qual-Kandidat-2026-11-06` | Private Vergleichsablage: `source.tar.gz` und `candidate-final.json` für den Referenz-/Qual-Vergleich. |
| `/opt/dwh/etc/web-services/journal/` | Private Installations-/Betriebsnachweise auf dem jeweiligen Server. |

* **Zugehörige Dokumente im Projektworkspace:** `Migrationsjournal_migzm920_slapp053`, `Migrationsjournal_slapp053_slapp072_2026-10-28` und `Migrationsjournal_migzm922_Qual`.
