# TickIT
## Einleitung (Beschreibung)
- kurze Beschreibung der Anwendung, Überblick der Kernfunktionen
- Aufbau der Anwendung (technisch)
  - DB, Spring Boot server, angular Anwendung
- Aufbau der Anwendung
  - Screenshots aller Ansichten
  - Beschreibung der Funktionen

# Starten der Anwendung (lokal)
## Vorraussetzungen
- Java Version: 17
- Angular CLI version
- node 
- npm
- mariaDB

## Server
### Datenbank
Der Server speichert alle Daten der Anwendung in einer MariaDB. Für die Konfiguration wird eine Datenbank und ein Benutzer mit den erforderlichen Lese- und Schreibrechten benötigt. 
In der ```application.yml``` der Anwendung wird der Datenbankzugriff wie folgt konfiguriert:

```yml
spring:
  datasource:
    url: jdbc:mariadb://localhost:3306/<DATABASE_NAME>?useSSL=false
    username: <DATABASE_USER>
    password: <DATABASE_USER_PASSWORD>
```

### Starten des Servers
Durch das Starten der Hauptklasse wird die Spring Boot-Anwendung initialisiert, die erforderlichen Abhängigkeiten werden geladen und die Anwendung steht zur Interaktion bereit.

### Web-Oberfläche
- ng serve....


## Server
### Architektur
Die Architektur des Projekts folgt dem Schichtenmodell und basiert auf dem Spring Boot-Framework. Es verwendet auch das MVC (Model-View-Controller)-Muster für die Organisation der Benutzeroberfläche und der Geschäftslogik.

**Controller-Schicht:** Enthält die RESTful API-Endpunkte, um mit externen Clients zu kommunizieren. Die Controller-Klassen nehmen HTTP-Anfragen entgegen, validieren Eingaben und geben HTTP-Antworten zurück.
**Service-Schicht:** Beinhaltet die Geschäftslogik der Anwendung. Die Service-Klassen koordinieren die verschiedenen Repositorys und externe Dienste, implementieren Geschäftsregeln und führen Datenmanipulationen durch.
Repository-Schicht: Besteht aus den Datenzugriffsschichten (DAO) oder Repositorys, die für den Datenbankzugriff verantwortlich sind. Sie bieten Methoden zum Speichern, Aktualisieren, Abfragen und Löschen von Daten.
**Model-Schicht:** Enthält die Datenmodelle oder Entitäten, die die Geschäftsdaten repräsentieren. Die Model-Klassen werden von Repositorys für den Datenzugriff und von der Service-Schicht für die Geschäftslogik verwendet.
**Security-Schicht:** Implementiert Sicherheitsfunktionen wie Authentifizierung und Autorisierung. Hier werden Benutzerkonten verwaltet und Sicherheitsüberprüfungen durchgeführt.
**Konfigurationsschicht:** Enthält Konfigurationsklassen für die Initialisierung und Konfiguration des Spring-Frameworks und der Anwendung.

### Sicherheit
Das Projekt verwendet Spring Security, ein Sicherheitsframework, um Ressourcen und Daten der Anwendung zu schützen. Lediglich autorisierten Benutzern ist der Zugriff möglich.

**Authentifizierung:**
Die Anwendung verwendet eine Authentifizierungsfunktionalität, um sicherzustellen, dass Benutzer ihre Identität nachweisen müssen, um auf die geschützten Ressourcen zugreifen zu können. Benutzer müssen sich mit gültigen Anmeldeinformationen (z. B. Benutzername und Passwort) authentifizieren, um Zugriff zu erhalten.

**Authentifizierungsmethoden**
Das Projekt verwendet JSON Web Tokens (JWT) als Authentifizierungsmethode. Ein JWT ist ein verschlüsseltes Token, das bei erfolgreicher Authentifizierung an den Client zurückgegeben wird. Dieses Token enthält Informationen über den authentifizierten Benutzer und wird für spätere Anfragen als Nachweis der Authentifizierung verwendet.

**Autorisierung**
Die Anwendung stellt über eine Konfiguration sicher, dass nur autorisierte Benutzer auf die Endpunkte der Anwendung zugreifen können.

