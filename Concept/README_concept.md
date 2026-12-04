# blunderCA
Mini-Projekt zum Einrichten einer eigenen Root-CA und eines zugehörigen Certbot zum Anfordern von Zertifikaten

## Zeitplan
- Planung
  - Montag + Dienstag
- Implementierung
  - Dienstag + Mittwoch
- Absicherung
  - Mittwoch + Donnerstag
- Präsentation
  - Donnerstag

Freitag: Puffer

## Konzept
Einrichtung einer idempotenten Lösung für einen einfachen Webserver, um den allgemeinen Ansatz zur Implementierung einer internen/persönlichen CA zu testen.

Die folgenden Tools werden verwendet:
- Ansible (Deployment)
  - Python (Webserver-Beispiel → :10000)
  - Docker (optional Podman)
  - Certbot (CSR, Renewal mit Hook)
  - step-CA (als Root-CA → :9000)

Als Challenge-Typ wird HTTP-01 verwendet, CSR und Response über ACME.  
Das `.crt` der Root-CA (step-CA) wird manuell verteilt.  
Das `.crt` der Root-CA (step-CA) wird

Der Informationsfluss sieht also ungefähr wie folgt aus:

User (vertraut der rootCA.crt) ↔ Webserver ← Zertifikat (Deployment-Hook) ← Certbot ↔ Root-CA

## Systemübersicht

<img width="972" height="582" alt="261130_prototype drawio" src="https://github.com/user-attachments/assets/8f80b923-743a-4842-9828-c0d5d2c0ec7e" />


## Assets / Schutzbedarfsfeststellung

Dev-System (Deployment + RootCA)
- Ansible deployCA.yml Deployment-Playbook
- Ansible deployACME.yml Deployment-Playbook
- config.yml
- secrets.yml
- inventory.ini
- User
- Root-User
- Docker-Daemon
  - Root-CA-User
  - privater Schlüssel (rootCA.crt)
  - rootCA.crt
  - CA-Zugangsdaten

Host-System 1 (Webserver)
- User
- Root-User
- Docker-Daemon
  - Container Certbot
    - Certbot-User
    - privater Schlüssel (webserver.crt)
    - webserver.crt
    - Certbot-Konfiguration
  - Container Webserver
    - Webserver-User
    - Webserver-Daten


--> Aufgrund der kurzen Zeit liegt der Fokus zunächst (und wahrscheinlich ausschließlich) auf dem Dev- und CA-System, welches die Root-CA bereitstellt und hostet.

### Schadensszenarien
- Finanzielle Verluste
  - niedrig (Es sind keine Produktions- oder geschäftskritischen Systeme beteiligt; die Wiederherstellung des Test-Labs würde höchstens minimalen Aufwand erfordern.)
- Reputationsverlust (negative interne und externe Wahrnehmung)
  - niedrig (Ein Ausfall oder eine Kompromittierung der Test-CA hätte praktisch keine externen Auswirkungen und nur geringe Folgen für das Projekt.)
- Verstoß gegen Gesetze, Vorschriften oder Verträge
  - niedrig (Keine Produktionsverträge oder Dienste, die regulatorischen Anforderungen unterliegen; dies wäre nur relevant, wenn tatsächliche persönliche oder geschäftliche Daten verwendet würden.)
- Beeinträchtigung der informationellen Selbstbestimmung
  - niedrig (Solange keine tatsächlichen personenbezogenen Daten verarbeitet werden, besteht praktisch kein Risiko eines solchen Schadens.)
- Beeinträchtigung der Aufgabenerfüllung
  - mittel (Der Verlust oder die Beschädigung der Root-CA könnte das gesamte ACME-Test-Setup unbrauchbar machen und die Neuerstellung der CA sowie aller zugehörigen Zertifikate erforderlich machen.)
- Beeinträchtigung der persönlichen Unversehrtheit
  - niedrig (Es werden keine Auswirkungen auf Gesundheit oder körperliche Sicherheit erwartet.)


### Feststellung pro Asset (nur RootCA)

