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
Die Spring-Boot Anwendung kann direkt über eine Konfiguration in der IDE (IntelliJ) im Menu gestartet werden. 

![Run Configuration](/assets/start_run_configuration.png)

Falls diese nicht automatisch generiert wird kann die Anwendung mit einem Rechtsklick in der TickitApplication Klasse gestartet werden. 

![Main](/assets/start_main.png)

### Web-Oberfläche
Wie auch der Server kann der Client auch über das Menü in IntelliJ gestartet werden. Alternativ kann über die Kommandozeile der Befehl `ng serve` ausgeführt werden.


## Server
- Beschreibung
- Architektur
- Rest API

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
