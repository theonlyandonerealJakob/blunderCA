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
| Docker-Daemon | hoch | sehr hoch | sehr hoch | Kontrolliert Container, Netzwerke und eingebundene Daten; eine Kompromittierung oder ein Ausfall betrifft die gesamte Umgebung. |
| Root-CA-User | sehr hoch | sehr hoch | normal | Kontrolliert die CA und sensibles Schlüsselmaterial; wird nach der Einrichtung nicht regelmäßig benötigt. |
| privater Schlüssel (rootCA.crt) | sehr hoch | sehr hoch | normal | Muss streng geheim und unverändert bleiben; wird für den Betrieb nicht regelmäßig benötigt. |
| rootCA.crt | normal | sehr hoch | normal | Öffentlicher Vertrauensanker; Manipulation zerstört das etablierte Vertrauen, während eine ständige Verfügbarkeit nicht erforderlich ist. |
| CA-Zugangsdaten | sehr hoch | sehr hoch | normal | Ermöglichen privilegierten CA-Zugriff und Konfiguration; werden während des Betriebs nicht regelmäßig benötigt. |
| GESAMT | sehr hoch | sehr hoch | sehr hoch | Maximumprinzip |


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
- G 0.15 Abhören
  - Wahrscheinlichkeit: 2 (Klasse)
  - Auswirkung: 2 (da TLS verwendet wird, außer bei der HTTP-01-Challenge)
- G 0.19 Offenlegung schützenswerter Informationen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3 (privater Schlüssel, aber privates Projekt)
- G 0.21 Manipulation von Hard- oder Software
  - Wahrscheinlichkeit: 3
  - Auswirkung: 3
- G 0.22 Manipulation von Informationen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3
- G 0.23 Unbefugtes Eindringen in IT-Systeme
  - Wahrscheinlichkeit: 3 (Klassenraum)
  - Auswirkung: 3
- G 0.28 Software-Schwachstellen oder -Fehler, lokale Firewall verwenden, Remote-Zugriff auf vorher festgelegte Systeme beschränken, physischen Zugriff im Klassenraum beschränken, unnötige Benutzerkonten entfernen
  - Wahrscheinlichkeit: 3 (wie PHP2shell, Java4shell, Android-Kernel-Schwachstellen, ... gezeigt haben, sind Wahrscheinlichkeit und Häufigkeit (mindestens) hoch)
  - Auswirkung: 3
- G 0.30 Unberechtigte Nutzung oder Administration von Geräten und Systemen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3
- G 0.31 Fehlerhafte Nutzung oder Administration von Geräten und Systemen
  - Wahrscheinlichkeit: 3 (ich bin es)
  - Auswirkung: 2 (privates Projekt)
- G 0.36 Identitätsdiebstahl
  - Wahrscheinlichkeit: 2 (Root-Zertifikat muss zuerst verteilt werden)
  - Auswirkung: 3 (CA-Spoofing)
- G 0.38 Missbrauch personenbezogener Daten
  - Wahrscheinlichkeit: 1
  - Auswirkung: 1 (nur Informationen wie Common Name (Hostname) und E-Mail-Adresse im CSR)
- G 0.39 Schadprogramme
  - Wahrscheinlichkeit: 2 (Ich werde Frameworks aus dem Internet wie step-ca, Certbot, ... verwenden)
  - Auswirkung: 3
- G 0.46 Verlust der Integrität schützenswerter Informationen
  - Wahrscheinlichkeit: 2
  - Auswirkung: 3 (z. B. privater Schlüssel)

## Schutzmaßnahmen

Zum Schutz vor den bewerteten Risiken werden die folgenden Maßnahmen betrachtet. Da es sich um ein zeitlich begrenztes Schulprojekt handelt, werde ich mich nur auf die Systemkomponente (SYS 1.1 Allgemeiner Webserver) konzentrieren. Das bedeutet, dass die folgenden Risiken nicht behandelt werden, da für sie in der Systemkomponente SYS 1.1 keine Maßnahmen genannt werden (und sie daher in den ToDos für eine spätere Umsetzung aufgeführt werden).

| Gefährdung | BSI-Anforderung | Maßnahme | Implementiert |
|---|---|---|---|




## ToDos/Ideen:
- DNS-01-Challenge implementieren (Ich habe kein DNS, das ich verwenden kann)
- Certbot-Konfiguration weiter anpassen, um die Nutzung anderer/öffentlicher CAs zu ermöglichen (z. B. Let's Encrypt)
- auch die Risiken für Host-System 1 (Webserver) bestimmen
- Gegenmaßnahmen auch für die Risiken G 0.15, G 0.36, G 0.38 sowie weitere Komponenten (Anwendung, ....) bewerten
