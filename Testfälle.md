# Testfälle
## 1. Benutzerverwaltung

### 1.1 Registrierung

- Der Benutzer navigiert auf die Login Seite der Anwendung und klickt auf den “Registrieren” Button. Der Benutzer wird zur Seite für das Registrieren weitergeleitet.
- Der Benutzer füllt das Formular mit allen benötigten Angaben aus:
    - Vorname
    - Nachname
    - E-Mail-Adresse
    - Benutzername
    - Passwort

### 1.3 Login

- Der Benutzer navigiert auf die Login-Seite der Anwendung. Dort gibt er E-Mail-Adresse und Passwort des zuvor erstellten Benutzers ein
- Nach dem erfolgreichen Login wird der Benutzer auf das Dashboard weitergeleitet.

### 1.4 Profil

- Der Benutzer navigiert über die Menüleiste zur Profil-Ansicht.
- In dieser Ansicht werden seine persönlichen Daten angezeigt, die bei der Registrierung angeben wurden.
- Der Benutzer ändert seine persönlichen Daten und speichert die Änderungen.

### 1.5 Passwort ändern

- Der Benutzer ändert sein Passwort.
- Der Benutzer meldet sich über den “Abmelden”-Schaltfläche in der Menüleiste aus der Anwendung ab.
- Der Benutzer meldet sich mit seinem neu vergebenen Passwort an.

## 2. Projekte

### 2.1 Projekt anlegen

- Der Benutzer legt über die Seitenleiste oder das Dashboard ein neues Projekt mit den folgenden Angaben an
    - Titel: “Meine Aufgaben”
    - Beschreibung “Eine Übersicht meiner anstehenden und erledigten Aufgaben” an.
- Der Benutzer wird auf die Detailansicht des Projekts weitergeleitet.
- Auf der Detailansicht sieht er die standardmäßig angelegten Spalten “Offen”, “In Arbeit” und “Erledigt”.

### 2.2 Projekt bearbeiten

- Der Benutzer bearbeitet das Projekt, in dem er auf den Projektnamen in der Menüleiste klickt.
- Der Benutzer ändert den Namen des Projekts zu “Meine wichtigsten Aufgaben” und editiert die Beschreibung des Projekts
- Der Benutzer speichert das Projekt.
- Der Benutzer schließt den Dialog.
- Die Daten auf dem Projektboard werden aktualisiert.

### 2.3 Projektmitglieder

*Für diesen Test müssen mindestens zwei Benutzer auf dem System existieren*

- Der Benutzer öffnet den Dialog zum Editieren des Projekt
- Der Benutzer wechselt auf den Tab “Mitglieder” innerhalb des Dialogs.
- Der Benutzer wählt über die Schaltfläche “Hinzufügen” einen weiteren Benutzer (”Mitglied-1”) aus, der Mitglied des Projekts werden soll.
- Der Benutzer speichert die Änderungen.
- Der Benutzer meldet sich ab.
- Der Benutzer meldet sich als Mitglied (”Mitglied-1”) an.
- Auf dem Dashboard sieht der Benutzer das Projekt “Meine Aufgaben”, zu welchem er hinzugefügt wurde.

## 3. Kategorien

### 3.1 Kategorie erstellen

- Der Benutzer navigiert auf die Detailansicht des Projekts “Meine wichtigsten Aufgaben”.
- Der Benutzer öffnet den Dialog zum Editieren des Projekt.
- Der Benutzer navigiert auf den Tab “Kategorien”.
- Der Benutzer legt die Kategorie “Unwichtig” an und vergibt ihr die Farbe Blau.
- Der Benutzer speichert die Kategorie.

### 3.2 Kategorie bearbeiten

- Der Benutzer editiert die Kategorie, ändert ihren Namen zu “Blocker” und vergibt ihr die Farbe Rot.
- Der Benutzer speichert die Änderungen.

## 4. Tickets

### 4.1 Ticket erstellen

- Der Benutzer navigiert auf die Detailansicht des Projekts “Meine wichtigsten Aufgaben”.
- Der Benutzer erstellt ein neues Ticket mit den folgenden Angaben in der Spalte “Offen”
    - Titel: Konzeption erstellen
    - Beschreibung: Eine Konzeption für eine App schreiben
    - Fälligkeitsdatum: heute

### 4.2 Kategorie löschen

- Der Benutzer weist diesem Ticket die die Kategorie “Blocker” zu.
- Der Benutzer löscht die Kategorie “Blocker” und öffnet im Anschluss das Ticket “Konzeption erstellen”. Die Kategorie wurde von diesem Ticket entfernt.

### 4.3 Zuweisung an andere Benutzer

- Der Benutzer öffnet die Detailsansicht des Tickets “Konzeption erstellen”
- Der Benutzer weist sich selbst das Ticket zu.
- Auf dem Dashboard findet er es unter der Übersicht der ihm zugewiesenen Aufgaben.
- Der Benutzer weist das Ticket einem anderen Benutzer zu.
- Das Ticket befindet sich nicht mehr auf seinem Dashboard.

## 5. Status (Spalten)

## 5.1 Status hinzufügen
- Der Benutzer fügt dem Projekt einen neuen Status mit dem Namen “Wichtig” hinzu und wählt ein Icon und eine Farbe aus.
- Der Benutzer speichert den Status.
- Der neue Status erscheint auf dem Projektboard.

## 5.2 Status bearbeiten
- Der Benutzer öffnet den Dialog zum Bearbeiten des Status, indem er auf den Namen in der Kopfleiste der Spalte klickt.
- Der Benutzer benennt die Spalte in “Unwichtig” um.
- Der Benutzer sieht die Änderung auf dem Projektboard.

## 5.3 Status löschen
- Der Benutzer fügt ein neues Ticket in einem Status hinzu.
- Der Benutzer öffnet den Dialog zum Editieren des Status.
- Der Benutzer löscht die Spalte.
- Alle Tickets aus der Spalte werden ebenfalls gelöscht.

## 6. Echtzeitaktualisierung

- Der Benutzer öffnet ein zweites Browserfenster mit der Anwendung.
- Der Benutzer verschiebt ein Ticket in die Spalte “Erledigt”.
- Der Benutzer kann die Aktualisierung im zweiten Browser-Tab in Echtzeit mitverfolgen.