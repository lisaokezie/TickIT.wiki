# TickIT
## Einleitung (Beschreibung)

TickIT ist ein Projektmanagement-Tool zur Verwaltung von Projekten mithilfe von Sprint- bzw. Kanban Boards. Mithilfe der Anwendung kann der Anwender Projekte anlegen und verwalten, innerhalb der Anwendung können Spalten und Aufgaben erstellt und verwaltet werden.

### Kernfunktionen
- kurze Beschreibung der Anwendung, Überblick der Kernfunktionen
### Benutzerverwaltung
Mithilfe von Registrierung und Login werden die Nutzer verwaltet. Die eigenen Nutzerdaten können durch den Anwender bearbeitet und das Passwort bei Bedarf geändert werden. Außerdem können die Nutzer zu Projekten und Aufgaben zugeteilt werden. 

### Projekte
Projekte können durch jeden authentifizierten Anwender angelegt werden. Es wird ein leere Projektseite angelegt. Um ein Projekt sehen zu können, muss ein Anwender zu einem Projekt als Projektmitglied zugeteilt werden. Auf dieser Seite können benutzerdefinierte Spalten angelegt werden. Innerhalb der Spalten können Aufgaben angelegt werden. Zu jeder Aufgabe kann außerdem eine Kategorie zugeteilt werden. Kategorien können für jedes Projekt separat angelegt werden. Spalten und Aufgaben können per Drag-and-Drop angeordnet werden. Innerhalb der Projektseite ist außerdem eine Echtzeit-Aktualisierung implementiert. 

### Dashboard
Auf dem Dashboard bekommt ein Anwender einen Überblick über alle Projekte, für die er berechtigt ist. Projektübergreifend wird außerdem eine Liste aller Aufgaben ausgegeben, die einem Nutzer zugeteilt sein.

### Aufbau der Anwendung (technisch)
  - DB, Spring Boot server, angular Anwendung
- Aufbau der Anwendung
  - Screenshots aller Ansichten
  - Beschreibung der Funktionen