| Asset | Vertraulichkeit | Integrität | Verfügbarkeit | Begründung |
| -------- | -------- | -------- | -------- | -------- |
| Ansible deployCA.yml Deployment-Playbook | normal | sehr hoch | normal | Definiert die vollständige Umgebung; Manipulation kann das Deployment kompromittieren, enthält selbst jedoch keine sensiblen Daten. |
| Ansible deployACME.yml Deployment-Playbook | normal | sehr hoch | normal | Definiert die vollständige Umgebung; Manipulation kann das Deployment kompromittieren, enthält selbst jedoch keine sensiblen Daten. |
| config.yml | normal | sehr hoch | normal | Enthält relevante Informationen, aber Secrets werden in der secrets.yml angegeben. |
| secrets.yml | sehr hoch | sehr hoch | normal | Enthält sensible Zugangsdaten und Konfigurationen; Offenlegung oder Manipulation kann die Umgebung kompromittieren, eine kontinuierliche Verfügbarkeit ist jedoch nicht erforderlich. |
| inventory.ini | normal | normal | normal | Nur localhost, daher möglicherweise überflüssig. |
| User | sehr hoch | sehr hoch | hoch | Ist Teil der sudo-Gruppe und kann daher das gesamte System verändern, darf nicht regelmäßig verwendet werden. |
| Root-User | sehr hoch | sehr hoch | normal | Wird nur aus Komfortgründen benötigt, da der User bereits Teil von sudo ist. |
| Docker-Daemon | hoch | sehr hoch | normal | Kontrolliert Container, Netzwerke und eingebundene Daten; eine Kompromittierung oder ein Ausfall betrifft die gesamte Umgebung. |
| Root-CA-User | sehr hoch | sehr hoch | normal | Kontrolliert die CA und sensibles Schlüsselmaterial; wird nach der Einrichtung nicht regelmäßig benötigt. |
| privater Schlüssel (rootCA.crt) | sehr hoch | sehr hoch | normal | Muss streng geheim und unverändert bleiben; wird für den Betrieb nicht regelmäßig benötigt. |
| rootCA.crt | normal | sehr hoch | normal | Öffentlicher Vertrauensanker; Manipulation zerstört das etablierte Vertrauen, während eine ständige Verfügbarkeit nicht erforderlich ist. |
| CA-Zugangsdaten | sehr hoch | sehr hoch | normal | Ermöglichen privilegierten CA-Zugriff und Konfiguration; werden während des Betriebs nicht regelmäßig benötigt. |
| GESAMT | sehr hoch | sehr hoch | normal | Maximumprinzip |


## Risikoanalyse

Die folgenden elementaren Gefährdungen werden als am relevantesten angesehen.

Wahrscheinlichkeit = Möglichkeit des Auftretens  
Auswirkung = Ausmaß der Auswirkungen (bezogen auf die Aufgabenerfüllung, da dies das wesentliche Schadensszenario war)

Beide werden von 1 (niedrig), normal (2), hoch (3), sehr hoch (4) auf Grundlage dieser Übersicht bewertet:

<img width="572" height="345" alt="Screenshot 2026-12-01 115239" src="https://github.com/user-attachments/assets/761f95c3-d8b6-4fd8-bc4c-680683d37cdd" />

--> Kein „sehr hoch“ (4), da dies weiterhin ein privates Projekt ohne größere Auswirkungen ist.

- G 0.14 Ausspähen von Informationen
  - Wahrscheinlichkeit: 1
  - Auswirkung: 3 (privater Schlüssel)
  - Ergebnis: 3
- G 0.15 Abhören
  - Wahrscheinlichkeit: 2 (Klasse)
  - Auswirkung: 2 (da TLS verwendet wird, außer bei der HTTP-01-Challenge)
  - Ergebnis: 4
- G 0.19 Offenlegung schützenswerter Informationen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3 (privater Schlüssel, aber privates Projekt)
  - Ergebnis: 5
- G 0.21 Manipulation von Hard- oder Software
  - Wahrscheinlichkeit: 3
  - Auswirkung: 3
  - Ergebnis: 6
- G 0.22 Manipulation von Informationen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3
  - Ergebnis: 5
- G 0.23 Unbefugtes Eindringen in IT-Systeme
  - Wahrscheinlichkeit: 3 (Klassenraum)
  - Auswirkung: 3
  - Ergebnis: 6
- G 0.28 Software-Schwachstellen oder -Fehler, lokale Firewall verwenden, Remote-Zugriff auf vorher festgelegte Systeme beschränken, physischen Zugriff im Klassenraum beschränken, unnötige Benutzerkonten entfernen
  - Wahrscheinlichkeit: 3 (wie PHP2shell, Java4shell, Android-Kernel-Schwachstellen, ... gezeigt haben, sind Wahrscheinlichkeit und Häufigkeit (mindestens) hoch)
  - Auswirkung: 3
  - Ergebnis: 6
- G 0.30 Unberechtigte Nutzung oder Administration von Geräten und Systemen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3
  - Ergebnis: 5
- G 0.31 Fehlerhafte Nutzung oder Administration von Geräten und Systemen
  - Wahrscheinlichkeit: 3 (ich bin es)
  - Auswirkung: 2 (privates Projekt)
  - Ergebnis: 5
- G 0.36 Identitätsdiebstahl
  - Wahrscheinlichkeit: 2 (Root-Zertifikat muss zuerst verteilt werden)
  - Auswirkung: 3 (CA-Spoofing)
  - Ergebnis: 5
- G 0.38 Missbrauch personenbezogener Daten
  - Wahrscheinlichkeit: 1
  - Auswirkung: 1 (nur Informationen wie Common Name (Hostname) und E-Mail-Adresse im CSR)
  - Ergebnis: 1