**Verschlüsselung**
Sensible Daten wie Benutzerpasswörter werden vor der Speicherung in der Datenbank verschlüsselt. Dies stellt sicher, dass zu keinem Zeitpunkt klartextliche Passwörter offengelegt werden können.

### Aufbau

```bash
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── tickit
    │   │           └── app
    │   │               ├── TickitApplication.java
    │   │               ├── category
    │   │               │   ├── ...
    │   │               ├── configuration
    │   │               │   ├── SecurityConfiguration.java
    │   │               │   └── WebSocketConfiguration.java
    │   │               ├── project
    │   │               │   ├── NotificationService.java
    │   │               │   ├── Project.java
    │   │               │   ├── ProjectNotFoundException.java
    │   │               │   ├── ProjectResource.java
    │   │               │   ├── ProjectService.java
    │   │               │   ├── ProjectUpdateEvent.java
    │   │               │   └── ProjectWrapper.java
    │   │               ├── repository
    │   │               │   ├── CategoryRepository.java
    │   │               │   ├── ProjectRepository.java
    │   │               │   ├── StatusRepository.java
    │   │               │   ├── TicketRepository.java
    │   │               │   └── UserRepository.java
    │   │               ├── security
    │   │               │   ├── authentication
    │   │               │   │   ├── AuthenticationResource.java
    │   │               │   │   ├── AuthenticationService.java
    │   │               │   │   ├── JwtFilter.java
    │   │               │   │   ├── JwtService.java
    │   │               │   │   └── LoginCredentials.java
    │   │               │   └── user
    │   │               │       ├── PasswordChangeRequest.java
    │   │               │       ├── User.java
    │   │               │       ├── UserNotFoundException.java
    │   │               │       ├── UserResource.java
    │   │               │       ├── UserService.java
    │   │               │       └── UserWrapper.java
    │   │               ├── status
    │   │               │   ├── Status.java
    │   │               │   ├── StatusNotFoundException.java
    │   │               │   ├── StatusResource.java
    │   │               │   ├── StatusService.java
    │   │               │   └── StatusWrapper.java
    │   │               └── ticket
    │   │                   ├── ProjectTicketWrapper.java
    │   │                   ├── StatusTicketDto.java
    │   │                   ├── Ticket.java
    │   │                   ├── TicketNotFoundException.java
    │   │                   ├── TicketResource.java
    │   │                   ├── TicketService.java
    │   │                   └── TicketWrapper.java
```


Jedes Paket ist verantwortlich für einen bestimmten Bereich der Anwendung und enthält die entsprechenden Klassen und Schnittstellen, um die Funktionalitäten bereitzustellen. Dies hilft dabei, den Code besser zu organisieren, die Verantwortlichkeiten klar zu trennen und die Wartbarkeit und Erweiterbarkeit des Projekts zu verbessern.

Im folgenden werden die Funktionalitäten der einzelnen Pakete zusammengefasst.

