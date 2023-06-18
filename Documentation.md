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
Die Spring-Boot Anwendung kann direkt über eine Konfiguration in der IDE (IntelliJ) im Mennu gestartet werden. 

![Run Configuration](/assets/start_run_configuration.png)

Falls diese nicht automatisch generiert wird kann die Anwendung mit einem Rechtsklick in der TickitApplication Klasse gestartet werden. 

![Main](/assets/start_main.png)

### Web-Oberfläche
- ng serve....


## Server
- Beschreibung
- Architektur
- Rest API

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


