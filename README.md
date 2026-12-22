# Web Application Security Platform
 
> Dieses Projekt befindet sich in aktiver Entwicklung. Der Funktionsumfang wird kontinuierlich erweitert.
>
> Der Quellcode der Vollversion ist privat. Dieses Repository enthält die öffentliche **Dashboard-Demo** und die **Dokumentation** der Vollversion.
 
## [Dashboard Demo](https://marco-devspace.github.io/dashboard-demo/)
 
Die Demo zeigt einen Ausschnitt des vollständigen Web Application Security Dashboards und verwendet statische Beispieldaten zur Veranschaulichung der Benutzeroberfläche und Funktionen. Anmeldung, Verwaltung und Scan-Steuerung gehören zur Vollversion.
 
---
 
## Inhalt
 
- [Über das Projekt](#über-das-projekt)
- [Features](#features)
- [Technologie-Stack](#technologie-stack)
- [Ziel](#ziel)
- [Architektur](#architektur)
- [Abläufe](#abläufe)
- [Sicherheitskonzept](#sicherheitskonzept)
 
---
 
## Über das Projekt
 
Die **Web Application Security Platform** besteht aus zwei eigenständigen Komponenten, die zusammen eine zentrale Lösung für Security-Scans und deren Auswertung bilden.
 
- **Web Application Security Scanner:** Prüft öffentlich erreichbare Webseiten von außen auf potenzielle Schwachstellen, stuft sie nach Schweregrad ein, berechnet einen Security Score und erstellt einen PDF-Report.
- **Web Application Security Dashboard:** Stellt die Ergebnisse für mehrere Webseiten zentral dar, zeigt die Entwicklung über mehrere Scans und bietet Administratoren eine Verwaltung.
 
Die Ergebnisse liegen in einer **MySQL-Datenbank** und werden über eine **FastAPI**-Schnittstelle an das Angular-Dashboard geliefert. Die Anmeldung übernimmt **Auth0**.
 
---
 
## Features
 
### Bereits umgesetzt
 
**Scanner und Auswertung**
 
- [x] Web Application Security Scanner für öffentlich erreichbare Webseiten
- [x] Möglichkeit Scans direkt aus dem Admin-Bereich zu starten
- [x] Speicherung der Scan-Ergebnisse in MySQL
- [x] Security Score (0–100) mit Risikoeinstufung
- [x] Findings nach Schweregrad (Critical, High, Medium, Low)
- [x] Generierung von PDF-Security-Reports
- [x] Change Log für neue und behobene Schwachstellen
- [x] E-Mail-Benachrichtigungen bei neuen Scanergebnissen
 
**Dashboard**
 
- [x] Score-Entwicklung als Graph
- [x] Scan-Übersicht mit PDF-Download des letzten Reports
- [x] Verwaltung und Ansicht von mehreren Webseiten
- [x] Responsive Oberfläche auch auf dem Handy
 
**Benutzer und Rechte**
 
- [x] Authentifizierung mit Auth0
- [x] Rollen: Benutzer sehen eigene Websites und Reports, Administratoren haben unbeschränkten Zugriff
- [x] Name und E-Mail werden bei jedem Login aus Auth0 übernommen
- [x] Admin-Bereich mit Benutzer- und Websiteverwaltung
 
**Betrieb**
 
- [x] Docker-Unterstützung für Frontend, Backend und Datenbank
- [x] Statische Demo auf GitHub Pages
 
### Noch geplant
 
- [ ] Automatisierte, wiederkehrende Security-Scans
- [ ] Hosting mit eigener Domain
 
---
 
## Technologie-Stack
 
| Bereich | Technik |
|---|---|
| Frontend | Angular 21, TypeScript, SCSS |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Datenbank | MySQL |
| Authentifizierung | Auth0 |
| Scanner | Python |
| Reports | HTML-Vorlage (Jinja2), WeasyPrint |
| Infrastruktur | Docker Compose |
| Deployment | GitHub Pages (Demo) |
 
---
 
## Ziel
 
Das Ziel ist eine Plattform zur **kontinuierlichen Überwachung potenzieller Sicherheitsprobleme mehrerer Webseiten**, die auch als Dienst für Einzelpersonen und Agenturen angeboten werden kann.
 
---
 
## Architektur
 
### Komponenten
 
```mermaid
flowchart LR
    U[Browser] -->|HTTPS| FE[Angular Frontend]
    U -->|Login| A0[Auth0]
    FE -->|REST + Access Token| API[FastAPI Backend]
    API -->|Token prüfen| A0
    API --> DB[(MySQL 8.4)]
    API --> SC[Scanner v2.4]
    SC -->|externe Anfragen| W[Zu prüfende Website]
    API --> PDF[PDF-Generator WeasyPrint]
    API -->|optional| SMTP[SMTP-Server]
```
 
Die eingesetzten Technologien stehen im [Technologie-Stack](#technologie-stack).
 
### Datenmodell (vereinfacht)
 
```mermaid
erDiagram
    USER ||--o{ WEBSITE : besitzt
    WEBSITE ||--o{ SCAN : hat
    SCAN ||--o{ FINDING : enthaelt
    USER {
        int id
        string auth0_user_id
        string name
        string email
        string role
    }
    WEBSITE {
        int id
        string name
        string url
    }
    SCAN {
        int id
        datetime scanned_at
        int security_score
        string pdf_path
    }
    FINDING {
        int id
        string title
        string severity
    }
```
 
### Rechte
 
| Rolle | Rechte |
|---|---|
| Benutzer | eigene Websites, Scans und Reports lesen |
| Administrator | alle Websites lesen, Benutzer und Websites verwalten, Scans starten |
 
### Betrieb
 
Frontend, Backend und Datenbank laufen als Docker-Dienste.
 
Die Demo in diesem Repository besteht nur aus dem statischen Frontend und wird über GitHub Pages ausgeliefert.
 
---
 
## Abläufe
 
### Anmeldung
 
```mermaid
sequenceDiagram
    actor B as Benutzer
    participant F as Frontend
    participant A as Auth0
    participant API as Backend
    participant DB as Datenbank
    B->>F: Seite öffnen
    F->>A: Weiterleitung zum Login
    A-->>F: Zugriffstoken
    F->>API: Anfrage mit Token
    API->>A: Token prüfen
    API->>DB: Benutzer suchen oder anlegen
    API->>DB: Name und E-Mail aus Auth0 aktualisieren
    API-->>F: Benutzer, Websites, Scans
```
 
Benutzer werden über die Auth0-ID zugeordnet. Neue Benutzer sehen erst Daten, wenn ein Administrator ihnen Websites zugeordnet hat.
 
### Scan
 
Der Scan kann aus dem Admin-Bereich, aber auch unabhängig vom Dashboard gestartet werden.
 
```mermaid
flowchart TD
    A[Administrator startet Scan] --> B[Backend legt Scan-Auftrag an]
    B --> C[Scanner prüft die Website]
    C --> D[Findings und Score berechnen]
    D --> E[Scan und Findings speichern]
    E --> F[PDF-Report erzeugen]
    F --> G[Dashboard zeigt neuen Scan]
    F --> H[E-Mail an Empfänger]
```
 
### Report abrufen
 
1. Benutzer öffnet die Scan-Übersicht im Dashboard.
2. Beim neuesten Scan erscheint der Button **show report**.
3. Das Backend prüft, ob die Website dem Benutzer gehört oder er Administrator ist, und liefert das PDF.
 
### Benutzer- und Website-Verwaltung
 
1. Administrator öffnet **Verwaltung**.
2. Benutzer erscheinen automatisch nach dem ersten Login.
3. Administrator legt eine Website an und ordnet sie einem Benutzer zu.
4. Der Benutzer sieht die Website beim nächsten Laden im Dashboard.
 
---
 
## Sicherheitskonzept
 
- **Anmeldung und Sitzungen** übernimmt Auth0
- **Token-Prüfung** bei jeder API-Anfrage im Backend.
- **Serverseitige Rechteprüfung:** Benutzer erhalten nur Zugriff auf eigene Websites und Reports, Administratoren haben unbeschränkten Zugriff.
- **Verifizierte E-Mail wird vorausgesetzt:** Ein Konto wird nur über eine verifizierte E-Mail-Adresse zugeordnet.
- **Non-intrusive Scans:** Der Scanner stellt nur Anfragen, wie sie jeder Besucher stellen kann. Er nutzt keine Schwachstellen aus.
- **API-Keys und Variablen** (Datenbank, SMTP, Auth0) stehen in einer `.env`-Datei außerhalb der Versionsverwaltung.
- **CORS** ist auf die eigene Frontend-Adresse beschränkt.
- **Reports** liegen nicht öffentlich im Web, sondern werden nur über die geprüfte API ausgeliefert.
 
Die WASP-Demo in diesem Repository enthält keine echten Daten, keine Anmeldung und keine Zugangsdaten.