# Starten der Anwendung (lokal)
## Vorraussetzungen
- Java Version: 17
- Angular CLI version --> Kommandozeilentool, um wiederkehrende Aufgaben in einem Angular-Projekt durchzuführen, z.B. generieren von Komponenten und Services, Installation über `npm install -g @angular/cli`
- node.js --> Installation über [https://nodejs.org/] , 
- npm --> Node Package Manager, Paketmanager um Pakete und Abhängigkeiten innerhalb eines Projektes zu verwalten, wird automatisch mit node.js installiert 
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
Die Spring-Boot Anwendung kann direkt über eine Konfiguration in der IDE (IntelliJ) im Menu gestartet werden. 

![Run Configuration](/assets/start_run_configuration.png)

Falls diese nicht automatisch generiert wird kann die Anwendung mit einem Rechtsklick in der TickitApplication Klasse gestartet werden. 

![Main](/assets/start_main.png)

### Web-Oberfläche
Wie auch der Server kann der Client auch über das Menü in IntelliJ gestartet werden. Alternativ kann über die Kommandozeile der Befehl `ng serve` ausgeführt werden.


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
  ###  Komponenten
Jede Angular-Anwendung setzt sich aus einer Vielzahl verschiedener Komponenten zusammen. Jede Komponente beschreibt einen kleinen Teil der Anwendung. Komponenten können mit dem CLI-Befehl `ng generate component <Komponentenname>` generiert werden und bestehen aus einer HTML-Datei (Template), TypeScript-Klasse und einer CSS-Datei. Außerdem wird eine specs.ts-Datei für jede Komponente erstellt, in der in der Regel keine Änderungen vorgenommen werden.

Mithilfe eines sogenannten Host-Elementes(<app-Komponentenname>) können Komponenten in andere Komponenten eingebunden werden.
Komponenten müssen in der app.module.ts registriert werden. Angular CLI führt diesen Schritt beim Generieren einer Komponente automatisch durch.

In der .ts-Datei der Komponente werden die Funktionalitäten der Komponente implementiert.
- Aufruf von Services
- Bindings
- OnInit

### Services
Mithilfe von Services wird das Entwurfsmuster "Dependency Injection" genutzt. Bei diesem Entwurfsmuster werden Klassen von einer externen Quelle bereitgestellt, anstatt direkt in einer Komponente definiert zu werden.

In den Services werden in der TickIt Anwendung die http-Anfragen an den Server gemacht. Hierfür wird in Angular das HttpClient-Modul benötigt. Dieses wird mithilfe von Dependency Injection zur Verfügung gestellt. des Weiteren muss das HttpClientModule einmalig in der app-module.ts-Datei importiert werden. 

Anschließend können die http-Anfragen an den Server nach dem folgenden Muster gemacht werden:
```  
getProject(id: number): Observable<Project> {
    return this.http.get<Project>(this.baseURL + '/' + id);
  }
```

Es wird eine http-Anfrage an den Server durchgeführt und ein Observable des Typs "Project" zurückgegeben. Es handelt sich um eine asynchrone Antwort, die in der weiteren Verwendung in den Komponenten mithilfe der subscribe-Methode weiterverarbeitet werden können. 


### Routing
Das Routing in Angular erfolgt in Angular über die app-routing.module.ts. Hier werden die Routen der Anwendung in einem Routes-Array definiert. 
Hier zum Beispiel die Routen-Definition für das Dashboard:
```
const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardComponent,
    canActivate: [AuthGuard],
  }
];
```
In der Routendefinition wird die Route festgelegt, die als URL aufgerufen wird. Außerdem wird spezifiziert, welche Komponente zu der URL aufgerufen wird. Hierfür wird die Direktive <router-outlet> benötigt. In diese Direktive wird die vom Nutzer angeforderte Komponente geladen.
Mithilfe von canActivate wird der AuthGuard bei Aufruf der Route aktiviert, welcher prüft ob der Nutzer angemeldet und damit berechtigt ist, die entsprechende Route aufzurufen.

In TickIt ist das Routing wie folgt implementiert:

In der Route-Komponente liegen zwei Komponenten: Die Navigation und die Login-Komponente. Je nachdem ob der Nutzer eingeloggt ist, wird eine der Beiden Komponenten angezeigt. Das wurde mithilfe der Direktive *ngIf realisiert. Diese prüft auf eine definierte Bedingung und zeigt das HTML-Element, zu dem es zugeordnet wird nur dann, wenn die Bedingung wahr ist.

Innerhalb der Navigations-Komponente liegt das Router-Outlet. Wenn der Nutzer angemeldet ist, werden alle angeforderten Komponenten in Navigation geladen. Auf diesem Weg wird sichergestellt, dass sich die Navigation und die angeforderten Komponenten auf der Oberfläche nicht überlappen.

Über den Kopfteil der Navigation kann der Nutzer seine Nutzerdaten einsehen und sich ausloggen. Über die Navigation an der linken Seite kann ein neues Projekt angelegt und auf das Dashboard navigiert werden.

Alle Routen mit Ausnahme von Login und Registrierung sind durch den AuthGuard geschützt, Login und Registrierung verfügen über einen Guard, der verhindert, dass bereits eingeloggt Nutzer auf Login und Registrierung zugreifen können.

### Material
Bei Angular Material handelt es sich um eine Design-Bibliothek, die vom Angular Team herausgegeben wird. Material muss per Angular CLI mit dem Befehl `ng add @angular/material` installiert werden. Die verfügbaren Design-Komponenten sind auf der Webseite von Angular Material zu finden: [https://material.angular.io](https://material.angular.io).

Alle verwendeten Material-Elemente müssen in der app.module.ts-Datei unter "imports" importiert werden.

Neben den Design-Komponenten stellt Material außerdem eine Reihe an vorgefertigten Angular-Komponenten, die sogenannten schematics, bereit. Hiermit wurde die Navigation für TickIt generiert. Dazu wurde folgender Befehl auf der Kommandozeile genutzt: `ng generate @angular/material:material-nav navigation`.


###  Besonderheiten
### Architektur