- G 0.39 Schadprogramme
  - Wahrscheinlichkeit: 2 (Ich werde Frameworks aus dem Internet wie step-ca, Certbot, ... verwenden)
  - Auswirkung: 3
  - Ergebnis: 5
- G 0.46 Verlust der Integrität schützenswerter Informationen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3 (z. B. privater Schlüssel)
  - Ergebnis: 5
 
Die Gefährdungen mit dem höchsten Ergebnisfaktor (6) werden priorisiert behandelt. Ausgehend von der Kreuzreferenztabelle des BSI werden die Maßnahmen welche auf die Gefährdungen G21, G23 und G28 Anwendung finden priorisiert.

Folgend die entsprechende Übersicht/ Kreuzreferenztabelle:

| SYS.1.1 | Name | G 0.14 | G 0.16 | G 0.19 | G 0.21 | G 0.22 | G 0.23 | G 0.28 | G 0.30 | G 0.31 | G 0.39 | G 0.46 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SYS.1.1.A1 | Zugriffsschutz und Nutzung |  | X |  | X |  |  |  |  |  |  |  |
| SYS.1.1.A2 | Authentisierung an Servern | X |  | X |  | X |  |  | X |  |  |  |
| SYS.1.1.A5 | Schutz von Schnittstellen |  |  |  | X |  | X |  |  |  |  |  |
| SYS.1.1.A6 | Deaktivierung nicht benötigter Dienste | X |  | X |  |  | X |  |  |  |  |  |
| SYS.1.1.A9 | Einsatz von Virenschutz-Programmen auf Servern |  |  |  |  |  |  |  |  |  | X |  |
| SYS.1.1.A11 | Festlegung einer Sicherheitsrichtlinie für Server |  |  |  |  |  |  |  |  | X |  |  |
| SYS.1.1.A16 | Sichere Installation und Grundkonfiguration von Servern |  |  |  |  |  |  | X |  |  |  |  |
| SYS.1.1.A19 | Einrichtung lokaler Paketfilter | X |  | X |  |  | X |  |  |  |  |  |
| SYS.1.1.A21 | Betriebsdokumentation für Server |  |  |  |  | X |  |  |  |  |  |  |
| SYS.1.1.A25 | Geregelte Außerbetriebnahme eines Servers |  |  | X |  |  |  |  |  | X |  |  |
| SYS.1.1.A27 | Hostbasierte Angriffserkennung |  |  |  | X | X | X |  | X |  |  |  |
| SYS.1.1.A30 | Ein Dienst pro Server |  |  |  |  |  |  | X |  |  |  |  |
| SYS.1.1.A31 | Einsatz von Ausführungskontrolle |  |  |  |  |  | X |  |  |  | X |  |
| SYS.1.1.A33 | Aktive Verwaltung der Wurzelzertifikate | X |  |  |  |  | X |  |  |  |  |  |
| SYS.1.1.A34 | Festplattenverschlüsselung | X |  | X |  | X |  |  |  |  |  | X |
| SYS.1.1.A35 | Erstellung und Pflege eines Betriebshandbuchs | X |  | X |  |  |  |  |  |  |  |  |
| SYS.1.1.A36 | Absicherung des Bootvorgangs |  |  |  | X |  |  |  |  |  |  |  |
| SYS.1.1.A37 | Kapselung von sicherheitskritischen Anwendungen und Betriebssystemkomponenten |  |  |  | X |  |  |  |  | X | X |  |
| SYS.1.1.A38 | Härtung des Host-Systems mittels Read-Only-Dateisystem |  |  |  | X |  |  | X |  |  | X | X |
| SYS.1.1.A39 | Zentrale Verwaltung der Sicherheitsrichtlinien von Servern | X |  |  |  |  | X |  | X | X |  |  |


## Schutzmaßnahmen

Zum Schutz vor den bewerteten Risiken werden die folgenden Maßnahmen betrachtet. Da es sich um ein zeitlich begrenztes Schulprojekt handelt, werde ich mich nur auf die Systemkomponente (SYS 1.1 Allgemeiner Webserver) konzentrieren. Das bedeutet, dass die folgenden Risiken nicht behandelt werden, da für sie in der Systemkomponente SYS 1.1 keine Maßnahmen genannt werden (und sie daher in den ToDos für eine spätere Umsetzung aufgeführt werden). Die Maßnahmen der zuvor betrachteten Risiken welche priorisiert werden sind entsprechend markiert: 