* `src/main/java/com/tickit/app`: Dies ist das Basispaket, in dem der Java-Code für das Projektmanagement liegt.
* `TickitApplication.java`: Diese Klasse ist die Hauptklasse des Spring Boot-Projekts. Sie dient als Einstiegspunkt für die Anwendung und enthält die Konfiguration.
* `category`: Das Paket "category" enthält den Code für die Kategoriefunktionalität im Projektmanagement. Es enthält eine Entitätsklasse, die eine Kategorie repräsentiert, eine benutzerdefinierte Ausnahme für den Fall, dass eine Kategorie nicht gefunden wird, einen REST-Controller für Kategorien, einen Service für die Geschäftslogik und eine Hilfsklasse zur Unterstützung von Transformationen und Serialisierung.
* `configuration`: Dieses Paket enthält die Konfigurationseinstellungen der Anwendung. Es beinhaltet eine Klasse für die Sicherheitskonfiguration, in der Authentifizierung und Autorisierung behandelt werden, und eine Klasse für die WebSocket-Konfiguration.
* `project`: Das Paket enthält den Code für die Projektverwaltung im Projektmanagement. Es enthält eine Service-Klasse für die Geschäftslogik, eine Entitätsklasse für ein Projekt, eine benutzerdefinierte Ausnahme für den Fall, dass ein Projekt nicht gefunden wird, einen REST-Controller für Projekte und eine Hilfsklasse zur Unterstützung von Operationen mit Projektentitäten. Es beinhaltet die Logik ein Ereignis für Projektaktualisierungen innerhalb der Anwendung zu veröffentlichen.
* `repository`: Dieses Paket enthält die Datenbankzugriffsschicht des Projekts. Es enthält verschiedene Repository-Schnittstellen, die Methoden zum Zugriff auf die Datenbank für Kategorien, Projekte, Status, Tickets und Benutzer definieren. Diese Schnittstellen ermöglichen das Lesen, Schreiben, Aktualisieren und Löschen von Daten aus der Datenbank und erleichtern den Datenzugriff im Projektmanagement.
* `security`: Dieses Paket enthält den Code für die Sicherheitsfunktionalität der Anwendung im Projektmanagement. Es ist verantwortlich für die Authentifizierung und Autorisierung der Benutzer und stellt sicher, dass die Ressourcen der Anwendung geschützt sind.
* `security.authentication`: Das Paket befasst sich mit der Authentifizierungsfunktionalität der Anwendung. Es enthält die notwendigen Klassen, um Benutzer zu authentifizieren und ihnen Zugriff auf die geschützten Ressourcen der Anwendung zu gewähren. Das Paket enthält die Logik für die Generierung, Validierung und Verwaltung von JWTs. Diese Tokens werden verwendet, um die Authentifizierungsinformationen der Benutzer über mehrere Anfragen hinweg zu verwalten und sicher zu übertragen. Mithilfe eines Filters werden eingehende Anfragen überwacht und die Gültigkeit der mitgelieferten Authentifizierungstoken überprüft. Es ist Teil des Authentifizierungsmechanismus und stellt sicher, dass nur gültige und authentifizierte Benutzer Zugriff auf die geschützten Ressourcen haben.
* `security.user`: Das Paket ermöglicht die Verwaltung und Manipulation von Benutzerdaten in der Anwendung. Es stellt die Schnittstelle bereit, um Benutzer zu erstellen, zu aktualisieren oder zu löschen, und ermöglicht es anderen Modulen, auf Benutzerdaten zuzugreifen.

### Echtzeitaktualisierung

Durch die Verwendung des STOMP-Messaging-Protokolls und WebSockets kann das Projekt Echtzeitaktualisierungen ermöglichen. Dies ist besonders nützlich für Projekte, bei denen mehrere Benutzer gleichzeitig arbeiten und Änderungen in Echtzeit sehen müssen, ohne die Seite manuell aktualisieren zu müssen.

**Konfiguration des WebSocket-Endpunkts:**
Im Server wird ein WebSocket-Endpunkt konfiguriert, der STOMP als Subprotokoll verwendet. Dieser Endpunkt ermöglicht die bidirektionale Kommunikation über WebSockets.

**Client-Verbindung:**
Der Client stellt eine WebSocket-Verbindung zum Server her und abonniert den Kanal eines bestimmten Projekts, um Aktualisierungen zu erhalten.

**Nachrichtenübertragung:**
Auf der Serverseite können Ereignisse auftreten, die eine Aktualisierung des Projektboards erfordern. Hierzu zählen die Aktualisierung von Projekt-, Ticket- oder Statusdaten. Der Server generiert eine Nachricht und sendet sie über den entsprechenden Kanal an alle abonnierten Clients.

**Empfang und Verarbeitung von Nachrichten:**
Die Clients empfangen die Nachrichten über die WebSocket-Verbindung und verarbeiten sie. Darauhin werden die notwendigen Daten zur Darstellung des Projektboard erneut geladen.

**Echtzeitaktualisierung:** 
Durch die Echtzeitkommunikation kann der Client auf Änderungen der Projektinformationen reagieren und die Benutzeroberfläche aktualisieren.

## Web-Oberfläche
Die Oberfläche von TickIt wurde mit Angular entwickelt. Es handelt sich hierbei um ein von Google herausgegebenes Framework zur Erstellung von Single-Page-Application. Als Programmiersprache wird TypeScript verwendet.
Als Single-Page-Application besteht TickIt aus einer einzigen HTML-Seite. Bei Benutzerinteraktion werden nur die durch die Interaktion angeforderten Komponenten geladen.
- Aufbau beschreiben
  - Komponenten
  - services
  - guards
- Architektur
- Besonderheiten
- Material


