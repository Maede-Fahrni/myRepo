
# DWH Webservices · Produktion und Qual

slapp053 · slapp072 · migzm922  
Einführung, Betriebsübersicht und Referenz · Basisstand 17.11.2026 · Qual-Bonbackend 02.12.2026

## Inhaltsverzeichnis

- [1. Einstieg und Betriebsstand](#start)
- [2. Software und Laufzeit](#software)
- [3. Verarbeitung eines Aufrufs](#architektur)
- [4. Webservices, URLs und Dateien](#anwendungen)
- [5. Ports und Zugriffskontrolle](#ports)
- [6. SSH und lokale Tests](#zugriff)
- [7. Verzeichnisse, Symlinks und Rechte](#dateien)
- [8. Dienste und Autostart](#dienste)
- [9. Massgebliche Konfigurationen](#konfiguration)
- [10. PHP-FPM und Anwendungseinstellungen](#php)
- [11. Datenbanken, LDAP und Tlog-Backend](#backends)
- [12. KUF-Betrieb und Passwörter](#kuf)
- [13. Mailversand](#mail)
- [14. Zertifikate und Vertrauensanker](#tls)
- [15. Logs, Diagnose und Administration](#logs)
- [16. Nachgewiesener Stand und Qual-Abschluss](#status)
- [17. Sicherungen und Dokumentationsablage](#sicherungen)

<a id="start"></a>

## 1. Einstieg und Betriebsstand

Diese zentrale Setup-Referenz beschreibt die DWH-Webservices in Produktion auf slapp053/slapp072 und in Qual auf migzm922. Sie dient zum Auffinden von Anwendungen und Konfigurationen sowie zur Diagnose und Administration. Die Tabellen unterscheiden Produktion, Qual und einzelne Server. Stand: 17. November 2026. Basisinventar vom 9. November; produktive Tlog-Kontextweiterleitung und öffentliche Antworten am 10. November geprüft. KUF ist zusätzlich über Wsdwh auf beiden Slapps erreichbar. NAB-Suchbereiche, Anmeldediagnose und Konfigurationsrechte beider Slapps wurden am 17. November abgeglichen und geprüft. Qual-HTTPS wurde am 9. November aktiviert und anschliessend geprüft.


### Einstieg für neue Mitarbeitende

1. Die gewünschte Umgebung bestimmen: Produktion besteht aus slapp053 und slapp072, Qual aus migzm922.
2. In [Abschnitt 4](#anwendungen) die Anwendung mit öffentlicher URL, Verzeichnis und Verarbeitung finden.
3. Mit der Architekturübersicht in [Abschnitt 3](#architektur) den Weg über Apache, PHP-FPM oder Tomcat nachvollziehen.
4. Den [Testablauf in Abschnitt 6](#zugriff) verwenden: SSH-Tunnel, Healthcheck, Loginseite und fachlicher Test für die gewählte Umgebung.
5. Für Einstellungen und Fehlerdiagnose [Abschnitt 9](#konfiguration) und [Abschnitt 15](#logs) öffnen. Noch offene Abnahmen stehen in [Abschnitt 16](#status).

| Merkmal | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| Umgebung | Produktion / Referenzserver | Produktion / zweiter Backendserver | Qual / separate Datenbankziele |
| Hostname | slapp053.dc.migros.ch | slapp072.dc.migros.ch | migzm922.migros.ch |
| Server-IP | 146.67.40.52 | 146.67.40.57 | 146.67.41.22 |
| Betriebsstatus | Live über F5 | Live über F5 | DWH-Dienste aktiv; Qual-Gesamtabnahme offen |
| Dienstkonto | admindwh:mdd | admindwh:mdd | admindwh:mdd |
| Home | /home/mdd/admindwh | /home/mdd/admindwh | /home/mdd/admindwh |
| CUNB Browser-Titel | Cumulus Notbeleg · slapp053 | Cumulus Notbeleg · slapp072 | Cumulus Notbeleg · migzm922 |

Produktion ist über webdwh.migros.net und wsdwh.migros.net erreichbar. Felix hat die erfolgreichen Aufrufe nach der F5-Umschaltung bestätigt. Die Webdienste auf migzm920 und migzm921 sind gestoppt. Diese Altserver sind keine aktiven Webservice-Backends mehr.

slapp053 bleibt die Verhaltensreferenz für slapp072. Qual übernimmt die moderne Verzeichnisstruktur, verwendet aber eigene URL-Namen, Ports und Datenbankziele. LDAP und CUNB-SMTP sind gemeinsam genutzte Infrastruktur.

> Qual-Apache verwendet HTTPS 2311/2280. Die öffentlichen Healthcheck- und Tlog-Kontextaufrufe über webdwhq.migros.net und wsdwhq.migros.net sind am 10. November erfolgreich geprüft. Die konkreten F5-Zertifikatsprüf- und Monitorprofile sind nicht direkt eingesehen. Qual-Tlog ist per HTTPS an migzm773 angebunden und öffentlich erreichbar; ein fachlicher Qual-Bonabruf und die getData-Backendzuordnung bleiben offen.

<a id="software"></a>

## 2. Software und Laufzeit

| Komponente | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| SLES | SUSE Linux Enterprise Server 15 SP7 | SUSE Linux Enterprise Server 15 SP7 | SUSE Linux Enterprise Server 15 SP7 |
| Apache | 2.4.66 | 2.4.66 | 2.4.66 |
| PHP CLI | 8.3.36 | 8.3.36 | 8.3.36 |
| PHP-FPM | 8.3.36 | 8.3.36 | 8.3.36 |
| OpenJDK / Java | 25.0.4.1 | 25.0.4.1 | 25.0.4.1 |
| Tomcat | 11.0.26 | 11.0.26 | 11.0.26 |
| unixODBC | 2.3.12-150600.1.4 | 2.3.12-150600.1.4 | 2.3.12-150600.1.4 |
| Teradata ODBC | 20.00.00.66-1 | 20.00.00.66-1 | 20.00.00.66-1 |
| Postfix | 3.8.4-150700.6.3.1 | 3.8.4-150700.6.3.1 | 3.8.4-150700.6.3.1 |

Apache verwendet /usr/sbin/httpd2-prefork, PHP /usr/bin/php und PHP-FPM /usr/sbin/php-fpm. Die Tomcat-Herstellerlaufzeit liegt unter /usr/share/tomcat; die Bibliotheken unter /usr/share/java/tomcat. Der historische Instanzname m10_apache-tomcat-7.0.27 bezeichnet ausschliesslich den beibehaltenen Verzeichnispfad: Es läuft Tomcat 11, keine Tomcat-7-Laufzeit.

| Bibliothek / Verwendung | Pfad / Stand |
| --- | --- |
| CUNB | /opt/dwh/software/cunb/dependencies/C05-20261016/ |
| ZMV | /opt/dwh/software/zmv/dependencies/Z01-20261019/vendor/ |
| Java-Webapp-Bibliotheken | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/<Kontext>/WEB-INF/lib/ |
| MySQL Connector/J | /opt/dwh/software/m10_apache-tomcat-7.0.27/lib/mysql-connector-j-26.7.0.jar |
| KUF | Jakarta Faces 4.1.18; Weld 6.0.4.Final; Bouncy Castle 1.86 / Argon2id |
| Teradata-Treiber | /opt/teradata/client/20.00/odbc_64/lib/tdataodbc_sb64.so; UTF8 |

#### slapp053: PHP-Bibliotheken

    CUNB
    paragonie/constant_time_encoding v3.1.3
    phpmailer/phpmailer v7.1.1
    phpseclib/phpseclib 4.0.2
    symfony/polyfill-php82 v1.43.0

    ZMV
    composer/pcre 3.4.0
    maennchen/zipstream-php 3.2.2
    markbaker/complex 3.0.2
    markbaker/matrix 3.0.1
    phpoffice/phpspreadsheet 5.10.0
    psr/simple-cache 3.0.0
    setasign/fpdf 1.9.0

#### slapp072: PHP-Bibliotheken

    CUNB
    paragonie/constant_time_encoding v3.1.3
    phpmailer/phpmailer v7.1.1
    phpseclib/phpseclib 4.0.2
    symfony/polyfill-php82 v1.43.0

    ZMV
    composer/pcre 3.4.0
    maennchen/zipstream-php 3.2.2
    markbaker/complex 3.0.2
    markbaker/matrix 3.0.1
    phpoffice/phpspreadsheet 5.10.0
    psr/simple-cache 3.0.0
    setasign/fpdf 1.9.0

#### migzm922: PHP-Bibliotheken

    CUNB
    paragonie/constant_time_encoding v3.1.3
    phpmailer/phpmailer v7.1.1
    phpseclib/phpseclib 4.0.2
    symfony/polyfill-php82 v1.43.0

    ZMV
    composer/pcre 3.4.0
    maennchen/zipstream-php 3.2.2
    markbaker/complex 3.0.2
    markbaker/matrix 3.0.1
    phpoffice/phpspreadsheet 5.10.0
    psr/simple-cache 3.0.0
    setasign/fpdf 1.9.0

<a id="architektur"></a>

## 3. Verarbeitung eines Aufrufs

```mermaid
flowchart TD
 A[Client] -->|HTTPS| B[F5]
 B -->|HTTPS 2310 / 2280| C[Apache auf slapp053 oder slapp072]
 C -->|Unix-Socket| D[PHP-FPM: CUNB, NAB, ZMV, getData]
 C -->|AJP 127.0.0.1:17027 mit Secret| E[Tomcat: KUF, Tlog]
```

Der Client verbindet sich mit dem öffentlichen F5-Frontend. F5 öffnet eine zweite TLS-Verbindung zum Apache des ausgewählten Produktionsservers. Apache 2310 bedient die Webanwendungen; Apache 2280 bedient isalive, Tlog und KUF auf beiden Slapps. Die Java-Anwendungen werden intern über AJP angesprochen. F5 benötigt keinen direkten Tomcat-Zugriff auf 7027.

ARTS verwendet zusätzlich einen eigenen HTTPS-VHost auf Port 2510 im Web-Apache. Er bedient ausschliesslich die Tlogprod-Weiterleitung und den isalive-Healthcheck. Nach der HTTP-302-Antwort ruft der Client den öffentlichen Wsdwh-Tlog-Endpunkt auf; der Bonabruf läuft über den vorhandenen Apache 2280 und Tomcat.

In Qual lauscht Apache ausschliesslich mit HTTPS auf 2311 und 2280. Die F5-Ziele sind webdwhq.migros.net an 146.67.41.22:2311 und wsdwhq.migros.net an 146.67.41.22:2280 mit Server-SSL. Öffentliche Kontext- und Healthcheck-Antworten sind erfolgreich geprüft. Tomcat HTTP 7027 und AJP 17027 sind dort nur an 127.0.0.1 gebunden.

Sessions, CUNB-PIN-Zustände und Exporte sind hostlokal. Bei der Verwaltung der F5-Pools muss die Zuordnung einer laufenden Sitzung zum selben Backend berücksichtigt werden. Die konkrete F5-Persistenzkonfiguration ist nicht Bestandteil dieser Serverinventarisierung.

<a id="anwendungen"></a>

## 4. Webservices, URLs und Dateien

| Anwendung / Zweck | Produktion: öffentlicher Einstieg | Qual: öffentlicher Einstieg | Physischer Anwendungspfad | Verarbeitung |
| --- | --- | --- | --- | --- |
| isalive <br> Statischer Healthcheck | <https://webdwh.migros.net/isalive> | <https://webdwhq.migros.net/isalive> | /opt/dwhweb/htdocs/isalive/index.html | Apache, statisches HTML |
| CUNB <br> Cumulus-Notbelegprogramm | <https://webdwh.migros.net/cunb/> | <https://webdwhq.migros.net/cunb/> | /opt/dwhweb/htdocs/crm/cunb | Apache → cunb.sock → PHP-FPM |
| NAB <br> Notbelegauskunft / Mitarbeiterpunkte | <https://webdwh.migros.net/nab/> | <https://webdwhq.migros.net/nabq/> | /opt/dwhweb/htdocs/crm/nab | Apache → nab.sock → PHP-FPM |
| ZMV <br> Kontoversand / Datenfreigabe / Druck | <https://webdwh.migros.net/zmv/> | <https://webdwhq.migros.net/zmvq/> | /opt/dwhweb/htdocs/crm/zmv | Apache → zmv.sock → PHP-FPM |
| COM / getData <br> Auswertung KundenFrequenz | <https://webdwh.migros.net/com/ws/getData.php> | <https://webdwhq.migros.net/web/ws/getData.php> | /opt/dwhweb/htdocs/com/ws/getData.php | Apache → com.sock → PHP-FPM |
| KUF <br> Kassenumsätze und Kundenfrequenzen | <https://webdwh.migros.net/KUF/> | <https://webdwhq.migros.net/KUF-EDU/> | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/{KUF \| KUF-EDU} | Apache → AJP 17027 → Tomcat → MySQL/TLS |
| Tlog <br> Kundenbon abrufen | <https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon> | <https://wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon> | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/{ws-tlog-v4 \| wsq-tlog-v4} | Apache → AJP 17027 → Tomcat → SOAP/HTTPS |

| Produktive Weiterleitung | Öffentlicher Einstieg | Ziel | Apache-Konfiguration |
| --- | --- | --- | --- |
| DWH short_news | <https://webdwh.migros.net/dwh/short_news.php> | <https://coredata.migros.net/ccqs/mddstatusmeldung/show> | /opt/dwh/software/apache/web/prod/conf/extra/applications.conf |
| Tlogprod / ARTS | <https://artsweb.migros.net/tlogprod/> | <https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon> | /opt/dwh/software/apache/web/prod/conf/extra/arts.conf (HTTPS 2510) <br> .../extra/applications.conf (zusätzlicher Zugang über HTTPS 2310) |

DWH short_news ist eine Apache-Weiterleitung mit HTTP 302 für exakt /dwh/short_news.php. Sie benötigt keine PHP-Datei oder eigene Anwendung. GET und HEAD über HTTPS 2310 sind für den F5 und den exakten lokalen Loopback zugelassen; Queryparameter werden nicht an Coredata weitergegeben. Die übrigen /dwh-Pfade sind nicht bereitgestellt.

Tlogprod ist auf beiden Slapps als Apache-Weiterleitung mit HTTP 302 für /tlogprod, /tlogprod/ und /tlogprod/index.php eingerichtet. GET und HEAD sind über HTTPS 2510 ausschliesslich aus dem F5-Netz zugelassen. Der zusätzliche Zugang über HTTPS 2310 erlaubt das F5-Netz und den exakten Loopback. Alle GET-Parameter werden unverändert an den bestehenden Tlog-Endpunkt weitergegeben. Eine PHP-Datei, ein Symlink oder eine zusätzliche Tomcat-Anwendung ist dafür nicht erforderlich. Cache-Control: no-store und Referrer-Policy: no-referrer gelten für diese Einstiege. Apache-Accesslogs enthalten den Pfad ohne Querywerte.

> Für artsweb.migros.net muss der zuständige F5-Pool mit Server-SSL auf slapp053 (146.67.40.52:2510) und slapp072 (146.67.40.57:2510) zeigen. Das öffentliche Frontend bleibt HTTPS 443. Port 2510 entspricht der historischen ARTS-Zuordnung; auf den Slapps verwendet er ausschliesslich HTTPS. Die serverseitige Einrichtung ist abgeschlossen; die Umstellung des ARTS-F5-Pools ist separat erforderlich. Healthcheck: HTTPS 2510 /isalive mit HTTP 200.

Die Webdwh-Adressen verwenden standardmässig HTTPS 443. Wsdwh verwendet öffentlich HTTPS 8080, intern zum Apache jedoch HTTPS 2280. Zusätzlich steht <https://wsdwh.migros.net:8080/isalive/> als Healthcheck bereit. Port 8080 am F5 ist kein Tomcat-Port auf den Slapp-Servern.

| Zusätzliche KUF-Adresse | slapp053 | slapp072 | Verarbeitung |
| --- | --- | --- | --- |
| <https://wsdwh.migros.net:8080/KUF> | Aktiv: /KUF → HTTP 308 nach /KUF/; Index und Login liefern HTTP 200. | Aktiv: /KUF → HTTP 308 nach /KUF/; Index und Login liefern HTTP 200. | F5 HTTPS 8080 → Apache HTTPS 2280 → AJP 127.0.0.1:17027 → vorhandene Anwendung KUF. |

KUF ist über Webdwh und zusätzlich über Wsdwh auf beiden Produktionsservern eingerichtet. Konfiguration der zusätzlichen Route: /opt/dwh/software/apache/conf/extra/httpd-vhosts.conf. Der KUF-Anwendungscode und das Datenbankziel sind bei beiden Zugriffswegen identisch. Stamm- und Loginseite der Wsdwh-Adresse wurden am 17.11.2026 öffentlich mit gültiger TLS-Prüfung erfolgreich aufgerufen.

Apache leitet auf beiden Produktionsservern den vollständigen Kontext /ws-tlog-v4 einschliesslich Unterpfaden über AJP an die jeweils eigene Tomcat-Instanz auf 127.0.0.1:17027 weiter. Die Weiterleitung verwendet das interne AJP-Secret. Konfigurationsdateien: /opt/dwh/software/apache/conf/extra/httpd-vhosts.conf und /opt/dwh/software/apache/web/prod/conf/extra/tlog.conf. Zugelassen sind GET, HEAD und POST aus dem F5-Netz 164.14.176.0/23 oder vom exakten Loopback. WEB-INF, META-INF und Implementierungsdateien bleiben gesperrt.

| Produktive Tlog-Route | Erwartete Antwort | Verwendung |
| --- | --- | --- |
| <https://wsdwh.migros.net:8080/ws-tlog-v4> | HTTP 302 nach /ws-tlog-v4/ | Tomcat-Kontextweiterleitung; keine eigene Startseite |
| <https://wsdwh.migros.net:8080/ws-tlog-v4/> | HTTP 404 | Tomcat-Antwort, da kein Index bereitgestellt ist; kein Healthcheck |
| <https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon> | HTTP 400 ohne Pflichtparameter | Fachlicher Servlet-Endpunkt |
| <https://wsdwh.migros.net:8080/isalive/> | HTTP 200 | F5-Healthcheck |

Auf migzm922 leitet die gemeinsame Datei /opt/dwh/software/apache/web/qual/conf/extra/tlog.conf den vollständigen Kontext /wsq-tlog-v4 an ajp://127.0.0.1:17027/wsq-tlog-v4 weiter. Beide Apache-Instanzen binden diese Datei ein. Der bestehende AJP-Port 17027, das interne Secret sowie HTTPS 2280/2311 bleiben die Grundlage. GET, HEAD und POST sind für Loopback und das F5-Netz erlaubt; private Implementierungsdateien bleiben gesperrt.

| Qual-Tlog-Route | Erwartete Antwort | Verwendung |
| --- | --- | --- |
| <https://wsdwhq.migros.net:8080/wsq-tlog-v4> | HTTP 302 nach /wsq-tlog-v4/ | Tomcat-Kontextweiterleitung |
| <https://wsdwhq.migros.net:8080/wsq-tlog-v4/> | HTTP 404 | Keine Kontextstartseite; kein Healthcheck |
| <https://wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon> | HTTP 400 ohne Pflichtparameter | Servlet erreichbar; fachliches Qual-Backend separat konfigurieren |
| <https://wsdwhq.migros.net:8080/isalive/> | HTTP 200 | Healthcheck |

NAB/ZMV starten über index.php im jeweiligen Verzeichnis. Die Qual-URLs /nabq/ und /zmvq/ werden durch Apache-Aliase auf crm/nab und crm/zmv abgebildet. getData liegt physisch immer unter com/ws, in Qual lautet die Route /web/ws/getData.php. Alias und Symlink sind unterschiedliche Zuordnungen.

CUNB setzt den Browser-Tabtitel als festen Text in /opt/dwhweb/htdocs/crm/cunb/view/header.php, Zeile 7. Der Zusatz lautet auf jedem Server wie dessen Name. Bei einem frisch vom Backend geladenen Produktionsaufruf entspricht die angezeigte Slapp-Bezeichnung dem antwortenden Server. Eine bereits geöffnete Seite behält ihren Titel bis zum erneuten Laden.

| Java-Anwendung | Produktion: Deployment | Qual: Deployment |
| --- | --- | --- |
| KUF | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/KUF | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/KUF-EDU |
| Tlog | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/ws-tlog-v4 | /opt/dwh/software/m10_apache-tomcat-7.0.27/webapps/wsq-tlog-v4 |
| KUF JNDI-Kontext | /opt/dwh/software/m10_apache-tomcat-7.0.27/conf/Catalina/localhost/KUF.xml | /opt/dwh/software/m10_apache-tomcat-7.0.27/conf/Catalina/localhost/KUF-EDU.xml |

| Anwendung | Anmeldung / Eingabe | Funktionseinstellungen |
| --- | --- | --- |
| CUNB | Eigener Login mit PIN-Mail, Session und CSRF-Schutz | Mail und DB-Schreiben aktiv. stores.php/transfer.php sowie SFTP zu migzm780 deaktiviert. Punkte: zwei Nachkommastellen. |
| NAB | LDAPS-Anmeldung und Rollenprüfung | Auskunft und freigegebene Schreibfunktionen; Migros-Login/API-Komponente deaktiviert (api.available=false). |
| ZMV | LDAPS-Anmeldung und Rollenprüfung | DB-Schreiben aktiv; XLSX/PDF-Druck. |
| getData | sId, table, sharedPassword; Tageshash aus Shared Secret + YYYYMMDD, Europe/Zurich | KundenFrequenz. XML-Inhalt mit text/html; charset=ISO-8859-1 für bestehende Konsumenten. FrequenzClassic ist nicht verfügbar und liefert die allgemeine Antwort 99999 / Unbekannte Auswertung. |
| Tlog | GET-Query oder POST-Formular: user, password, date, storeid, term, trxnum | Werte URL-kodieren; führende Nullen bei storeid erhalten. Ohne vollständige Parameter HTTP 400. |
| KUF | DB-Benutzer, Argon2id-Hash, Session und JSF-ViewState | Reguläre Erfassung mit verarbeitungsCode=0; kein Demo-Login. Produktionspasswörter sind gehasht. |

Die Tabelle beschreibt die produktive Funktion und die gemeinsame Anwendungsgrundlage. Die Qual-Verbindungszuordnungen und deren Einschränkungen stehen im Abschnitt Datenbanken und Backends.

<a id="ports"></a>

## 5. Ports und Zugriffskontrolle

| Produktion: Port / Protokoll | Listener | Zugelassene Verwendung |
| --- | --- | --- |
| 2310 / HTTPS | Eigene Server-IP und 127.0.0.1 | F5-Netz 164.14.176.0/23 → Server-IP; lokal exakt 127.0.0.1 → 127.0.0.1. Sieben Anwendungspfade sowie die Weiterleitungen /dwh/short_news.php und /tlogprod/. |
| 2510 / HTTPS | Nur eigene Server-IP | ARTS: nur F5-Netz 164.14.176.0/23. /tlogprod, /tlogprod/ und /tlogprod/index.php liefern HTTP 302; /isalive liefert 200. Kein Loopback-Listener auf 2510. |
| 2280 / HTTPS | Eigene Server-IP und 127.0.0.1 | F5-Netz → Server-IP und lokaler Loopback. isalive, Tlog und KUF auf beiden Slapps. Interne Diagnose nur lokal. |
| 7027 / HTTPS | Eigene Server-IP und 127.0.0.1 | Nur lokaler Loopback erlaubt. Der Server-IP-Listener besteht, ist für F5 und andere direkte Quellen gesperrt. |
| 17027 / AJP | 127.0.0.1 | Interner Apache→Tomcat-Proxy mit Secret. |
| 37027 / Shutdown | 127.0.0.1 | Internes Tomcat-Shutdown-Signal mit Token. |
| 8443 | Kein Serverlistener | Nur möglicher Arbeitsplatzport eines SSH-Tunnels. |
| ICMP Echo-Request, Typ 8 | Eigene Server-IP | F5-Netz 164.14.176.0/23 für den Node-Monitor; kein weiterer Webport. |

Auf den Slapps ist F5 ausschliesslich für HTTPS 2310/2280/2510 und den gezielten ICMP-Echo-Monitor zugelassen. HTTP und andere von F5 initiierte TCP-/UDP-Zugriffe, einschliesslich 7027, werden gesperrt. Antwortverkehr zu serverseitig initiierten Verbindungen bleibt zulässig. Andere direkte Quellen auf den Webports und IPv6-Webzugriffe sind gesperrt. SSH-Administration ist ein separater Betriebszugang.

Die persistente Slapp-Regelung wird von /opt/dwh/bin/apply-web-tls-access über dwh-web-tls-access.service installiert. DWH_F5_IN filtert das F5-Quellnetz, DWH_WEB_TLS die Webportzugänge. Apache prüft zusätzlich die tatsächliche Socket-Quelle (CONN_REMOTE_ADDR); Forwarded-Header erteilen keine Zugriffsfreigabe.

| Qual: Port / Protokoll | Listener | Verwendung |
| --- | --- | --- |
| 2311 / HTTPS | 146.67.41.22 und 127.0.0.1 | Qual-Web-Apache; sieben Anwendungspfade. Apache lässt F5-Netz und Loopback zu. Klartext-HTTP wird mit 400 abgewiesen. |
| 2280 / HTTPS | 146.67.41.22 und 127.0.0.1 | Zentraler Apache; isalive und Java-Routen. F5-Netz und Loopback; Klartext-HTTP wird mit 400 abgewiesen. |
| 7027 / HTTP | 127.0.0.1 | Interner direkter Tomcat-Zugang. |
| 17027 / AJP | 127.0.0.1 | Apache→Tomcat mit Secret. |
| 37027 / Shutdown | 127.0.0.1 | Internes Tomcat-Shutdown-Signal. |
| 8443 | Kein Serverlistener | HTTPS über Arbeitsplatz-Tunnel zu 2311/2280 möglich. |

> Qual-Cookies sind Secure. Browseranmeldungen verwenden das HTTPS-Frontend am Qual-F5 oder einen HTTPS-SSH-Tunnel. Auf Apache sind nur TLS 1.2/1.3 aktiviert; direkte Nicht-F5-Quellen erhalten 403. Die Slapp-Firewall-Unit ist auf migzm922 nicht installiert. Die dokumentierte Qual-Zulassung erfolgt über Apache; interne Tomcat-Ports bleiben nur lokal gebunden.

| Aktive Bindungen (Webports) | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| Listener | 127.0.0.1:2310 <br> 127.0.0.1:2280 <br> 146.67.40.52:2280 <br> 146.67.40.52:2510 <br> 146.67.40.52:2310 <br> [::ffff:146.67.40.52]:7027 <br> [::ffff:127.0.0.1]:17027 <br> [::ffff:127.0.0.1]:37027 <br> [::ffff:127.0.0.1]:7027 | 127.0.0.1:2280 <br> 127.0.0.1:2310 <br> 146.67.40.57:2310 <br> 146.67.40.57:2510 <br> 146.67.40.57:2280 <br> [::ffff:146.67.40.57]:7027 <br> [::ffff:127.0.0.1]:17027 <br> [::ffff:127.0.0.1]:7027 <br> [::ffff:127.0.0.1]:37027 | 146.67.41.22:2280 <br> 127.0.0.1:2311 <br> 127.0.0.1:2280 <br> 146.67.41.22:2311 <br> [::ffff:127.0.0.1]:17027 <br> [::ffff:127.0.0.1]:37027 <br> [::ffff:127.0.0.1]:7027 |

<a id="zugriff"></a>

## 6. SSH und lokale Tests

### Zwei Testwege

```mermaid
flowchart TD
 A[Browser oder curl auf dem Arbeitsplatz] --> B[Öffentliche HTTPS-Adresse]
 A --> C[HTTPS an localhost mit SSH-Tunnel]
 B --> D[Produktion: webdwh.migros.net:443 / wsdwh.migros.net:8080]
 B --> E[Qual: webdwhq.migros.net:443 / wsdwhq.migros.net:8080]
 D --> F[F5: HTTPS zum ausgewählten Backend]
 E --> F
 F --> G[Anwendung: Poolauswahl und Sitzung berücksichtigen]
 C --> H[slapp053: localhost:8443 → 127.0.0.1:2310]
 C --> I[slapp072: localhost:8444 → 127.0.0.1:2310]
 C --> J[migzm922: localhost:2312 → 127.0.0.1:2311]
 H --> K[SSH transportiert HTTPS]
 I --> K
 J --> K
 K --> L[Anwendung auf gewähltem Server; weitere Tunnelports für zentralen Apache und Tomcat]
```

Der öffentliche Aufruf prüft den vollständigen Weg über F5 und das ausgewählte Backend. Ein SSH-Tunnel ermöglicht den gezielten Vergleich der einzelnen Server. Die folgenden Befehle und Tabellen gelten für den Arbeitsplatz, sofern nicht ausdrücklich ein Befehl direkt auf dem Server genannt ist.

Die Tunnel auf dem Arbeitsplatz in getrennten Terminals öffnen. Die angegebenen lokalen Ports dürfen dort noch nicht belegt sein. Die Anmeldung erfolgt als admindwh; der SSH-Client benötigt die vorhandenen Serverzugänge.

### Produktion: slapp053 und slapp072

    ssh -N -o ExitOnForwardFailure=yes \
      -L 127.0.0.1:8443:127.0.0.1:2310 \
      -L 127.0.0.1:8445:127.0.0.1:2280 \
      -L 127.0.0.1:7027:127.0.0.1:7027 \
      admindwh@slapp053.dc.migros.ch

    ssh -J admindwh@slapp053.dc.migros.ch \
      -N -o ExitOnForwardFailure=yes \
      -L 127.0.0.1:8444:127.0.0.1:2310 \
      -L 127.0.0.1:8446:127.0.0.1:2280 \
      -L 127.0.0.1:7028:127.0.0.1:7027 \
      admindwh@slapp072.dc.migros.ch

Für beide Produktionsserver je ein Terminal geöffnet lassen. CUNB auf slapp053 unter <https://localhost:8443/cunb/> öffnen, auf slapp072 unter <https://localhost:8444/cunb/>. Bei ssh -N bleibt der Tunnel üblicherweise ohne weitere Ausgabe aktiv.

<a id="qual-ssh-direkt"></a>

### Qual: direkter SSH-Tunnel zu migzm922

Für die Qual-Webanwendungen den folgenden Tunnel auf dem Arbeitsplatz starten und das Terminal geöffnet lassen. Er verbindet den lokalen Port 2312 mit dem HTTPS-Web-Apache auf migzm922, Port 2311. Der direkte Befehl setzt voraus, dass migzm922 vom Arbeitsplatz per SSH erreichbar ist.

    ssh -N -o ExitOnForwardFailure=yes \
      -L 127.0.0.1:2312:127.0.0.1:2311 \
      admindwh@migzm922.migros.ch

Danach CUNB im Browser öffnen: <https://localhost:2312/cunb/>. HTTPS ist erforderlich. Port 2312 liegt auf dem Arbeitsplatz; auf migzm922 verwendet der Qual-Web-Apache Port 2311. Der Produktionsport 2310 ist dort nicht der Zielport.

Der einfache Tunnel genügt für die Qual-Webanwendungen in der folgenden URL-Tabelle. Für die zusätzlichen zentralen Apache- und Tomcat-Diagnosen eine der erweiterten Varianten verwenden. Vor einem Wechsel den bisherigen Tunnel mit Ctrl+C beenden, damit die lokalen Ports wieder frei sind.

#### Qual: erweiterter direkter Tunnel für Web, zentralen Apache und Tomcat

    ssh -N -o ExitOnForwardFailure=yes \
      -L 127.0.0.1:2312:127.0.0.1:2311 \
      -L 127.0.0.1:2282:127.0.0.1:2280 \
      -L 127.0.0.1:7029:127.0.0.1:7027 \
      admindwh@migzm922.migros.ch

#### Qual: alternativer Tunnel über slapp053 als SSH-Zwischenserver

    ssh -J admindwh@slapp053.dc.migros.ch \
      -N -o ExitOnForwardFailure=yes \
      -L 127.0.0.1:2312:127.0.0.1:2311 \
      -L 127.0.0.1:2282:127.0.0.1:2280 \
      -L 127.0.0.1:7029:127.0.0.1:7027 \
      admindwh@migzm922.migros.ch

#### Qual: HTTPS-Healthchecks auf dem Arbeitsplatz mit erweitertem Tunnel

    curl --fail --silent --show-error \
      --cacert migzm922_F5_Backend_Zertifikat/cert.pem \
      https://localhost:2312/isalive

    curl --fail --silent --show-error \
      --cacert migzm922_F5_Backend_Zertifikat/cert.pem \
      https://localhost:2282/isalive/

| Qual: Port am Arbeitsplatz | Ziel auf migzm922 | Verwendung |
| --- | --- | --- |
| 2312 | 127.0.0.1:2311 / HTTPS | Qual-Webanwendungen, z. B. CUNB; in allen Qual-Tunnelvarianten enthalten. |
| 2282 | 127.0.0.1:2280 / HTTPS | Zentraler Apache / isalive / Tlog; erweiterter Tunnel erforderlich. |
| 7029 | 127.0.0.1:7027 / HTTP | Interne Tomcat-Diagnose; erweiterter Tunnel erforderlich. |

| Anwendung: Arbeitsplatz-Tunnel | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| isalive | <https://localhost:8443/isalive> | <https://localhost:8444/isalive> | <https://localhost:2312/isalive> |
| CUNB | <https://localhost:8443/cunb/> | <https://localhost:8444/cunb/> | <https://localhost:2312/cunb/> |
| NAB | <https://localhost:8443/nab/> | <https://localhost:8444/nab/> | <https://localhost:2312/nabq/> |
| ZMV | <https://localhost:8443/zmv/> | <https://localhost:8444/zmv/> | <https://localhost:2312/zmvq/> |
| COM / getData | <https://localhost:8443/com/ws/getData.php> | <https://localhost:8444/com/ws/getData.php> | <https://localhost:2312/web/ws/getData.php> |
| KUF | <https://localhost:8443/KUF/> | <https://localhost:8444/KUF/> | <https://localhost:2312/KUF-EDU/> |
| Tlog | <https://localhost:8443/ws-tlog-v4/getKundenBon> | <https://localhost:8444/ws-tlog-v4/getKundenBon> | <https://localhost:2312/wsq-tlog-v4/getKundenBon> |

| Zusätzlicher Diagnoseweg | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| Zentraler Apache / isalive | <https://localhost:8445/isalive/> | <https://localhost:8446/isalive/> | <https://localhost:2282/isalive/> |
| Zentraler Apache / Tlog | <https://localhost:8445/ws-tlog-v4/getKundenBon> | <https://localhost:8446/ws-tlog-v4/getKundenBon> | <https://localhost:2282/wsq-tlog-v4/getKundenBon> |
| Tomcat / KUF | <https://localhost:7027/KUF/login.jsf> | <https://localhost:7028/KUF/login.jsf> | <http://localhost:7029/KUF-EDU/login.jsf> |
| Tomcat / Tlog | <https://localhost:7027/ws-tlog-v4/getKundenBon> | <https://localhost:7028/ws-tlog-v4/getKundenBon> | <http://localhost:7029/wsq-tlog-v4/getKundenBon> |

<a id="testablauf"></a>

### Testablauf für Produktion und Qual

| Tlogprod-Weiterleitung testen | URL | Erwartung |
| --- | --- | --- |
| slapp053 mit bestehendem Web-Tunnel | <https://localhost:8443/tlogprod/> | HTTP 302 zum öffentlichen getKundenBon-Endpunkt; GET-Parameter unverändert. |
| slapp072 mit bestehendem Web-Tunnel | <https://localhost:8444/tlogprod/> | Gleiches Weiterleitungsverhalten wie slapp053. |
| Öffentlicher Webdwh-Zugang | <https://webdwh.migros.net/tlogprod/> | HTTP 302; öffentlich am 17.11.2026 mit TLS-Prüfung bestätigt. |

#### Tlogprod: Weiterleitung direkt auf einem Slapp prüfen

    curl --silent --show-error --head \
      --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem \
      -H "Host: artsweb.migros.net" \
      https://127.0.0.1:2310/tlogprod/

Der HEAD-Test folgt der Weiterleitung nicht und benötigt keine Zugangsdaten. Ohne -L ist HTTP 302 das erwartete Ergebnis. Ein Browser folgt der Weiterleitung zum öffentlichen Wsdwh-Endpunkt; der fachliche Bonabruf erfolgt danach über F5 und ist kein gezielter Test des ursprünglich per SSH gewählten Servers. Der ARTS-F5-Pool muss die Slapps über HTTPS 2510 ansprechen. Port 2510 ist nur an die Server-IP gebunden und nur für das F5-Netz freigegeben; ein SSH-Tunnel auf 127.0.0.1:2510 funktioniert daher nicht. Lokale Weiterleitungstests verwenden weiterhin den zusätzlichen Zugang auf HTTPS 2310.

1. Umgebung und Anwendung auswählen. Für einen gezielten Servertest den passenden Tunnel starten und das Terminal geöffnet lassen.
2. Die öffentliche Zertifikatskopie des gewählten Servers auf dem Arbeitsplatz als Vertrauensanker verwenden; siehe [Abschnitt 14](#tls). Die Beispiele gehen von den Zertifikatsdateien im Projektverzeichnis aus.
3. Den Healthcheck aufrufen und HTTP 200 prüfen. Anschliessend die Anwendung mit der passenden URL aus der Tabelle öffnen.
4. Das Login mit einem freigegebenen Konto der gewählten Umgebung prüfen. Für CUNB gehören PIN-Mail und Anmeldung zum fachlichen Test; für NAB/ZMV die Anmeldung und Berechtigung; für KUF Login und der vereinbarte Erfassungsfall. Für Buchungen, Datenfreigaben und Mailtests die vereinbarten Testfälle verwenden.
5. Das Ergebnis mit Umgebung, Server, URL, Uhrzeit und Status dokumentieren. Fehler mit den Logs in [Abschnitt 15](#logs) abgleichen; nach dem Test den Tunnel mit Ctrl+C beenden.

#### Produktion: HTTPS-Healthchecks über die Arbeitsplatz-Tunnel

    curl --fail --silent --show-error \
      --cacert F5_Backend_Zertifikate_2026-11-04_142741/slapp053-f5-backend-cert.pem \
      --output /dev/null --write-out "HTTP %{http_code}\n" \
      https://localhost:8443/isalive

    curl --fail --silent --show-error \
      --cacert F5_Backend_Zertifikate_2026-11-04_142741/slapp072-f5-backend-cert.pem \
      --output /dev/null --write-out "HTTP %{http_code}\n" \
      https://localhost:8444/isalive

#### Produktion und Qual: öffentliche F5-Healthchecks

    curl --fail --silent --show-error --output /dev/null \
      --write-out "HTTP %{http_code}\n" https://webdwh.migros.net/isalive

    curl --fail --silent --show-error --output /dev/null \
      --write-out "HTTP %{http_code}\n" https://webdwhq.migros.net/isalive

| Test | Produktion | Qual | Erwartete Antwort / Bedeutung |
| --- | --- | --- | --- |
| Healthcheck | /isalive, zentral auch /isalive/ | /isalive, zentral auch /isalive/ | HTTP 200; Apache und der geprüfte Zugriffsweg sind erreichbar. |
| CUNB / NAB / ZMV | /cunb/; /nab/; /zmv/ | /cunb/; /nabq/; /zmvq/ | HTTP 200 mit Einstieg oder Login. Persönliche Anmeldung und Fachfunktionen anschliessend prüfen. |
| KUF | /KUF/ | /KUF-EDU/ | Index und Browserweiterleitungen führen zur Loginseite. HTTP 200 am Index kann eine Meta-Refresh-Seite sein. |
| Tlog ohne Parameter | /ws-tlog-v4/getKundenBon | /wsq-tlog-v4/getKundenBon | HTTP 400 mit fehlenden Pflichtparametern ist die erwartete Validierungsantwort. |
| Tlog mit freigegebenem Testfall | user, password, date, storeid, term, trxnum | Dieselben Parameter; Qual-Bonbackend noch einzurichten. | Produktion: HTTP 200 mit Boninhalt bei passendem Testfall. Qual-Abnahme siehe Abschnitt 16. |
| getData / KundenFrequenz | sId, table=KundenFrequenz, sharedPassword aus freigegebener Konfiguration. | Qual-Schema und Zugang noch zuzuordnen. | Produktion: XML responseCode 0 / OK. Qual-Datenabgleich nach Backendkonfiguration. |

Die Tlog-Kontextseite mit abschliessendem Slash hat keine Startseite und liefert HTTP 404; für den technischen Healthcheck /isalive/ und für den fachlichen Test getKundenBon verwenden. Den aktuellen Stand der zusätzlichen KUF-Wsdwh-Route und der Qual-Backends vor der Testauswertung in Abschnitt 4 und 16 berücksichtigen.

| Beobachtung beim Test | Prüfung |
| --- | --- |
| Connection refused / keine Verbindung | Tunnel läuft, Arbeitsplatzport ist frei und Browserport passt zum -L-Befehl. Produktion-Webziel ist 2310, Qual-Webziel 2311. |
| HTTP 400 auf einem HTTPS-Port | URL beginnt mit https://. Bei Tlog zusätzlich prüfen, ob Pflichtparameter fehlen. |
| HTTP 403 | Gewählten Server, aktive Apache-Route und Zugriffsregeln prüfen. Bei F5-Aufrufen den antwortenden Backendserver anhand der Logs zuordnen. |
| Loginseite erreichbar, Anmeldung scheitert | Konto, Passwort und anwendungsspezifische Berechtigung prüfen; bei NAB die differenzierten Authentisierungslogs verwenden. |
| HTTP 502/503 oder Datenbank-Fehlermeldung | Backendkonfiguration, Dienstzustände und Anwendungslogs prüfen. Offene Qual-Backendzuordnungen stehen in Abschnitt 16. |

localhost in diesen Tabellen bezeichnet den Arbeitsplatz mit laufendem Tunnel. Direkt auf einem Slapp-Server lautet der verifizierte Healthcheck <https://127.0.0.1:2310/isalive>. Für HTTPS-Tunneltests wird das öffentliche Zertifikat des jeweils angesprochenen Servers als Vertrauensanker benötigt; für Qual das migzm922-Zertifikat. Der private Schlüssel bleibt auf dem Server.

    curl --fail --silent --show-error --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem https://127.0.0.1:2310/isalive

    # Direkt auf migzm922, HTTPS-Healthchecks
    curl --fail --silent --show-error --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem https://127.0.0.1:2311/isalive
    curl --fail --silent --show-error --cacert /opt/dwh/etc/web-services/tls/f5-backend/cert.pem https://127.0.0.1:2280/isalive/

<a id="dateien"></a>

## 7. Verzeichnisse, Symlinks und Rechte

| Pfad | Bedeutung |
| --- | --- |
| /opt/dwhweb/htdocs/ | Gemeinsamer Webroot: isalive, crm/cunb, crm/nab, crm/zmv, com/ws. |
| /opt/dwh/software/apache/ | Zentraler Apache und Webinstanz unter web/prod beziehungsweise web/qual. |
| /opt/dwh/software/php-fpm/web/{prod \| qual}/ | Eigene FPM-Konfiguration, Diagnosepool und Laufzeitpfade. |
| /opt/dwh/software/m10_apache-tomcat-7.0.27 | Tomcat-Instanzbasis mit conf, lib, webapps, temp, work und logs. |
| /opt/dwh/etc/{cunb,nab,zmv,com,tlog,kuf}/ | Private Anwendungskonfiguration und Vertrauensanker. |
| /opt/dwh/var/{cunb,nab,zmv,com}/ | Hostlokale Sockets, Sessions, temporäre Daten, Logs und Exporte. |
| /opt/dwh/log/ | Apache-, PHP-FPM- und Tomcat-Logs. |
| /opt/dwh/bin/ | Start-/Testwrapper und Administrationswerkzeuge. |

| Symlink | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| /opt/dwh/software/apache-tomcat-7.0.27 | /opt/dwh/software/m10_apache-tomcat-7.0.27 | /opt/dwh/software/m10_apache-tomcat-7.0.27 | /opt/dwh/software/m10_apache-tomcat-7.0.27 |
| /opt/dwh/software/apache/log | /opt/dwh/log/apache | /opt/dwh/log/apache | /opt/dwh/log/apache |
| /opt/dwh/software/m10_apache-tomcat-7.0.27/conf/catalina.properties | /etc/tomcat/catalina.properties | /etc/tomcat/catalina.properties | /etc/tomcat/catalina.properties |
| /opt/dwh/software/m10_apache-tomcat-7.0.27/conf/web.xml | /etc/tomcat/web.xml | /etc/tomcat/web.xml | /etc/tomcat/web.xml |
| /opt/dwh/software/m10_apache-tomcat-7.0.27/logs | /opt/dwh/log/apache-tomcat-7.0.27 | /opt/dwh/log/apache-tomcat-7.0.27 | /opt/dwh/log/apache-tomcat-7.0.27 |
| /usr/share/tomcat/lib | ../java/tomcat | ../java/tomcat | ../java/tomcat |

| Umgebung | Zusätzlicher Symlink | Ziel |
| --- | --- | --- |
| Produktion: beide Slapps | /opt/dwh/software/apache/www/htdocs | /opt/dwhweb/htdocs |
| Produktion: beide Slapps | /opt/dwh/software/apache/web/prod/www/htdocs | /opt/dwhweb/htdocs |
| Produktion: beide Slapps | /opt/dwh/software/apache/web/prod/log | /opt/dwh/log/apache/web/prod |
| Qual: migzm922 | /opt/dwh/software/apache/web/qual/log | /opt/dwh/log/apache/web/qual |

Die Qual-Anwendungen werden über absolute Apache-Aliase und Tomcat-Kontexte eingebunden. Für den Qual-Webroot wurde kein www/htdocs-Symlink nach /opt/dwhweb inventarisiert. Entscheidend für die Route ist die aktive Konfiguration, nicht der historische DocumentRoot-Name.

| Private Konfiguration: Besitzer / Modus | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| /opt/dwh/etc/cunb/config.json | admindwh:mdd / 0600 | admindwh:mdd / 0600 | admindwh:mdd / 0600 |
| /opt/dwh/etc/nab/config.json | admindwh:mdd / 0600 | admindwh:mdd / 0600 | admindwh:mdd / 0600 |
| /opt/dwh/etc/zmv/config.json | admindwh:mdd / 0600 | admindwh:mdd / 0600 | admindwh:mdd / 0600 |
| /opt/dwh/etc/com/config.json | admindwh:mdd / 0600 | admindwh:mdd / 0600 | admindwh:mdd / 0600 |
| KUF JNDI-Datei | admindwh:mdd / 0600 | admindwh:mdd / 0600 | admindwh:mdd / 0600 |
| TLS-Privatschlüssel / Apache | admindwh:mdd / 0600 | admindwh:mdd / 0600 | admindwh:mdd / 0600 |

Private Konfigurationen liegen ausserhalb des Webroots und sind nur für den Dienstbenutzer beziehungsweise root lesbar. Anwendungscode und Konfiguration sind in den laufenden Units schreibgeschützt; freigegebene Laufzeitverzeichnisse liegen unter /opt/dwh/var und /opt/dwh/log. Zugangsdaten, PIN-Zustände und Sicherungen gehören nicht in öffentliche Webverzeichnisse.

Konfigurationsverwaltung auf den Slapps: Anwendungs-, Apache-, PHP-FPM- und lokale Tomcat-Konfigurationen sowie ihre benötigten Verzeichnisse gehören admindwh:mdd. Die privaten config.json-Dateien von CUNB, NAB, ZMV und getData, die AJP-Secret-Dateien und privaten Schlüssel erhalten Modus 0600. admindwh kann Konfigurationen aus seiner SSH-Sitzung bearbeiten und Dateien in den geprüften Konfigurationsverzeichnissen atomar ersetzen. Eigentümer, Dateirechte und Zugriff wurden auf beiden Slapps am 17.11.2026 geprüft; für Qual gilt die obige inventarisierte Rechtetabelle.

Bei Dateiersatz und Deployment den vorgesehenen Eigentümer und Modus ausdrücklich setzen und anschliessend prüfen. Die laufenden Apache-, PHP-FPM- und Tomcat-Dienste verwenden ProtectSystem=strict; ihre Konfigurationspfade bleiben innerhalb der Dienstprozesse schreibgeschützt. Der Zugriff von admindwh aus einer SSH-Sitzung ist davon getrennt. Beide Dienstschutzmechanismen wurden nach der Rechteangleichung geprüft.

Installierte systemd-Units, Firewallregeln, das als root ausgeführte apply-web-tls-access und sonstige von root ausgeführte oder eingelesene Systemdateien bleiben root-verwaltet. Keine pauschale rekursive Eigentümeränderung unter /opt/dwh oder /etc durchführen. Änderungen am noch root-eigenen NAB-PHP-Code benötigen weiterhin sudo oder die Administration; Konfigurationsbesitz allein ersetzt diese Berechtigung nicht.

Die Tomcat-Verweise conf/catalina.properties und conf/web.xml zeigen auf Herstellerdateien unter /etc/tomcat. Diese Systemdateien bleiben root-verwaltet. Serverbezogene TLS-Zertifikate und AJP-Secrets dürfen zwischen den Slapps unterschiedliche Inhalte haben; die übrigen geprüften Konfigurationen stimmen nach Normalisierung von Hostname und IP überein.

<a id="dienste"></a>

## 8. Dienste und Autostart

| Systemd-Unit | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| dwh-apache-central.service | active / running / enabled | active / running / enabled | active / running / enabled |
| dwh-apache-web.service | active / running / enabled | active / running / enabled | active / running / enabled |
| dwh-php-fpm-web.service | active / running / enabled | active / running / enabled | active / running / enabled |
| dwh-tomcat-main.service | active / running / enabled | active / running / enabled | active / running / enabled |
| dwh-web-tls-access.service | active / exited / enabled | active / exited / enabled | Nicht installiert |
| postfix.service | active / running / enabled | active / running / enabled | active / running / enabled |
| apache2.service | inactive / dead / disabled | inactive / dead / disabled | inactive / dead / disabled |
| tomcat.service | inactive / dead / disabled | inactive / dead / disabled | inactive / dead / disabled |
| php-fpm.service | inactive / dead / disabled | inactive / dead / disabled | inactive / dead / disabled |

Die vier DWH-Dienste sind auf allen drei Servern aktiv und für Autostart eingerichtet. Sie laufen als admindwh:mdd. Die Herstellerdienste apache2, tomcat und php-fpm sind deaktiviert. Die Slapp-Firewall-Unit ist ein oneshot-Dienst: active/exited ist der vorgesehene Zustand nach Installation der Regeln.

#### slapp053: aktive DWH-Drop-in-Pfade

    dwh-apache-central.service
    /etc/systemd/system/dwh-apache-central.service.d/f5-apache-2280.conf
    /etc/systemd/system/dwh-apache-central.service.d/web-tls-access.conf
    dwh-apache-web.service
    /etc/systemd/system/dwh-apache-web.service.d/web-tls-access.conf
    dwh-php-fpm-web.service
    /etc/systemd/system/dwh-php-fpm-web.service.d/com.conf
    /etc/systemd/system/dwh-php-fpm-web.service.d/nab-zmv.conf
    dwh-tomcat-main.service
    /etc/systemd/system/dwh-tomcat-main.service.d/tlog-t02-test.conf
    /etc/systemd/system/dwh-tomcat-main.service.d/web-tls-access.conf
    /etc/systemd/system/dwh-tomcat-main.service.d/kuf-local.conf
    dwh-web-tls-access.service
      Kein Drop-in

#### slapp072: aktive DWH-Drop-in-Pfade

    dwh-apache-central.service
    /etc/systemd/system/dwh-apache-central.service.d/f5-apache-2280.conf
    /etc/systemd/system/dwh-apache-central.service.d/web-tls-access.conf
    dwh-apache-web.service
    /etc/systemd/system/dwh-apache-web.service.d/web-tls-access.conf
    dwh-php-fpm-web.service
    /etc/systemd/system/dwh-php-fpm-web.service.d/com.conf
    /etc/systemd/system/dwh-php-fpm-web.service.d/nab-zmv.conf
    dwh-tomcat-main.service
    /etc/systemd/system/dwh-tomcat-main.service.d/tlog-t02-test.conf
    /etc/systemd/system/dwh-tomcat-main.service.d/web-tls-access.conf
    /etc/systemd/system/dwh-tomcat-main.service.d/kuf-local.conf
    dwh-web-tls-access.service
      Kein Drop-in

#### migzm922: aktive DWH-Drop-in-Pfade

    dwh-apache-central.service
      Kein Drop-in
    dwh-apache-web.service
      Kein Drop-in
    dwh-php-fpm-web.service
    /etc/systemd/system/dwh-php-fpm-web.service.d/com.conf
    /etc/systemd/system/dwh-php-fpm-web.service.d/nab-zmv.conf
    dwh-tomcat-main.service
    /etc/systemd/system/dwh-tomcat-main.service.d/qual.conf
    dwh-web-tls-access.service
      Kein Drop-in

Installierte Units liegen unter /etc/systemd/system; Vorlagen unter /opt/dwh/etc/web-services/systemd. Dienstverwaltung und Firewalländerungen benötigen sudo-Rechte. Die Wrapper in /opt/dwh/bin bieten Konfigurationstests für admindwh.

Am 17.11.2026 wurden auf beiden Slapps volle sudo-Rechte ohne Passwort bestätigt. Bei der Analyse am 07.12.2026 wurde sudo -n auf slapp053 mit einer Passwortanforderung abgewiesen; die aktuelle Freigabe auf slapp072 wurde dabei nicht erneut geprüft. Direkte Konfigurationsbearbeitung und Konfigurationstests erfolgen als admindwh. Für systemd-Verwaltung und privilegierte Systemänderungen sind passende sudo-Rechte erforderlich.

Auf migzm922 besitzt admindwh ebenfalls volle sudo-Rechte ohne Passwort. Am 02.12.2026 wurden sudo -n -l und die privilegierte Tlog-Konfiguration samt regulärem Tomcat-Neustart erfolgreich ausgeführt. Für die Dienstverwaltung sudo -n systemctl verwenden; Systemunits bleiben root-verwaltet.

<a id="service-restart"></a>

### Services gezielt neu starten

Die folgenden Befehle als admindwh per SSH auf dem gewünschten Server ausführen: slapp053 oder slapp072 für Produktion, migzm922 für Qual. Jede Zeile startet genau einen Dienst vollständig neu; nur den betroffenen Dienst auswählen. Die Befehle ändern weder die Konfigurationsdateien noch den Autostart.

    # Tomcat: KUF und Tlog (in Qual: KUF-EDU und wsq-tlog-v4)
    sudo -n systemctl restart dwh-tomcat-main.service

    # Zentraler Apache: Wsdwh-Einstieg auf HTTPS 2280, inklusive KUF/Tlog
    sudo -n systemctl restart dwh-apache-central.service

    # Web-Apache: Webdwh-Einstieg auf HTTPS 2310 (Produktion) / 2311 (Qual)
    sudo -n systemctl restart dwh-apache-web.service

Ein Restart stoppt und startet den Dienst und unterbricht vorübergehend die darüber laufenden Aufrufe. Beim Tomcat-Neustart gehen die Sitzungen dieses Servers verloren; KUF-Benutzer müssen sich gegebenenfalls neu anmelden. In Produktion die beiden Slapps nacheinander behandeln, den betroffenen F5-Poolmember nach Abstimmung aus dem Verkehr nehmen und erst nach erfolgreicher Prüfung wieder freigeben.

Vorher den passenden Konfigurationstest ausführen: /opt/dwh/bin/tomcat-main test, /opt/dwh/bin/apache-central test oder /opt/dwh/bin/apache-web test. Bei einem Fehler den Neustart zurückstellen und die Konfiguration korrigieren. Für reine Apache-Konfigurationsänderungen ist ein Reload beziehungsweise graceful-Neuladen möglich; die Befehle und Unterschiede stehen in [Abschnitt 15](#logs). Bei Änderungen an systemd-Units oder deren Drop-ins zuerst sudo -n systemctl daemon-reload ausführen.

sudo -n verhindert eine Passwortabfrage. Der Neustart benötigt eine passende Freigabe für admindwh ohne Passwort. Meldet sudo, dass ein Passwort erforderlich oder der Befehl nicht erlaubt ist, wurde durch diesen Befehl kein Neustart ausgeführt; die Administration muss die Freigabe prüfen. Die erlaubten Befehle lassen sich mit sudo -n -l anzeigen.

    # Nachher: Status aller drei Dienste anzeigen
    systemctl --no-pager --full status dwh-tomcat-main.service dwh-apache-central.service dwh-apache-web.service

    # Bei Fehlern: Journal der letzten zehn Minuten prüfen
    journalctl --no-pager -u dwh-tomcat-main.service -u dwh-apache-central.service -u dwh-apache-web.service --since "10 minutes ago"

Die neu gestartete Unit muss active (running) anzeigen. Anschliessend /isalive über den passenden HTTPS-Einstieg und die betroffene Anwendung fachlich testen; ein erfolgreicher Healthcheck allein bestätigt keine Datenbank- oder Tlog-Backendfunktion.

<a id="konfiguration"></a>

## 9. Massgebliche Konfigurationen

| Komponente / Wrapper | Produktion | Qual |
| --- | --- | --- |
| Apache zentral / apache-central | /opt/dwh/software/apache/conf/httpd.conf <br> /opt/dwh/software/apache/conf/extra/httpd-vhosts.conf | /opt/dwh/software/apache/conf/httpd.conf <br> /opt/dwh/software/apache/conf/extra/httpd-vhosts.conf |
| Apache Web / apache-web | /opt/dwh/software/apache/web/prod/conf/httpd.conf <br> .../extra/{httpd-vhosts,applications,arts,nab-zmv,com,tlog,local-https}.conf | /opt/dwh/software/apache/web/qual/conf/httpd.conf <br> .../extra/{httpd-vhosts,nab-zmv,com,tlog,local-https}.conf |
| PHP-FPM / php-fpm-web | /opt/dwh/software/php-fpm/web/prod/conf/php-fpm.conf <br> .../conf/php.ini <br> .../conf/php-fpm.d/{web,cunb,nab,zmv,com}.conf | /opt/dwh/software/php-fpm/web/qual/conf/php-fpm.conf <br> .../conf/php.ini <br> .../conf/php-fpm.d/{web,cunb,nab,zmv,com}.conf |
| Tomcat / tomcat-main | /opt/dwh/software/m10_apache-tomcat-7.0.27/conf/server.xml <br> .../conf/context.xml <br> .../conf/logging.properties <br> .../conf/Catalina/localhost/{ROOT,KUF}.xml | /opt/dwh/software/m10_apache-tomcat-7.0.27/conf/server.xml <br> .../conf/context.xml <br> .../conf/logging.properties <br> .../conf/Catalina/localhost/{ROOT,KUF-EDU}.xml |
| Tlog-JVM-Einstellungen | /etc/systemd/system/dwh-tomcat-main.service.d/tlog-t02-test.conf | /etc/systemd/system/dwh-tomcat-main.service.d/qual.conf |
| Webzugriffsregeln | /opt/dwh/bin/apply-web-tls-access <br> /etc/systemd/system/dwh-web-tls-access.service <br> .../dwh-apache-central.service.d/f5-apache-2280.conf | Apache-Quellfreigabe in Qual-VHost-Konfiguration |
| PHP AppArmor | /etc/apparmor.d/php-fpm <br> /etc/apparmor.d/local/php-fpm | /etc/apparmor.d/php-fpm <br> /etc/apparmor.d/local/php-fpm |

Die Schreibweise .../extra bezieht sich auf das conf-Verzeichnis der genannten Apache-Instanz. Der Qual-Dateiname local-https.conf bezeichnet die übernommene Routendatei; er aktiviert dort keinen HTTPS-Listener. tlog-t02-test.conf ist trotz seines Namens der aktive produktive Tlog-Drop-in.

| Anwendung | Private Datei / Ort | Relevante Schlüsselnamen |
| --- | --- | --- |
| CUNB | /opt/dwh/etc/cunb/config.json | login_username/login_password_hash; app_key; db_username/db_password; mail_from; smtp_username/smtp_password; Freigabeflags |
| NAB / ZMV | /opt/dwh/etc/{nab,zmv}/config.json | database.tdDsn/tdLogin/tdPassword/db/instanz; ldap.url/ca_file/bind_dn/bind_password/group_dn; api.available beziehungsweise database_writes_enabled |
| getData | /opt/dwh/etc/com/config.json | database.odbc_dsn/odbc_login/odbc_password/proddb/viewdb; clients.<sId> / Shared Secret |
| ODBC | /opt/dwh/etc/{cunb,nab,zmv,com}/{odbc.ini,odbcinst.ini} | DSN, DBCName, CharacterSet und Driver |
| KUF | JNDI-Kontext KUF.xml beziehungsweise KUF-EDU.xml | jdbc/MySQL; JDBC-url, username, password; VERIFY_IDENTITY |
| Tlog | /opt/dwh/etc/tlog/ und Tomcat-Drop-in | tlog.backend.endpoint, Truststore und XML-Verarbeitung; WS-Credentials kommen mit dem Aufruf |
| AJP / Shutdown | /opt/dwh/etc/web-services/ajp-secrets.env <br> /opt/dwh/etc/tlog/apache-ajp.conf | Private interne Secrets; niemals als Konfigurationsauszug weitergeben |

Diese Referenz enthält Pfade, Kontonamen und Einstellungsnamen, keine Kennwortwerte, Shared Secrets oder privaten Schlüssel. Credentials werden ausschliesslich in den geschützten Dateien gepflegt.

<a id="php"></a>

## 10. PHP-FPM und Anwendungseinstellungen

| FPM-Pool / Socket | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| web.conf | /opt/dwh/software/php-fpm/web/prod/run/php-fpm.sock | /opt/dwh/software/php-fpm/web/prod/run/php-fpm.sock | /opt/dwh/software/php-fpm/web/qual/run/php-fpm.sock |
| cunb.conf | /opt/dwh/var/cunb/run/cunb.sock | /opt/dwh/var/cunb/run/cunb.sock | /opt/dwh/var/cunb/run/cunb.sock |
| nab.conf | /opt/dwh/var/nab/run/nab.sock | /opt/dwh/var/nab/run/nab.sock | /opt/dwh/var/nab/run/nab.sock |
| zmv.conf | /opt/dwh/var/zmv/run/zmv.sock | /opt/dwh/var/zmv/run/zmv.sock | /opt/dwh/var/zmv/run/zmv.sock |
| com.conf | /opt/dwh/var/com/run/com.sock | /opt/dwh/var/com/run/com.sock | /opt/dwh/var/com/run/com.sock |

CUNB, NAB, ZMV und getData verwenden eigene PHP-FPM-Pools. Der Pool web dient der technischen Diagnose. Alle inventarisierten Pools verwenden pm=ondemand, pm.max_children=2 und Unix-Sockets mit Modus 0600. Die aktiven Poolwerte haben Vorrang vor der globalen php.ini.

| php.ini-Einstellung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| allow_url_fopen | Off | Off | Off |
| allow_url_include | Off | Off | Off |
| disable_functions | exec,passthru,shell_exec,system,proc_open,popen,mail | exec,passthru,shell_exec,system,proc_open,popen,mail | exec,passthru,shell_exec,system,proc_open,popen,mail |
| display_errors | Off | Off | Off |
| expose_php | Off | Off | Off |
| log_errors | On | On | On |
| max_execution_time | 30 | 30 | 30 |
| memory_limit | 128M | 128M | 128M |
| opcache.enable | 0 | 0 | 0 |
| session.cookie_httponly | 1 | 1 | 1 |
| session.cookie_samesite | Lax | Lax | Lax |
| session.cookie_secure | 1 | 1 | 1 |

#### slapp053: ergänzende FPM-Poolwerte

    web.conf
    chdir=/opt/dwh/software/php-fpm/web/prod/probe
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=45s
    php_admin_value[open_basedir]=/opt/dwh/software/php-fpm/web/prod/probe:/opt/dwh/software/php-fpm/web/prod/sessions:/opt/dwh/software/php-fpm/web/prod/tmp

    cunb.conf
    chdir=/opt/dwhweb/htdocs/crm/cunb
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=45s
    php_admin_value[open_basedir]=/opt/dwh/software/cunb/dependencies/C05-20261016:/opt/dwhweb/htdocs/crm/cunb:/opt/dwh/etc/cunb:/opt/dwh/var/cunb

    nab.conf
    chdir=/opt/dwhweb/htdocs/crm/nab
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/crm/nab:/opt/dwh/var/nab:/opt/dwh/etc/nab:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=256M

    zmv.conf
    chdir=/opt/dwhweb/htdocs/crm/zmv
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/crm/zmv:/opt/dwh/var/zmv:/opt/dwh/etc/zmv:/opt/dwh/software/zmv/dependencies/Z01-20261019/vendor:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=512M

    com.conf
    chdir=/opt/dwhweb/htdocs/com/ws
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/com/ws:/opt/dwh/etc/com:/opt/dwh/var/com:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=256M

#### slapp072: ergänzende FPM-Poolwerte

    com.conf
    chdir=/opt/dwhweb/htdocs/com/ws
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/com/ws:/opt/dwh/etc/com:/opt/dwh/var/com:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=256M

    cunb.conf
    chdir=/opt/dwhweb/htdocs/crm/cunb
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=45s
    php_admin_value[open_basedir]=/opt/dwh/software/cunb/dependencies/C05-20261016:/opt/dwhweb/htdocs/crm/cunb:/opt/dwh/etc/cunb:/opt/dwh/var/cunb

    nab.conf
    chdir=/opt/dwhweb/htdocs/crm/nab
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/crm/nab:/opt/dwh/var/nab:/opt/dwh/etc/nab:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=256M

    web.conf
    chdir=/opt/dwh/software/php-fpm/web/prod/probe
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=45s
    php_admin_value[open_basedir]=/opt/dwh/software/php-fpm/web/prod/probe:/opt/dwh/software/php-fpm/web/prod/sessions:/opt/dwh/software/php-fpm/web/prod/tmp

    zmv.conf
    chdir=/opt/dwhweb/htdocs/crm/zmv
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/crm/zmv:/opt/dwh/var/zmv:/opt/dwh/etc/zmv:/opt/dwh/software/zmv/dependencies/Z01-20261019/vendor:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=512M

#### migzm922: ergänzende FPM-Poolwerte

    web.conf
    chdir=/opt/dwh/software/php-fpm/web/qual/probe
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=45s
    php_admin_value[open_basedir]=/opt/dwh/software/php-fpm/web/qual/probe:/opt/dwh/software/php-fpm/web/qual/sessions:/opt/dwh/software/php-fpm/web/qual/tmp

    zmv.conf
    chdir=/opt/dwhweb/htdocs/crm/zmv
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/crm/zmv:/opt/dwh/var/zmv:/opt/dwh/etc/zmv:/opt/dwh/software/zmv/dependencies/Z01-20261019/vendor:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=512M

    nab.conf
    chdir=/opt/dwhweb/htdocs/crm/nab
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/crm/nab:/opt/dwh/var/nab:/opt/dwh/etc/nab:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=256M

    com.conf
    chdir=/opt/dwhweb/htdocs/com/ws
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=90s
    php_admin_value[open_basedir]=/opt/dwhweb/htdocs/com/ws:/opt/dwh/etc/com:/opt/dwh/var/com:/opt/teradata/client/20.00
    php_admin_value[memory_limit]=256M

    cunb.conf
    chdir=/opt/dwhweb/htdocs/crm/cunb
    clear_env=yes
    security.limit_extensions=.php
    request_terminate_timeout=45s
    php_admin_value[open_basedir]=/opt/dwh/software/cunb/dependencies/C05-20261016:/opt/dwhweb/htdocs/crm/cunb:/opt/dwh/etc/cunb:/opt/dwh/var/cunb

| CUNB: Einstellung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| data_dir | /opt/dwh/var/cunb/outbox | /opt/dwh/var/cunb/outbox | /opt/dwh/var/cunb/outbox |
| database_writes_enabled | aktiv | aktiv | aktiv |
| db_username | crmmgb_loader | crmmgb_loader | crmx5_loader |
| mail_enabled | aktiv | aktiv | aktiv |
| mail_from | <support.cccrm@mgb.ch> | <support.cccrm@mgb.ch> | <support.cccrm@mgb.ch> |
| odbc_dsn | dbp | dbp | dbp |
| receipts_table | crmmgb_proddb.CumulusNotbeleg | crmmgb_proddb.CumulusNotbeleg | crmx5_proddb.CumulusNotbeleg |
| sftp_enabled | inaktiv | inaktiv | inaktiv |
| state_db | /opt/dwh/var/cunb/state/state.sqlite | /opt/dwh/var/cunb/state/state.sqlite | /opt/dwh/var/cunb/state/state.sqlite |
| stores_table | crmmgb_tdstviews.ProfitKSTCRM | crmmgb_tdstviews.ProfitKSTCRM | crmx5_tdstviews.ProfitKSTCRM |

| NAB: Einstellung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| api.available | inaktiv | inaktiv | inaktiv |
| database.db | CRMmgb_CUMViews | CRMmgb_CUMViews | CRMx6_ProdDB |
| database.instanz | mgb | mgb | x6 |
| database.instanzList | {"x5": "TEST x5", "x6": "TEST x6", "mgb": ""} | {"x5": "TEST x5", "x6": "TEST x6", "mgb": ""} | {"x6": "CRMx6_ProdDB"} |
| database.tdDsn | dbp | dbp | dbp |
| database.tdLogin | CRMmgb_admin | CRMmgb_admin | crmx6_admin |
| ldap.ca_file | /opt/dwh/etc/nab/ca-bundle.pem | /opt/dwh/etc/nab/ca-bundle.pem | /opt/dwh/etc/nab/ca-bundle.pem |
| ldap.url | ldaps://dc.corp.ads.migros.ch:636 | ldaps://dc.corp.ads.migros.ch:636 | ldaps://dc.corp.ads.migros.ch:636 |

| ZMV: Einstellung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| database.db | CRMmgb_ProdDB | CRMmgb_ProdDB | CRMx6_ProdDB |
| database.instanz | mgb | mgb | x6 |
| database.instanzList | {"x6": "TEST ", "mgb": ""} | {"x6": "TEST ", "mgb": ""} | {"x6": "CRMx6_ProdDB"} |
| database.tdDsn | dbp | dbp | dbp |
| database.tdLogin | crmmgb_admin | crmmgb_admin | crmx6_admin |
| database_writes_enabled | aktiv | aktiv | aktiv |
| ldap.ca_file | /opt/dwh/etc/zmv/ca-bundle.pem | /opt/dwh/etc/zmv/ca-bundle.pem | /opt/dwh/etc/zmv/ca-bundle.pem |
| ldap.url | ldaps://dc.corp.ads.migros.ch:636 | ldaps://dc.corp.ads.migros.ch:636 | ldaps://dc.corp.ads.migros.ch:636 |

| COM: Einstellung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| database.odbc_dsn | dbp | dbp | QUAL_UNCONFIGURED |
| database.odbc_login | TBIMGB_ADMINDWH | TBIMGB_ADMINDWH | |
| database.proddb | TBImgb_ProdDB | TBImgb_ProdDB | |
| database.viewdb | CRMx5_ProdDB | CRMx5_ProdDB | |

NAB/ZMV führen die Zeichenkonvertierung passend zum bisherigen HTML-Ausgabeformat durch; Teradata-ODBC liest UTF8. getData behält bewusst text/html mit ISO-8859-1 und XML-Inhalt bei. Encoding und Content-Type nicht unabhängig voneinander ändern, da bestehende Konsumenten diese Ausgabe erwarten.

<a id="backends"></a>

## 11. Datenbanken, LDAP und Tlog-Backend

| Verbindung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| Teradata: DSN / Host | dbp / teradata.dc.migros.ch | dbp / teradata.dc.migros.ch | dbp / tdunity.dc.migros.ch |
| CUNB | crmmgb_proddb.CumulusNotbeleg <br> Filialen: crmmgb_tdstviews.ProfitKSTCRM <br> Konto: crmmgb_loader | crmmgb_proddb.CumulusNotbeleg <br> Filialen: crmmgb_tdstviews.ProfitKSTCRM <br> Konto: crmmgb_loader | crmx5_proddb.CumulusNotbeleg <br> Filialen: crmx5_tdstviews.ProfitKSTCRM <br> Konto: crmx5_loader |
| NAB | CRMmgb_CUMViews <br> Instanz: mgb <br> Konto: CRMmgb_admin | CRMmgb_CUMViews <br> Instanz: mgb <br> Konto: CRMmgb_admin | CRMx6_ProdDB <br> Instanz: x6 <br> Konto: crmx6_admin |
| ZMV | CRMmgb_ProdDB <br> Instanz: mgb <br> Konto: crmmgb_admin <br> CUMViews: CRMmgb_CUMViews | CRMmgb_ProdDB <br> Instanz: mgb <br> Konto: crmmgb_admin <br> CUMViews: CRMmgb_CUMViews | CRMx6_ProdDB <br> Instanz: x6 <br> Konto: crmx6_admin <br> CUMViews: CRMx6_CUMViews |
| getData | TBImgb_ProdDB <br> CRMx5_ProdDB <br> Konto: TBIMGB_ADMINDWH | TBImgb_ProdDB <br> CRMx5_ProdDB <br> Konto: TBIMGB_ADMINDWH | Qual-Zuordnung offen; keine DB-Credentials aktiviert |
| KUF / MySQL | migzm87d.migros.ch:3306 <br> DB: kundenumsatz <br> Konto: kufprod_loader <br> sslMode=VERIFY_IDENTITY | migzm87d.migros.ch:3306 <br> DB: kundenumsatz <br> Konto: kufprod_loader <br> sslMode=VERIFY_IDENTITY | migzm88d.migros.ch:3306 <br> DB: kundenumsatzedu <br> Konto: kufedu_loader <br> sslMode=VERIFY_IDENTITY |
| NAB/ZMV LDAP | ldaps://dc.corp.ads.migros.ch:636 | ldaps://dc.corp.ads.migros.ch:636 | ldaps://dc.corp.ads.migros.ch:636 |
| Tlog / SOAP | <https://migzm772.dc.migros.ch:8443/DocumentService2009> | <https://migzm772.dc.migros.ch:8443/DocumentService2009> | <https://migzm773.dc.migros.ch:8443/DocumentService2009> <br> HTTPS-Anbindung und Java-Vertrauensanker aktiv |

Die Qual-Datenbanken werden anhand der Anwendungskonfiguration gewählt: CUNB verwendet x5, NAB/ZMV x6 und KUF kundenumsatzedu auf migzm88d. Der gemeinsame Teradata-Hostname allein bestimmt nicht die Umgebung. LDAP verwendet LDAPS 636 und die anwendungseigenen CA-Dateien.

> Qual-getData hat DSN QUAL_UNCONFIGURED, leere Schemazuordnungen und keine aktivierten Datenbank-Credentials. Qual-Tlog verwendet tlog.backend.endpoint mit HTTPS zu migzm773:8443 und einem eigenen Java-Truststore. HTTP-Backend-Adressen und unverschlüsselte getKundenBon-Aufrufe werden abgewiesen; kein HTTP-Fallback.

Tlog akzeptiert GET mit Query-Parametern sowie POST mit application/x-www-form-urlencoded. Pflichtfelder: user, password, date, storeid, term und trxnum. Einzelwerte URL-kodieren, insbesondere Sonderzeichen im Passwort. date wird von yyyy-MM-dd nach dd.MM.yyyy für das SOAP-Backend umgesetzt; storeid wird auf sieben Ziffern ergänzt. Doppelte, unbekannte und ungültige Parameter werden abgewiesen. POST enthält die Parameter im Body; zusätzliche Query-Parameter werden abgewiesen.

Produktives Tlog verwendet zertifikatsgeprüftes HTTPS zu migzm772. Der Truststore liegt unter /opt/dwh/etc/tlog/tls/T05-20261023/truststore.p12. Die Backend-Zertifikatskette ist unabhängig vom F5-Backendzertifikat der Slapps. Apache-/Tomcat-Access-Logs protokollieren bei Tlog keine Querywerte; GET-Credentials können weiterhin in Client-Historie und vorgelagerten Proxy-Logs vorkommen.

Das Qual-Bonbackend auf migzm773 ist seit 02.12.2026 per HTTPS 8443 aktiv. Der Zugriff von migzm922 wurde mit explizitem Zertifikatsvertrauen, Hostnamen- und Fingerprintprüfung bestätigt. Dies ist die Verbindung vom Qual-Tomcat zum SOAP-Backend und unabhängig von F5 → migzm922 auf HTTPS 2311/2280. Die dauerhafte wsq-tlog-v4-Anbindung ist eingerichtet. Java-/CXF-Initialisierung und öffentliche HTTPS-GET-/POST-Parameterprüfung sind erfolgreich; der fachliche Abruf eines echten Qual-Bons ist noch abzunehmen.

```mermaid
flowchart TD
 A[migzm922 · wsq-tlog-v4: Backend-Adresse und eigener Java-Truststore aktiv] -->|HTTPS 8443 mit Zertifikatsprüfung| B[Java-/CXF-Anbindung erfolgreich geprüft]
 B --> C[migzm773 · HAProxy / HTTPS]
 C --> D[migzm773.dc.migros.ch:8443/DocumentService2009]
 D --> E[Aktiv, eigener UUID-Supervisor und Cron-Autostart]
 E -->|HTTP ausschliesslich innerhalb von migzm773| F[127.0.0.1:8680 · DocumentService2009]
 F --> G[Bestehendes Qual-SOAP-Backend]
```

| Qual-Bonbackend auf migzm773 | Betriebsangabe |
| --- | --- |
| Hostname / IP | migzm773.dc.migros.ch / 164.14.222.173 |
| SOAP-Endpoint | <https://migzm773.dc.migros.ch:8443/DocumentService2009> |
| WSDL | <https://migzm773.dc.migros.ch:8443/DocumentService2009?wsdl> |
| Verarbeitung | HAProxy beendet TLS; feste Weiterleitung an 127.0.0.1:8680 auf demselben Server |
| Quell-IP-Freigabe | migzm922: 146.67.41.22/32; migzm773 selbst: 164.14.222.173/32 und 127.0.0.1/32 |
| Dienstwurzel | /home/dwh/artsdwh/.local/dwh-https-8443 |
| Konfiguration / Startprüfung | conf/haproxy.cfg / supervisor.py / manifest.json unter der Dienstwurzel |
| Dateisystemidentität | UUID 8eb08fa4-1057-4401-8559-6402c506e1f5 plus Inode und Eigentümer |
| Betrieb / Autostart | artsdwh; benutzereigener HAProxy 3.2.26; Cron @reboot und minütlicher Wiederanlauf |
| Zertifikat | tls/server.pem; selbst signiertes RSA3072-Serverzertifikat, SAN migzm773.dc.migros.ch, gültig bis 02.12.2027 |
| Vertrauensanker | tls/root-ca.pem enthält dasselbe öffentliche Serverzertifikat; keine Firmen-CA. Auf migzm922 im eigenen Java-Truststore enthalten. |
| Privater Schlüssel | tls/server.pem.key, artsdwh / 0600; ausschliesslich auf migzm773 |
| Zertifikatsfingerprint SHA256 | 46:14:79:F5:AA:04:27:2F:B8:C4:9A:69:82:AE:53:41:75:04:0B:59:24:6F:57:86:91:20:29:08:11:36:E7:74 |
| Log | log/runtime.log, begrenzt und mit Rotation; keine Query-, Auth- oder Boninhalte |

| Qual-Tlog-Konfiguration auf migzm922 | Pfad / Einstellung |
| --- | --- |
| Öffentlicher Webservice | <https://wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon> |
| Runtime-Environment | /opt/dwh/etc/tlog/qual-backend.env · admindwh:mdd / 0600 |
| Systemd-Anbindung | /etc/systemd/system/dwh-tomcat-main.service.d/tlog-https.conf · root:root / 0644; EnvironmentFile für die Runtime-Datei |
| Backend-Property | tlog.backend.endpoint=<https://migzm773.dc.migros.ch:8443/DocumentService2009> |
| Java-Truststore | /opt/dwh/etc/tlog/tls/qual-migzm773-20261202/truststore.p12 · PKCS12 · admindwh:mdd / 0600 |
| Öffentliches Serverzertifikat | /opt/dwh/etc/tlog/tls/qual-migzm773-20261202/migzm773.pem |
| Erhaltene Java-Vertrauensanker | 123 bisherige Zertifikate plus migzm773; insgesamt 124 |
| HTTPS-Pflicht | GetKundenBon.service weist HTTP vor der Parameterverarbeitung mit 403 ab. GET/POST über HTTPS bleiben verfügbar. Apache2311/2280 verwerfen Klartext-HTTP bereits am TLS-Eingang. |

Bei Änderungen an der Runtime-Environment-Datei oder am Java-Vertrauensanker den Qual-Tomcat kontrolliert mit sudo -n systemctl restart dwh-tomcat-main.service neu starten. Bei Änderungen am root-verwalteten Systemd-Drop-in zuvor sudo -n systemctl daemon-reload ausführen. Der eigene Truststore enthält eine Kopie der bisherigen Java-Vertrauensanker; bei CA-/Java-Aktualisierungen diese Kopie gezielt abgleichen. Ein neues selbst signiertes migzm773-Zertifikat muss als neuer beziehungsweise ersetzter Vertrauensanker geprüft und importiert werden.

#### migzm773: Dienstverwaltung und technischer HTTPS-Test als artsdwh

    /usr/bin/python3 -I /home/dwh/artsdwh/.local/dwh-https-8443/supervisor.py check

    # STOP unterbindet auch den Cron-Wiederanlauf:
    /usr/bin/python3 -I /home/dwh/artsdwh/.local/dwh-https-8443/supervisor.py stop

    # Wieder freigeben und starten:
    /usr/bin/python3 -I /home/dwh/artsdwh/.local/dwh-https-8443/supervisor.py resume

    curl --noproxy "*" --cacert /home/dwh/artsdwh/.local/dwh-https-8443/tls/root-ca.pem --fail --silent --show-error --output /dev/null --write-out "HTTP=%{http_code}\n" "https://migzm773.dc.migros.ch:8443/DocumentService2009?wsdl"

> migzm773: Vorübergehend genehmigte Ausnahme bis zum beantragten Sticky-Bit auf /home/dwh. Der Elternpfad ist 0777; ein Austausch des Cron-Skriptpfads vor dem Start bleibt lokal möglich. UUID-, Inode-, Eigentümer- und Hashprüfungen bleiben aktiv. Nach administrativem chmod +t /home/dwh die Ausnahme im Manifest kontrolliert schliessen. Das Zertifikat rechtzeitig vor 02.12.2027 erneuern und den Vertrauensanker auf migzm922 aktualisieren. Ein echter Serverneustart wurde nicht getestet.

<a id="kuf"></a>

## 12. KUF-Betrieb und Passwörter

Produktives KUF auf beiden Slapps verwendet dieselbe MySQL-Datenbank kundenumsatz auf migzm87d. KUF-EDU auf migzm922 verwendet kundenumsatzedu auf migzm88d. JDBC prüft Zertifikatskette und Hostname mit VERIFY_IDENTITY. Die Java-Laufzeit nutzt die hinterlegten vertrauenswürdigen CAs.

Produktionsbenutzer stehen in kundenumsatz.benutzer. Das Feld passwort ist VARCHAR(255); die Bestandswerte sind auf Argon2id umgestellt. Demo-Credentials und das produktive GoLive-Konvertierungswerkzeug sind nicht installiert. Profil, Passwort und lastLogin werden in der Datenbank gepflegt. INSERT/UPDATE für Umsätze und Frequenzen arbeiten regulär mit verarbeitungsCode=0 und werden gemeinsam in einer Transaktion gespeichert.

Argon2id verwendet Version 19, 65536 KiB Speicher, drei Durchläufe, Parallelität 1, 16 Byte Salt und 32 Byte Hash. Der vollständige PHC-String wird gespeichert. Das Passwortwerkzeug und die KUF-Profilpflege verlangen 16 bis 128 UTF-16-Codeeinheiten; Login mit bereits gehashten kürzeren Bestandswerten bleibt möglich.

    /opt/dwh/bin/kuf-password-hash

    # Bei direktem SSH-Aufruf ein interaktives Terminal anfordern:
    ssh -t admindwh@slapp053.dc.migros.ch /opt/dwh/bin/kuf-password-hash

Der Generator ist auf allen drei Servern vorhanden, fragt das Passwort zweimal verdeckt ab und schreibt selbst nicht in die Datenbank. Den ausgegebenen Hash über den autorisierten SQL-Client in die richtige Umgebung eintragen. Produktionsänderungen gelten sofort für beide Slapps.

    -- Produktion: Benutzer-ID und Hash durch eigene Werte ersetzen
    UPDATE kundenumsatz.benutzer SET passwort = '<ARGON2ID-HASH>' WHERE userId = '<BENUTZER-ID>';

    -- Qual verwendet stattdessen kundenumsatzedu.benutzer auf migzm88d.

Die Tomcat-JVM verwendet -Xms64m, -Xmx256m, -XX:MaxMetaspaceSize=128m und Europe/Zurich. Zwei gleichzeitige KUF-Hashberechnungen begrenzen den Speicherbedarf. autoDeploy=false und deployOnStartup=true: Änderungen am Java-Deployment werden durch einen kontrollierten Instanzneustart geladen.

KUF nutzt den Kalender in resources/js/kalender.js und resources/css/kalender.css, eingebunden in pages/kostenstelle.xhtml. Datumsformat: dd.MM.yyyy. Abmelden beendet die Sitzung und führt direkt zur Loginseite des jeweiligen Kontexts.

> Auf migzm922 ist /opt/dwh/bin/kuf-password-golive als gesondertes EDU-Konvertierungswerkzeug vorhanden. Es zielt auf kundenumsatzedu und wurde laut Installationsjournal nicht ausgeführt. Es ist kein Bestandteil des normalen Login-/Passwortbetriebs und darf nicht mit einer Produktionsumstellung verwechselt werden.

<a id="mail"></a>

## 13. Mailversand

| Mailweg / Einstellung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| CUNB-PIN-Mail | SMTP AUTH + obligatorisches STARTTLS / 587 | SMTP AUTH + obligatorisches STARTTLS / 587 | SMTP AUTH + obligatorisches STARTTLS / 587 |
| CUNB-Relay / Absender | smtp.migros.net:587 / <support.cccrm@mgb.ch> | smtp.migros.net:587 / <support.cccrm@mgb.ch> | smtp.migros.net:587 / <support.cccrm@mgb.ch> |
| CUNB-Credentials | /opt/dwh/etc/cunb/config.json | /opt/dwh/etc/cunb/config.json | /opt/dwh/etc/cunb/config.json |
| CUNB-CA | /opt/dwh/etc/cunb/smtp-ca-bundle.pem | /opt/dwh/etc/cunb/smtp-ca-bundle.pem | /opt/dwh/etc/cunb/smtp-ca-bundle.pem |
| relayhost | smtp.migros.net:587 | smtp.migros.net:587 | mxswitch.mgb.ch |
| smtp_tls_security_level | verify | verify | (nicht gesetzt) |
| smtp_sasl_auth_enable | yes | yes | no |
| smtp_sasl_password_maps | lmdb:/etc/postfix/sasl_passwd | lmdb:/etc/postfix/dwh-cunb-sasl-passwd, lmdb:/etc/postfix/sasl_passwd | (nicht gesetzt) |
| smtp_sender_dependent_authentication | no | yes | no |
| smtp_tls_CAfile | /var/lib/ca-certificates/ca-bundle.pem | /var/lib/ca-certificates/ca-bundle.pem | (nicht gesetzt) |
| smtp_tls_verify_cert_match | nexthop | nexthop | hostname |
| authorized_submit_users | root | root | static:anyone |

CUNB sendet direkt über PHPMailer; es durchläuft keine lokale Postfix-Queue. SMTP-Authentifizierung, STARTTLS sowie Zertifikats- und Hostnamenprüfung sind in der Mailklasse verpflichtend. Die Zugangsdaten liegen in der privaten config.json. Nach Erneuerung des System-CA-Bundles muss auch der verwendete CUNB-CA-Bundle aktuell gehalten werden.

Auf beiden Slapps hat Postfix keinen TCP-SMTP-Listener. Lokale sendmail-Einlieferung ist auf root für Systemmails beschränkt. Der Weitertransport verwendet SMTP AUTH und verpflichtendes STARTTLS mit Zertifikatsprüfung. SASL-Maps sind rootprivat; slapp072 besitzt zusätzlich die senderabhängige CUNB-Map.

> Auf migzm922 ist System-Postfix noch anders eingerichtet: Relay mxswitch.mgb.ch, smtp_sasl_auth_enable=no und kein festgelegter verpflichtender TLS-Modus. Die Zusicherung authentisierten Mailversands gilt dort für CUNB, nicht für Systemmails. Eine Umstellung des Qual-Postfix ist separat zu beauftragen.

<a id="tls"></a>

## 14. Zertifikate und Vertrauensanker

| TLS-Strecke | Zertifikat / Vertrauensanker | Verwendung |
| --- | --- | --- |
| Client → Produktions-F5 | Öffentliches Serverzertifikat und CA-Kette in der F5-Verwaltung | webdwh.migros.net:443; wsdwh.migros.net:8080 |
| F5 → Apache | /opt/dwh/etc/web-services/tls/f5-backend/cert.pem <br> Privatschlüssel: /opt/dwh/etc/web-services/tls/f5-backend/key.pem | Selbstsigniert je Host; Produktion HTTPS 2310/2280/2510, Qual HTTPS 2311/2280. Öffentliche Zertifikate als Backend-Vertrauensanker am F5; private Schlüssel bleiben auf dem Server. |
| Lokaler Slapp-Tomcat | Dieselben hosteigenen PEM-Dateien wie Apache | HTTPS 7027 nur für lokale Diagnose. |
| Tlog → migzm772 | /opt/dwh/etc/tlog/tls/T05-20261023/{root.pem,intermediate.pem,server.pem,truststore.p12} | Verifizierte HTTPS-Backendverbindung; Serverzertifikat bis 22.10.2028. |
| KUF → MySQL | Vertrauenswürdige Java-CA-Kette; JDBC VERIFY_IDENTITY | Produktiv migzm87d; Qual migzm88d. |
| PHP → LDAP / SMTP | /opt/dwh/etc/{nab,zmv}/ca-bundle.pem <br> /opt/dwh/etc/cunb/smtp-ca-bundle.pem | LDAPS beziehungsweise STARTTLS mit Zertifikatsprüfung. |

#### slapp053: Backend-Zertifikat

    subject=CN=webdwh.migros.net
    issuer=CN=webdwh.migros.net
    notBefore=Nov  4 13:27:41 2026 GMT
    notAfter=Nov  4 13:27:41 2027 GMT
    X509v3 Subject Alternative Name: 
        DNS:webdwh.migros.net, DNS:wsdwh.migros.net, DNS:slapp053.dc.migros.ch, DNS:localhost, IP Address:146.67.40.52, IP Address:127.0.0.1

#### slapp072: Backend-Zertifikat

    subject=CN=webdwh.migros.net
    issuer=CN=webdwh.migros.net
    notBefore=Nov  4 13:27:42 2026 GMT
    notAfter=Nov  4 13:27:42 2027 GMT
    X509v3 Subject Alternative Name: 
        DNS:webdwh.migros.net, DNS:wsdwh.migros.net, DNS:slapp072.dc.migros.ch, DNS:localhost, IP Address:146.67.40.57, IP Address:127.0.0.1

#### migzm922: Backend-Zertifikat

    subject=CN=migzm922.migros.ch
    issuer=CN=migzm922.migros.ch
    notBefore=Nov  9 16:17:22 2026 GMT
    notAfter=Dec 11 16:17:22 2027 GMT
    X509v3 Subject Alternative Name: 
        DNS:migzm922.migros.ch, DNS:migzm922, DNS:webdwhq.migros.net, DNS:wsdwhq.migros.net, DNS:localhost, IP Address:146.67.41.22, IP Address:127.0.0.1

Die Slapp-Backendzertifikate sind selbstsigniert, RSA 3072 / SHA256, gültig bis 4. November 2027. SANs enthalten webdwh, wsdwh, den jeweiligen Servernamen und seine IP sowie localhost/127.0.0.1. Schlüsselrechte: admindwh:mdd / 0600. Für F5 wird ein ServerSSL-Profil für die jeweilige HTTPS-Poolverbindung benötigt; Backendname/SNI muss zur Zertifikatsidentität passen. Die exakten F5-Profil- und Poolnamen werden von der F5-Administration verwaltet und wurden hier nicht inventarisiert.

Die Zertifikate sind je Host getrennt und müssen bei Erneuerung gemeinsam mit den F5-Vertrauensankern berücksichtigt werden. Öffentliche F5-Zertifikate und interne Backendzertifikate sind unabhängig. migzm922 verwendet RSA 3072 / SHA256, gültig bis 11. Dezember 2027. SANs enthalten migzm922.migros.ch, migzm922, webdwhq.migros.net, wsdwhq.migros.net, localhost sowie 146.67.41.22 und 127.0.0.1. Qual-Schlüsselrechte: admindwh:mdd / 0600. Beide Qual-Pools können migzm922.migros.ch als SNI und geprüften Zertifikatsnamen verwenden.

F5-Qual: öffentliche Zertifikatskopie im zentralen Workspace unter migzm922_F5_Backend_Zertifikat/cert.pem. Server-SSL-Profil mit verpflichtender Peer-Zertifikatsprüfung und diesem Vertrauensanker; HTTPS-Monitore auf 2311 /isalive mit Host webdwhq.migros.net und auf 2280 /isalive/ mit Host wsdwhq.migros.net, erwarteter Status 200. Öffentliche Frontendports bleiben 443 beziehungsweise 8080. Die öffentlichen HTTPS-Aufrufe sind geprüft; die konkreten Zertifikatsprüf- und Monitorprofile sind mit der F5-Administration zu bestätigen.

<a id="logs"></a>

## 15. Logs, Diagnose und Administration

| Logaufbewahrung auf beiden Slapps | Aktueller Stand |
| --- | --- |
| Apache und PHP/FPM | Eigene tägliche admindwh-Cronjobs mit Regeln unter /opt/dwh/software/logrotate/{apache2,apache2_web,php_fpm}: 30 Rotationen, gzip, delaycompress und neue Dateien 0600. Apache/FPM öffnen ihre Logs durch SIGUSR1 neu. |
| Tomcat-Konsole | Optionales catalina.out der migrierten Hauptinstanz: Regel tomcat7 mit copytruncate und 30 Rotationen. Der aktuelle systemd-Betrieb schreibt die Konsolenausgabe ins Journal; catalina.out fehlt und wird daher übersprungen. |
| Datierte Tomcat-Logs | Geschlossene Catalina-/Access-Logs ab zwei vollen Tagen werden einzeln gzip-archiviert; Archive nach mehr als 60 vollen Tagen entfernt. Aktive Dateien werden ausgelassen. Bestehendes JULI maxDays=14 bleibt für unkomprimierte Catalina-Logs erhalten. |
| Jobstatus und Sperre | /opt/dwh/var/logreorganisation/{apache2,apache2_web,tomcat7,php_fpm,archive}.json; success=true/false und Zeit des letzten Laufs. Gemeinsame operation.lock verhindert parallele Verarbeitung. |
| System-Logrotate | logrotate.timer bleibt für Systemlogs aktiv. DWH-Jobs laufen separat unter admindwh, mit privaten Statusdateien; keine zusätzliche sudo- oder Systemunit-Installation nötig. |

| Tägliche Cronzeit auf beiden Slapps | Job / Umfang |
| --- | --- |
| 00:01 | run_logrotate.py apache2: zentraler Apache, Access-/Error-Log. |
| 00:03 | run_logrotate.py tomcat7: optionales catalina.out der Hauptinstanz. |
| 00:05 | run_logrotate.py apache2_web: Web-Apache prod, Access-/Error-Log. |
| 00:06 | run_logrotate.py php_fpm: FPM-Master/Diagnosepool und CUNB/NAB/ZMV/COM-Poollogs. |
| 04:10 | /opt/dwh/software/itcumulus/itc/logfilesreorg_start.sh: datierte Logs der migrierten Tomcat-Hauptinstanz. |

Logreorganisation auf beiden Slapps aktiviert und erstmals erfolgreich ausgeführt am 10.11.2026. Zeiten gelten in der Serverzeitzone Europe/Zurich. Cron-Mails sind mit MAILTO="" abgeschaltet; Fehler stehen in den privaten JSON-Statusdateien. Regeln und Programme sind auf beiden Hosts bytegleich. Die Pfadliste steht unter /opt/dwh/software/itcumulus/itc/logfilesreorg_list.cfg. Alte Tomcat-6-, CUDI-, ARTS-, BISOL- und Servercheck-Pfade sind ausgeschlossen. Diese Einrichtung umfasst keine Änderung der Qual-Logrotation.

    # Als admindwh auf einem Slapp: aktive Jobs und letzten Status prüfen
    crontab -l
    cat /opt/dwh/var/logreorganisation/*.json

    # Trockenlauf, ohne Logrotation oder Archivlöschung
    /usr/bin/python3 /opt/dwh/software/logrotate/run_logrotate.py apache2 --dry-run
    /opt/dwh/software/itcumulus/itc/logfilesreorg_start.sh --dry-run

| Bereich | Pfad / Befehl |
| --- | --- |
| Zentraler Apache | /opt/dwh/log/apache/{access_log,error_log} |
| Web-Apache | /opt/dwh/log/apache/web/{prod \| qual}/{access_log,error_log} |
| FPM-Master / Diagnosepool | /opt/dwh/log/php-fpm/web/{prod \| qual}/{fpm-error.log,fpm-access.log,php-error.log} |
| Anwendungs-PHP/FPM | /opt/dwh/var/{cunb,nab,zmv,com}/log/{access.log,php-error.log} |
| Tomcat | /opt/dwh/log/apache-tomcat-7.0.27/{catalina.<Datum>.log,localhost_access_log.*} |
| Systemd / Postfix | journalctl -u dwh-<dienst>.service; journalctl -u postfix.service; postqueue -p |
| Sessions / Temp | /opt/dwh/var/{cunb,nab,zmv}/sessions; /opt/dwh/var/{cunb,nab,zmv,com}/tmp |
| CUNB-Zustand / Outbox | /opt/dwh/var/cunb/state/state.sqlite; /opt/dwh/var/cunb/outbox |
| ZMV-Exporte | /opt/dwh/var/zmv/exports |

Zur Diagnose zuerst den betroffenen Apache, anschliessend den FPM-Pool beziehungsweise Tomcat und zuletzt die Backendverbindung prüfen. Ein erfolgreicher isalive-Check beweist die Erreichbarkeit des statischen Apache-Einstiegs; er prüft keine Datenbankabfrage und keinen Bonabruf.

| NAB-Anmeldediagnose | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| Differenzierte Ereignisse | Aktiv: NAB_AUTH JSON in /opt/dwh/var/nab/log/php-error.log | Aktiv: identische NAB_AUTH JSON-Ereignisse in /opt/dwh/var/nab/log/php-error.log. | Keine zusätzliche Anmeldediagnose im Rahmen dieses Auftrags aktiviert. |
| Request-ID | X-NAB-Request-Id im HTTP-Response; identisch zum request_id-Feld im Log. | X-NAB-Request-Id im HTTP-Response; identisch zum request_id-Feld im Log. | Keine entsprechende Ergänzung. |

NAB protokolliert bei aktivierter Anmeldediagnose Dienstkonto-Bind, Benutzersuche, Trefferanzahl, direkte AD-Gruppenberechtigung, persönlichen Benutzer-Bind, Anmeldelimit, Session/CSRF und Logout. Bekannte AD-Untercodes unterscheiden falsches Passwort, abgelaufenes Passwort, gesperrtes oder deaktiviertes Konto. Neue Diagnoseereignisse enthalten keine Benutzernamen, Passwörter, Cookies oder rohen AD-Meldungen. Für die Fehlerzuordnung die Request-ID der Login-POST-Antwort auf beiden Backends suchen. HTTP 200 allein belegt keine erfolgreiche Anmeldung.

| NAB-AD-Zuordnung | slapp053 | slapp072 | migzm922 |
| --- | --- | --- | --- |
| Aktive Suchbereiche | ldap.bases: OU=MGB und OU=MSMAG; beide unter OU=Users,OU=Accounts,OU=M-Workplace,DC=corp,DC=ADS,DC=Migros,DC=ch | ldap.bases: OU=MGB und OU=MSMAG; identischer Suchbereich wie slapp053. | Bestehende Qual-Konfiguration; keine Sucherweiterung in diesem Auftrag. |
| Konfiguration | /opt/dwh/etc/nab/config.json: ldap.bases; ldap.base als bisheriger MGB-Wert erhalten. | /opt/dwh/etc/nab/config.json: ldap.bases; ldap.base als bisheriger MGB-Wert erhalten. | /opt/dwh/etc/nab/config.json |

NAB sucht weiterhin über das AD-Attribut mail. Genau ein eindeutiger Benutzer, direkte Mitgliedschaft in der konfigurierten Gruppe grpmra34S und erfolgreicher persönlicher Passwort-Bind sind erforderlich. Die Suche in mehreren OUs fasst die Treffer zusammen; Mehrdeutigkeit und Fehler eines Suchbereichs führen zur Ablehnung beziehungsweise Fehlerbehandlung. Bei matches=0 die E-Mail-Adresse und die Zugehörigkeit zu einem aktiven Suchbereich prüfen. Die neuen Logs zeigen ldap_search_mgb_started/complete, ldap_search_msmag_started/complete und ldap_search_complete mit der Gesamtzahl.

#### NAB: Anmeldetest und Logzuordnung als admindwh

    /usr/bin/python3 /opt/dwh/bin/nab-login-test

    # Aktuelle Anmeldeereignisse
    rg "NAB_AUTH " /opt/dwh/var/nab/log/php-error.log

    # ID aus X-NAB-Request-Id der fehlgeschlagenen Login-POST-Antwort einsetzen
    rg -F "REQUEST_ID_AUS_DEM_RESPONSE_HEADER" /opt/dwh/var/nab/log/php-error.log

    systemctl status dwh-apache-central dwh-apache-web dwh-php-fpm-web dwh-tomcat-main
    ss -ltn

    # Konfigurationstests als admindwh
    /opt/dwh/bin/apache-central test
    /opt/dwh/bin/apache-web test
    /opt/dwh/bin/php-fpm-web test
    /opt/dwh/bin/tomcat-main test

    journalctl -u dwh-apache-web.service -u dwh-php-fpm-web.service -u dwh-tomcat-main.service --since "30 minutes ago"
    tail -n 100 /opt/dwh/var/nab/log/php-error.log
    postqueue -p

    # Nur Slapps: persistente Zugriffsregeln lesend prüfen
    sudo iptables -S DWH_F5_IN
    sudo iptables -S DWH_WEB_TLS

Vor einer kontrollierten Apache-/FPM-Änderung den passenden Konfigurationstest als admindwh durchführen. Den Web-Apache anschliessend mit sudo systemctl reload dwh-apache-web laden. Die zentralen Apache-Units auf den Slapps und in Qual haben kein ExecReload: nach erfolgreichem Test sudo systemctl kill --kill-who=main --signal=USR1 dwh-apache-central.service für Apache graceful verwenden. PHP-FPM kann mit sudo systemctl reload dwh-php-fpm-web geladen werden. Java-Deployments benötigen einen abgestimmten sudo systemctl restart dwh-tomcat-main; dabei gehen hostlokale Sitzungen verloren. Für systemd-Dateiänderungen zusätzlich sudo systemctl daemon-reload ausführen. Beim Betrieb zweier Produktionsbackends die F5-Poolsteuerung mit der Administration abstimmen.

| Symptom | Einordnung / nächster Schritt |
| --- | --- |
| HTTP 403 Forbidden | Socket-Quelle, Apache-VHost-/Route-/Methodenfreigabe und Zielport prüfen. |
| Öffentlich HTTP 503 | F5-Node-/Poolstatus, HTTPS-Healthcheck /isalive und freigegebenen ICMP-Node-Monitor prüfen. |
| HTTP 502 | Apache-Proxyfehler, lokales AJP und Tomcat sowie Tlog-Backend/TLS prüfen. |
| Tlog HTTP 400 ohne Parameter | Erwartete Parameterprüfung; user/password/date/storeid/term/trxnum korrekt und URL-kodiert übergeben. |
| Tlog-Kontextstamm HTTP 404 | Keine Kontextstartseite: Produktion /ws-tlog-v4/, Qual /wsq-tlog-v4/. Healthcheck: /isalive/; erfolgreicher Bonabruf über getKundenBon liefert HTTP 200. |
| getData 10000 | Authentifizierung / Tageshash prüfen. |
| getData 10001 | Datenbankverbindung und DSN/Zugang prüfen. |
| getData 10002 | SQL-Fehler; angeforderte Auswertung und PHP-App-Log prüfen. |
| CUNB-PIN-Mail fehlt | CUNB-Mailklasse, AUTH/STARTTLS, Send-As-Berechtigung und App-Log prüfen; keine lokale Postfix-Queue beteiligt. |
| Qual-Login verliert Session | HTTPS-Frontend oder HTTPS-Apache-Tunnel sowie Secure-Cookie-Verhalten prüfen. |
| HTTP 400: plain HTTP to SSL-enabled server port | Backend verwendet HTTPS; F5-Server-SSL-Profil und HTTPS-Monitore aktivieren. Klartext-HTTP bleibt gesperrt. |

<a id="status"></a>

## 16. Nachgewiesener Stand und Qual-Abschluss

Die folgende öffentliche Produktionsprüfung vom 9. November 2026, 11:25 MEZ, verwendete gültiges TLS und keine Zugangsdaten oder fachlichen Parameter. Felix hat die Erreichbarkeit anschliessend bestätigt. Die Anwendungseinstiege sind erreichbar; diese Probe ersetzt keine erneute vollständige Fachprüfung.

| Produktion: geprüfter Endpoint | Ergebnis | Bedeutung |
| --- | --- | --- |
| <https://webdwh.migros.net/isalive> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://webdwh.migros.net/zmv/> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://webdwh.migros.net/nab/> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://webdwh.migros.net/KUF/login.jsf> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://webdwh.migros.net/cunb/> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://webdwh.migros.net/com/ws/getData.php> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://wsdwh.migros.net:8080/isalive/> | HTTP 200 | Einstieg / Healthcheck erreichbar; getData ohne Parameter prüft keine Auswertung |
| <https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon> | HTTP 400 | Erwartete Parameterprüfung |

Zusätzliche öffentliche Tlog-Prüfung vom 10. November 2026: beide F5-Frontends mit gültiger Zertifikatsprüfung; ohne Zugangsdaten oder fachliche Parameter. Die Apache-Konfigurationen auf beiden Slapps stimmen nach Normalisierung der jeweiligen Server-IP überein.

| Produktion: Kontextprüfung | Ergebnis |
| --- | --- |
| <https://wsdwh.migros.net:8080/ws-tlog-v4> | HTTP 302 |
| <https://wsdwh.migros.net:8080/ws-tlog-v4/> | HTTP 404 |
| <https://wsdwh.migros.net:8080/ws-tlog-v4/getKundenBon> | HTTP 400 |
| <https://wsdwh.migros.net:8080/isalive/> | HTTP 200 |
| <https://webdwh.migros.net/ws-tlog-v4> | HTTP 302 |
| <https://webdwh.migros.net/ws-tlog-v4/> | HTTP 404 |
| <https://webdwh.migros.net/ws-tlog-v4/getKundenBon> | HTTP 400 |
| <https://webdwh.migros.net/isalive/> | HTTP 200 |

KUF ist fachlich getestet und im regulären Status-0-Betrieb; die Passwortkonvertierung ist abgeschlossen. CUNB-PIN und Buchung wurden auf beiden Slapps bestätigt. NAB/ZMV sind auf slapp053 fachlich abgenommen; auf slapp072 wurden die Funktionen als soweit in Ordnung bestätigt. Der zusätzlich angekündigte Sonderzeichen-Nachtest auf slapp072 ist noch nicht ausdrücklich abgeschlossen. Für diese Dokumentaktualisierung wurden keine neuen Buchungen, DB-Schreibtests oder Mailtests ausgelöst.

Am 17.11.2026 wurden beide Slapps zusätzlich lokal geprüft: isalive, CUNB, NAB, ZMV, KUF und getData-Einstieg liefern HTTP 200; Tlog ohne Pflichtparameter liefert die erwartete Antwort 400. Apache-, PHP-FPM- und Tomcat-Konfigurationstests sind erfolgreich. Die aktuelle NAB-Suche und Anmeldediagnose sind auf beiden Hosts identisch; die zusätzliche KUF-Wsdwh-Route ist auf beiden aktiv und öffentlich über F5 geprüft. Ein neuer persönlicher NAB-/KUF-Login oder fachlicher Schreibtest war nicht Bestandteil dieser Bereitstellungsprüfung.

ARTS ist auf beiden Slapps als eigener HTTPS2510-VHost mit gleicher Konfiguration nach Normalisierung der jeweiligen IP eingerichtet. HTTPS, HTTP-302-Weiterleitung, unveränderte Parameterübergabe und Zugriffsbeschränkungen wurden in isolierten Netzwerkumgebungen geprüft; die aktiven Listener an den Server-IPs sind bestätigt. Die bestehenden Dienste und Routen bleiben verfügbar. Offen bleibt die F5-Zuordnung von artsweb.migros.net auf die Slapps per HTTPS 2510; ein echter Aufruf aus dem F5-Netz wurde bei dieser Einrichtung nicht ausgeführt.

Qual-HTTPS auf 2311/2280 ist lokal mit geprüftem Zertifikat erreichbar; TLS 1.2/1.3 erlaubt, TLS 1.0/1.1 abgewiesen, Klartext-HTTP 400 und Nicht-F5-Quellen 403. Öffentliche Qual-Kontextprüfung am 10.11.2026 um 10:22 MEZ: beide Frontends mit gültigem TLS und ohne fachliche Parameter erfolgreich. Der Kontextstamm ist keine Startseite; die Servlet-Parameterprüfung und der Healthcheck sind erreichbar.

| Qual: öffentlicher Endpoint | Aktuelle Antwort |
| --- | --- |
| <https://wsdwhq.migros.net:8080/wsq-tlog-v4> | HTTP 302 |
| <https://wsdwhq.migros.net:8080/wsq-tlog-v4/> | HTTP 404 |
| <https://wsdwhq.migros.net:8080/wsq-tlog-v4/getKundenBon> | HTTP 400 |
| <https://wsdwhq.migros.net:8080/isalive/> | HTTP 200 |
| <https://webdwhq.migros.net/wsq-tlog-v4> | HTTP 302 |
| <https://webdwhq.migros.net/wsq-tlog-v4/> | HTTP 404 |
| <https://webdwhq.migros.net/wsq-tlog-v4/getKundenBon> | HTTP 400 |
| <https://webdwhq.migros.net/isalive/> | HTTP 200 |

| Qual: noch zu vervollständigen | Konkreter Abschluss |
| --- | --- |
| getData | Qual-Schema, Konto und Credentials in /opt/dwh/etc/com/config.json festlegen; KundenFrequenz testen. |
| Tlog | HTTPS-Backend, eigener Java-Truststore und HTTPS-Pflicht sind eingerichtet und technisch geprüft. Fachlichen Abruf eines echten Qual-Bons mit gültigen Zugangsdaten und Bondaten testen. |
| Qual-F5 / HTTPS-Sessions | Konkrete F5-Zertifikatsprüf- und HTTPS-Monitorprofile mit Administration bestätigen; neue Browseranmeldungen und Sessionverhalten testen. Öffentliche Kontext- und Healthcheck-Antworten funktionieren. |
| Fachliche Qual-Abnahme | CUNB-PIN/Buchung, NAB/ZMV inklusive Sonderzeichen sowie KUF-EDU Login/Erfassung prüfen. |
| Qual-Systemmail | Bei gefordertem authentisiertem Systemmailversand Postfix separat auf SMTP AUTH + verpflichtendes STARTTLS umstellen. |

<a id="sicherungen"></a>

## 17. Sicherungen und Dokumentationsablage

| Ort | Inhalt |
| --- | --- |
| slapp053:/opt/dwh/originalquellen/ | Original-Anwendungssourcen für Vergleich/Diff; ausserhalb des Webroots. |
| migzm922:/opt/dwh/data/backup_migzm920/nicht_migriert_20261102T135217Z | Archiv der nicht migrierten migzm920-Webservices mit Manifest, Metadaten und Readme. |
| migzm922:/opt/dwh/data/backup_migzm922/migrierte_ws_20261106T165640 | Sicherung des früheren Qual-Bestands der sieben Anwendungsgruppen. |
| migzm922:/opt/dwh/data/backup_migzm922/restbestaende_20261106 | Zusätzlich gesicherte frühere Serverbestände mit Archiv, Manifest, Readme und verschobenen Altbäumen unter relocated. |
| migzm922:/opt/dwh/etc/web-services/journal/Qual-Kandidat-2026-11-06 | Private Vergleichsablage: source.tar.gz und candidate-final.json für den Referenz-/Qual-Vergleich. Historische Kandidaten sind keine weiteren aktiven Anwendungen. |
| /opt/dwh/etc/web-services/journal/ | Private Installations-/Betriebsnachweise auf dem jeweiligen Server. |

Archive können Credentials enthalten und sind privat aufzubewahren. Die hier genannten Ablagen sind lokale Sicherungen beziehungsweise Vergleichsquellen; sie ersetzen kein externes Betriebssicherungskonzept. Unveränderte Wiederherstellung eines alten Webservice benötigt zusätzlich die Prüfung seiner Java-/PHP-Kompatibilität, Backendzuordnung und Zugriffskonfiguration.

Diese HTML-Datei ist die gemeinsame aktuelle Referenz für Produktion und Qual. Einzelne Ausführungsschritte stehen getrennt in Migrationsjournal_migzm920_slapp053, Migrationsjournal_slapp053_slapp072_2026-10-28 und Migrationsjournal_migzm922_Qual. Die zentrale Dokumentationsablage ist der Projektworkspace; die Anwendungen benötigen keine HTML-Berichtsdatei auf dem Server.

Originalformat: Standalone-HTML mit CSS, JavaScript, Suche, Serverfilter und Druckansicht. In dieser Markdown-Fassung sind die Inhalte statisch; die drei Ablaufgrafiken sind Mermaid-Diagramme. Technische Angaben: lesende Serverinventarisierung am 09.11.2026; öffentlicher Produktionsnachweis 11:25 MEZ. Tlog-Kontexte und öffentliche Antworten für Produktion und Qual zusätzlich am 10.11.2026 geprüft. Fachlicher Stand gemäss bestätigten Tests und separaten Installationsjournalen. Keine Zugangsdaten im Dokument.