| ID-Anforderung | Priorisierung | Titel | Inhalt | Typ | Entbehrlich | Begründung entbehrlich | Umsetzung | Begründung Nicht-Umsetzung |
|---|---|---|---|---|---|---|---|---|
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Physische Server MÜSSEN an Orten betrieben werden, zu denen nur berechtigte Personen Zutritt haben. | Basis |  |  |  |  |
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Physische Server MÜSSEN daher in Rechenzentren, Serverräumen oder abschließbaren Serverschränken aufgestellt beziehungsweise eingebaut werden (siehe hierzu die entsprechenden Bausteine der Schicht INF Infrastruktur). | Basis |  |  | Nein | zeitlich begrenztes Schulprojekt, umsetzung nicht dauerhaft möglich |
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Bei virtualisierten Servern MUSS der Zugriff auf die Ressourcen der Instanz und deren Konfiguration ebenfalls auf die berechtigten Personen begrenzt werden. | Basis |  |  |  |  |
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Server DÜRFEN NICHT als Arbeitsplatzrechner genutzt werden. | Basis |  |  |  |  |
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Server DÜRFEN NICHT zur Erledigung von Aufgaben und Tätigkeiten verwendet werden, die grundsätzlich auf einem Client-System aus- und durchgeführt werden können. | Basis |  |  |  |  |
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Insbesondere DÜRFEN vorhandene Anwendungen, wie Webbrowser, auf dem Server NICHT für das Abrufen von Informationen aus dem Internet oder das Herunterladen von Software, Treibern und Updates verwendet werden. | Basis |  |  |  |  |
| SYS.1.1.A1 | JA | Zugriffsschutz und Nutzung | Als Arbeitsplatz genutzte IT-Systeme DÜRFEN NICHT als Server genutzt werden. | Basis |  |  |  |  |
| SYS.1.1.A2 |  | Authentisierung an Servern | Für die Anmeldung von Benutzenden und Diensten am Server MÜSSEN Authentisierungsverfahren eingesetzt werden, die dem Schutzbedarf der Server angemessen sind. | Basis |  |  |  |  |
| SYS.1.1.A2 |  | Authentisierung an Servern | Dies SOLLTE in besonderem Maße für administrative Zugänge berücksichtigt werden. | Basis |  |  |  |  |
| SYS.1.1.A2 |  | Authentisierung an Servern | Soweit möglich, SOLLTE dabei auf zentrale, netzbasierte Authentisierungsdienste zurückgegriffen werden. | Basis |  |  | Nein | da kleines Schulprojekt und da nicht anpassbare Netzstruktur der Schule genutzt wird nicht umsetzbar |
| SYS.1.1.A5 | JA | Schutz von Schnittstellen | Es MUSS gewährleistet werden, dass nur dafür vorgesehene Wechselspeicher und sonstige Geräte an die Server angeschlossen werden können. | Basis |  |  | Nein | als Workaround und da kleines Schulprojekt wird darauf verzichtet, das System wird beim Programmierer verbeliben und nicht unbeaufsichtigt gelassen |
| SYS.1.1.A5 | JA | Schutz von Schnittstellen | Alle Schnittstellen, die nicht verwendet werden, MÜSSEN deaktiviert werden. | Basis |  |  |  |  |
| SYS.1.1.A6 | JA | Deaktivierung nicht benötigter Dienste | Alle nicht benötigten Serverrollen, Features und Funktionen, sonstige Software und Dienste MÜSSEN deaktiviert oder deinstalliert werden, vor allem Netzdienste. | Basis |  |  |  |  |
| SYS.1.1.A6 | JA | Deaktivierung nicht benötigter Dienste | Auch alle nicht benötigten Funktionen in der Firmware MÜSSEN deaktiviert werden. | Basis |  |  |  |  |
| SYS.1.1.A6 | JA | Deaktivierung nicht benötigter Dienste | Die Empfehlungen des Betriebssystemherstellers SOLLTEN hierbei als Orientierung berücksichtigt werden. | Basis |  |  |  |  |
| SYS.1.1.A6 | JA | Deaktivierung nicht benötigter Dienste | Auf Servern SOLLTE der Speicherplatz für die einzelnen Benutzenden, aber auch für Anwendungen, geeignet beschränkt werden. | Basis | Ja | da dediziertes System welches für nicht anderes genutzt wird wird darauf verzichtet |  |  |
| SYS.1.1.A6 | JA | Deaktivierung nicht benötigter Dienste | Die getroffenen Entscheidungen SOLLTEN so dokumentiert werden, dass nachvollzogen werden kann, welche Konfiguration und Softwareausstattung für die Server gewählt wurden. | Basis |  |  |  |  |
| SYS.1.1.A9 |  | Einsatz von Virenschutz-Programmen auf Servern | Abhängig vom installierten Betriebssystem, den bereitgestellten Diensten und von anderen vorhandenen Schutzmechanismen des Servers MUSS geprüft werden, ob Viren-Schutzprogramme eingesetzt werden sollen und können. | Basis |  |  |  |  |
| SYS.1.1.A9 |  | Einsatz von Virenschutz-Programmen auf Servern | Soweit vorhanden, MÜSSEN konkrete Aussagen, ob ein Virenschutz notwendig ist, aus den betreffenden Betriebssystem-Bausteinen des IT-Grundschutz-Kompendiums berücksichtigt werden. | Basis |  |  | Nein | zeitlich nicht umsetzbar und insgesamte Betrachtung beschränkt sich auf Sys 1.1 |
| SYS.1.1.A11 |  | Festlegung einer Sicherheitsrichtlinie für Server | Ausgehend von der allgemeinen Sicherheitsrichtlinie der Institution SOLLTEN die Anforderungen an Server in einer separaten Sicherheitsrichtlinie konkretisiert werden. | Standard | Ja | reines Schulprojekt ohne produktiven Betrieb |  |  |
| SYS.1.1.A11 |  | Festlegung einer Sicherheitsrichtlinie für Server | Diese Richtlinie SOLLTE allen Administrierenden und anderen Personen, die an der Beschaffung und dem Betrieb der Server beteiligt sind, bekannt und Grundlage für deren Arbeit sein. | Standard |  |  | Ja |  |
| SYS.1.1.A11 |  | Festlegung einer Sicherheitsrichtlinie für Server | Die Umsetzung der in der Richtlinie geforderten Inhalte SOLLTE regelmäßig überprüft werden. | Standard |  |  | Teilweise | Projekt zeitlich begrenzt und keine weitere Zeit für eine weitere Iteration, da ein Mann Projekt werden die Maßnahmen stattdessen „abgearbeitet“ und dann direkt eingetragen |
| SYS.1.1.A11 |  | Festlegung einer Sicherheitsrichtlinie für Server | Die Ergebnisse SOLLTEN sinnvoll dokumentiert werden. | Standard |  |  | Ja |  |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Der vollständige Installations- und Konfigurationsvorgang SOLLTE soweit wie möglich innerhalb einer gesonderten und von Produktivsystemen abgetrennten Installationsumgebung vorgenommen werden. | Standard |  |  |  | docker wird genutzt, alternativ Podman |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Die Konfiguration des Betriebssystems SOLLTE vor produktiver Inbetriebnahme des Servers bereits vorgenommen sein. | Standard |  |  |  | markieren als umgesetzt sobald System in Betrieb genommen |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Mehrere wesentliche Funktionen und Rollen SOLLTEN NICHT durch einen einzigen Server erfüllt, sondern geeignet aufgeteilt werden. | Standard |  |  | Nein | da nicht produktives, zeitlich begrenztes Schulprpojekt wird stattdessen für Demozwecke offengehalten, ob weitere Funktionen abgebildet werden |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Alle sicherheitsrelevanten Einstellungen der aktivierten Dienste und Funktionen (vgl. SYS.1.1.A6 Deaktivierung nicht benötigter Dienste) SOLLTEN entsprechend den Vorgaben der Sicherheitsrichtlinie für Server (siehe SYS.1.1.A11 Festlegung einer Sicherheitsrichtlinie für Server) konfiguriert, getestet und regelmäßig inhaltlich überprüft werden. | Standard |  |  | Nein | zu wenig Zeit zum regelmäßigem testen |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Dabei SOLLTE der Server unter Berücksichtigung der Empfehlungen des Betriebssystemherstellers und des voreingestellten Standardverhaltens konfiguriert werden, sofern dies nicht anderen Anforderungen aus dem IT-Grundschutz oder der Organisation widerspricht. | Standard |  |  | Nein | betrachtung beschränkt sich auf Sys 1.1 |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Die Entscheidungen SOLLTEN dokumentiert und begründet werden. | Standard |  |  | Nein | betrachtung beschränkt sich auf Sys 1.1 |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Konfigurationsoptionen SOLLTEN in jedem Fall gesetzt werden, auch dann, wenn das voreingestellte Standardverhalten dadurch nicht verändert wird. | Standard |  |  |  |  |
| SYS.1.1.A16 | JA | Sichere Installation und Grundkonfiguration von Servern | Sofern der Server eine Verbindung in das Internet benötigt oder aus dem Internet erreichbar sein muss, SOLLTE er erst mit dem Internet verbunden werden, nachdem die Installation und die Konfiguration abgeschlossen sind. | Standard |  |  |  |  |
| SYS.1.1.A19 | JA | Einrichtung lokaler Paketfilter | Vorhandene lokale Paketfilter SOLLTEN über ein Regelwerk so ausgestaltet werden, dass die eingehende und ausgehende Kommunikation auf die erforderlichen Kommunikationspartner, Kommunikationsprotokolle sowie Ports und Schnittstellen beschränkt wird. | Standard |  |  |  |  |
| SYS.1.1.A19 | JA | Einrichtung lokaler Paketfilter | Die Identität von Remote-Systemen und die Integrität der Verbindungen mit diesen SOLLTE kryptografisch abgesichert sein. | Standard |  |  |  |  |
| SYS.1.1.A21 |  | Betriebsdokumentation für Server | Betriebliche Aufgaben, die an einem Server durchgeführt werden, SOLLTEN nachvollziehbar dokumentiert werden (Wer?, Wann?, Was?). | Standard | Ja | da Ein-Mann Schulprojekt kein Mehrwert |  |  |
| SYS.1.1.A21 |  | Betriebsdokumentation für Server | Aus der Dokumentation SOLLTEN insbesondere Konfigurationsänderungen nachvollziehbar sein. | Standard | Ja | da Ein-Mann Schulprojekt wurde auf diese Dokumentation verzichtet |  |  |
| SYS.1.1.A21 |  | Betriebsdokumentation für Server | Sicherheitsrelevante Aufgaben, z. B. wer befugt ist, neue Festplatten einzubauen, SOLLTEN dokumentiert werden. | Standard | Ja | da Ein-Mann Schulprojekt wurde auf diese Dokumentation verzichtet |  |  |
| SYS.1.1.A21 |  | Betriebsdokumentation für Server | Alles, was automatisch dokumentiert werden kann, SOLLTE auch automatisch dokumentiert werden. | Standard | Ja | da Ein-Mann Schulprojekt wurde auf diese Dokumentation verzichtet |  |  |
| SYS.1.1.A21 |  | Betriebsdokumentation für Server | Die Dokumentation SOLLTE gegen unbefugten Zugriff und Verlust geschützt werden. | Standard | Ja | da Ein-Mann Schulprojekt wurde auf diese Dokumentation verzichtet |  |  |
| SYS.1.1.A25 |  | Geregelte Außerbetriebnahme eines Servers | Bei der Außerbetriebnahme eines Servers SOLLTE sichergestellt werden, dass keine wichtigen Daten, die eventuell auf den verbauten Datenträgern gespeichert sind, verloren gehen und dass keine schutzbedürftigen Daten zurückbleiben. | Standard | Ja | Das System hat keinen produktiven Nutzen und kann direkt abgeschaltet werden |  |  |
| SYS.1.1.A25 |  | Geregelte Außerbetriebnahme eines Servers | Es SOLLTE einen Überblick darüber geben, welche Daten wo auf dem Server gespeichert sind. | Standard | Ja | Das System hat keinen produktiven Nutzen und kann direkt abgeschaltet werden |  |  |
| SYS.1.1.A25 |  | Geregelte Außerbetriebnahme eines Servers | Es SOLLTE rechtzeitig sichergestellt werden, dass vom Server angebotene Dienste durch einen anderen Server übernommen werden, wenn dies erforderlich ist. | Standard | Ja | Das System hat keinen produktiven Nutzen und kann direkt abgeschaltet werden |  |  |
| SYS.1.1.A25 |  | Geregelte Außerbetriebnahme eines Servers | Es SOLLTE eine Checkliste erstellt werden, die bei der Außerbetriebnahme eines Servers abgearbeitet werden kann. | Standard | Ja | Das System hat keinen produktiven Nutzen und kann direkt abgeschaltet werden |  |  |
| SYS.1.1.A25 |  | Geregelte Außerbetriebnahme eines Servers | Diese Checkliste SOLLTE mindestens Aspekte zu Datensicherung, Migration von Diensten und dem anschließenden sicheren Löschen aller Daten umfassen. | Standard | Ja | Das System hat keinen produktiven Nutzen und kann direkt abgeschaltet werden |  |  |
| SYS.1.1.A27 | JA | Hostbasierte Angriffserkennung | Hostbasierte Angriffserkennungssysteme (Host-based Intrusion Detection Systems, IDS und Intrusion Prevention Systems, IPS) SOLLTEN eingesetzt werden, um das Systemverhalten auf Anomalien und Missbrauch hin zu überwachen. | Hoch |  |  |  |  |
| SYS.1.1.A27 | JA | Hostbasierte Angriffserkennung | Die eingesetzten IDS/IPS-Mechanismen SOLLTEN geeignet ausgewählt, konfiguriert und ausführlich getestet werden. | Hoch |  |  |  |  |
| SYS.1.1.A27 | JA | Hostbasierte Angriffserkennung | Bei einer Angriffserkennung SOLLTE das Betriebspersonal in geeigneter Weise alarmiert werden. | Hoch |  |  | Nein | Aus zeitgründen außerhalb vom Scope |
| SYS.1.1.A27 | JA | Hostbasierte Angriffserkennung | Über Betriebssystem-Mechanismen oder geeignete Zusatzprodukte SOLLTEN Veränderungen an Systemdateien und Konfigurationseinstellungen überprüft, eingeschränkt und gemeldet werden. | Hoch |  |  |  |  |
| SYS.1.1.A30 | JA | Ein Dienst pro Server | Abhängig von der Bedrohungslage und dem Schutzbedarf der Dienste SOLLTE auf jedem Server jeweils nur ein Dienst betrieben werden. | Hoch |  |  |  |  |
| SYS.1.1.A31 | JA | Einsatz von Ausführungskontrolle | Es SOLLTE über eine Ausführungskontrolle sichergestellt werden, dass nur explizit erlaubte Programme und Skripte ausgeführt werden können. | Hoch |  |  |  |  |
| SYS.1.1.A31 | JA | Einsatz von Ausführungskontrolle | Die Regeln SOLLTEN so eng wie möglich gefasst werden. | Hoch |  |  | Nein | Aus zeitgründen außerhalb vom Scope |
| SYS.1.1.A31 | JA | Einsatz von Ausführungskontrolle | Falls Pfade und Hashes nicht explizit angegeben werden können, SOLLTEN alternativ auch zertifikatsbasierte oder Pfad-Regeln genutzt werden. | Hoch |  |  | Nein | Aus zeitgründen außerhalb vom Scope |
| SYS.1.1.A33 | JA | Aktive Verwaltung der Wurzelzertifikate | Im Zuge der Beschaffung und Installation des Servers SOLLTE dokumentiert werden, welche Wurzelzertifikate für den Betrieb des Servers notwendig sind. | Hoch |  |  | Nein | das System soll als CA fungieren und selbst als Wurzel dienen/ eine solche darstellen, kleines reines Schulprojekt ohne dauerhafte produktive Nutzung und durch enggefassten Scope keine Verwendung als Webshop o.ä. |
| SYS.1.1.A33 | JA | Aktive Verwaltung der Wurzelzertifikate | Auf dem Server SOLLTEN lediglich die für den Betrieb notwendigen und vorab dokumentierten Wurzelzertifikate enthalten sein. | Hoch |  |  | Nein | entfällt da vorheriger Schritt entfällt |
| SYS.1.1.A33 | JA | Aktive Verwaltung der Wurzelzertifikate | Es SOLLTE regelmäßig überprüft werden, ob die vorhandenen Wurzelzertifikate noch den Vorgaben der Institution entsprechen. | Hoch |  |  | Nein | zeitlich begrenztes Schulprojekt und entfällt da vorheriger Schritt entfällt |
| SYS.1.1.A33 | JA | Aktive Verwaltung der Wurzelzertifikate | Es SOLLTEN alle auf dem IT-System vorhandenen Zertifikatsspeicher in die Prüfung einbezogen werden. | Hoch |  |  | Nein | zeitlich begrenztes Schulprojekt und entfällt da vorheriger Schritt entfällt |
| SYS.1.1.A34 |  | Festplattenverschlüsselung | Bei erhöhtem Schutzbedarf SOLLTEN die Datenträger des Servers mit einem als sicher geltenden Produkt oder Verfahren verschlüsselt werden. | Hoch |  |  |  |  |
| SYS.1.1.A34 |  | Festplattenverschlüsselung | Dies SOLLTE auch für virtuelle Maschinen mit produktiven Daten gelten. | Hoch |  |  |  |  |
| SYS.1.1.A34 |  | Festplattenverschlüsselung | Es SOLLTE nicht nur ein TPM allein als Schlüsselschutz dienen. | Hoch |  |  |  |  |
| SYS.1.1.A34 |  | Festplattenverschlüsselung | Das Wiederherstellungspasswort SOLLTE an einem geeigneten sicheren Ort gespeichert werden. | Hoch |  |  |  |  |
| SYS.1.1.A34 |  | Festplattenverschlüsselung | Bei sehr hohen Anforderungen z. B. an die Vertraulichkeit SOLLTE eine Full Volume oder Full Disk Encryption erfolgen. | Hoch |  |  | Nein | zeitlich nicht umsetzbar |
| SYS.1.1.A35 |  | Erstellung und Pflege eines Betriebshandbuchs | Es SOLLTE ein Betriebshandbuch erstellt werden. | Standard |  |  | Nein | ein Mann Projekt, keine dauerhafte Nutzung/ Betrieb und durch zeitlich begrenzten Rahmen wird darauf verzichtet |
| SYS.1.1.A35 |  | Erstellung und Pflege eines Betriebshandbuchs | Darin SOLLTEN alle erforderlichen Regelungen, Anforderungen und Einstellungen dokumentiert werden, die erforderlich sind, um Server zu betreiben. | Standard |  |  | Nein | ein Mann Projekt, keine dauerhafte Nutzung/ Betrieb und durch zeitlich begrenzten Rahmen wird darauf verzichtet |
| SYS.1.1.A35 |  | Erstellung und Pflege eines Betriebshandbuchs | Für jede Art von Server SOLLTE es ein spezifisches Betriebshandbuch geben. | Standard |  |  | Nein | ein Mann Projekt, keine dauerhafte Nutzung/ Betrieb und durch zeitlich begrenzten Rahmen wird darauf verzichtet |
| SYS.1.1.A35 |  | Erstellung und Pflege eines Betriebshandbuchs | Das Betriebshandbuch SOLLTE regelmäßig aktualisiert werden. | Standard |  |  | Nein | ein Mann Projekt, keine dauerhafte Nutzung/ Betrieb und durch zeitlich begrenzten Rahmen wird darauf verzichtet |
| SYS.1.1.A35 |  | Erstellung und Pflege eines Betriebshandbuchs | Das Betriebshandbuch SOLLTE vor unberechtigtem Zugriff geschützt werden. | Standard |  |  | Nein | ein Mann Projekt, keine dauerhafte Nutzung/ Betrieb und durch zeitlich begrenzten Rahmen wird darauf verzichtet |
| SYS.1.1.A35 |  | Erstellung und Pflege eines Betriebshandbuchs | Das Betriebshandbuch SOLLTE in Notfällen zur Verfügung stehen. | Standard |  |  | Nein | ein Mann Projekt, keine dauerhafte Nutzung/ Betrieb und durch zeitlich begrenzten Rahmen wird darauf verzichtet |
| SYS.1.1.A36 | JA | Absicherung des Bootvorgangs | Bootloader und Betriebssystem-Kern SOLLTEN durch selbstkontrolliertes Schlüsselmaterial signiert beim Systemstart in einer vertrauenswürdigen Kette geprüft werden (Secure Boot). | Hoch |  |  |  |  |
| SYS.1.1.A36 | JA | Absicherung des Bootvorgangs | Nicht benötigtes Schlüsselmaterial SOLLTE entfernt werden. | Hoch |  |  |  |  |
| SYS.1.1.A37 | JA | Kapselung von sicherheitskritischen Anwendungen und Betriebssystemkomponenten | Um sowohl den unberechtigten Zugriff auf das Betriebssystem oder andere Anwendungen bei Angriffen als auch den Zugriff vom Betriebssystem auf besonders schützenswerte Dateien zu verhindern, SOLLTEN Anwendungen und Betriebssystemkomponenten (wie beispielsweise Authentisierung oder Zertifikatsüberprüfung) ihrem Schutzbedarf entsprechend besonders gekapselt oder anderen Anwendungen und Betriebssystemkomponenten gegenüber isoliert werden. | Standard |  |  | Nein | da Schulprojekt ohne produktiven Betrieb wird dies in dem Zeitrahmen nicht umgesetzt |
| SYS.1.1.A37 | JA | Kapselung von sicherheitskritischen Anwendungen und Betriebssystemkomponenten | Dabei SOLLTEN insbesondere sicherheitskritische Anwendungen berücksichtigt werden, die mit Daten aus unsicheren Quellen arbeiten (z. B. Webbrowser und Bürokommunikations-Anwendungen). | Standard |  |  | Nein | da Schulprojekt ohne produktiven Betrieb wird dies in dem Zeitrahmen nicht umgesetzt |
| SYS.1.1.A38 | JA | Härtung des Host-Systems mittels Read-Only-Dateisystem | Die Integrität des Host-Systems SOLLTE durch ein Read-Only-Dateisystem sichergestellt werden (Immutable OS). | Hoch |  |  | Nein | da Schulprojekt ohne produktiven Betrieb wird dies in dem Zeitrahmen nicht umgesetzt, es wird stattdessen ein bekanntes, reguläres OS genutzt |
| SYS.1.1.A39 | JA | Zentrale Verwaltung der Sicherheitsrichtlinien von Servern | Alle Einstellungen des Servers SOLLTEN durch Nutzung eines zentralen Managementsystems (siehe auch OPS.1.1.7 Systemmanagement) verwaltet und entsprechend dem ermittelten Schutzbedarf sowie auf den internen Richtlinien basierend konfiguriert sein. | Standard |  |  | Nein | es wird nur ein einzelnes System geben, keine zentrale Verwaltung für ein einzelnes System nötig (bzw. bereits umgesetzt, da es nur ein System gibt) |
| SYS.1.1.A39 | JA | Zentrale Verwaltung der Sicherheitsrichtlinien von Servern | Technisch nicht umsetzbare Konfigurationsparameter SOLLTEN dokumentiert, begründet und mit dem Sicherheitsmanagement abgestimmt werden. | Standard |  |  | Nein | Aus Zeitgründen beschränkt sich die dokumentation insgesamt auf Sys 1.1 Maßnahmen |

## ToDos/Ideen:
- DNS-01-Challenge implementieren (Ich habe kein DNS, das ich verwenden kann)
- Certbot-Konfiguration weiter anpassen, um die Nutzung anderer/öffentlicher CAs zu ermöglichen (z. B. Let's Encrypt)
- auch die Risiken für Host-System 1 (Webserver) bestimmen
- Gegenmaßnahmen auch für die Risiken G 0.15, G 0.36, G 0.38 sowie weitere Komponenten (Anwendung, ....) bewerten
- Gefährdung G18 ebenfalls betrachten
- Signatur der config und des playbook erzeugen und verteilen (alternativ eines Archivs, Distribution bspw. mittels Web of Trust)
