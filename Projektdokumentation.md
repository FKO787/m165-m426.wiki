# Definition Projekt
## Rollenverteilung

### Product Owner

- Noah
- Verantwortlich für Backlog, Dokumentation und Priorisierung der Anforderungen

### Scrum Master

- Flavio
- Verantwortlich für Organisation der Sprint-Meetings und Koordination im Team

### Entwickler

- Noah
- Flavio
- Tobias
- Esteban

Verantwortlich für Implementierung, Testing, Reviews und Wartung der Applikation.

## Definition of Done

Eine User Story oder ein Issue gilt als abgeschlossen, wenn alle folgenden Kriterien erfüllt sind:

- Ein Reviewer des Frontends und ein Reviewer des Backends haben den Pull Request genehmigt
- Alle Review-Kommentare wurden bearbeitet und geklärt
- Sämtliche Tests werden erfolgreich ausgeführt
- Es bestehen keine Lint-Errors
- Die Anforderungen des zugehörigen Issues wurden gemäss den Reviewern vollständig umgesetzt
- Der Projektleiter hat den Pull Request gemerged
- Das zugehörige Issue wurde auf **Closed** gesetzt


## User-Stories
### U01 - Konto erstellen und bearbeiten
**Beschreibung**: Als Nutzer:in möchte ich ein Konto erstellen und bearbeiten können um die Applikation nutzen zu können.

#### Akzeptanzkriterien
- Account muss mit Email und Passwort erstellbar sein, wenn die Email noch nicht Genutzt wird.
- Login muss mit Account möglich sein.
- Nicht angemeldete Nutzer haben keinen Zugriff auf die Funktionen der Applikation.

### U02 - Account nur für Angehörige der Schule
**Beschreibung**: Als Schüler:in möchte ich, dass nur Angehörige meiner Schule einen Account erstellen können, damit Informationen intern bleiben.

### U03 - Profil erstellen und bearbeiten
**Beschreibung**: Als Nutzer:in möchte ich mein Profil mit Profilbild, Biografie und Interessen erstellen und bearbeiten können, damit andere mehr über mich erfahren.

#### Akzeptanzkriterien
- Das Nutzerprofil soll Informationen wie Profilbild, Biografie und Interessen enthalten.
- Nur angemeldete Nutzer sollen Profilbilder anderer sehen können.
- Profilinformationen sollen vom Besitzer bearbeitet werden können.
- Ein Nutzerprofil über eine Suche gesucht werden können.
- Ein Nutzer sollte andere Nutzerprofile betrachten können.

### U04 - Beiträge posten
**Beschreibung**: Als Schüler:in möchte ich Beiträge mit Text und Bildern posten können, damit ich Informationen und Erlebnisse teilen kann.

#### Akzeptanzkriterien
- Nur angemeldete Nutzer können den Chat nutzen.
- Nutzer sollen in einen globalen Chat Texte posten können
- Nutzer sollen in einen globalen Chat Bilder posten können
- Andere Nutzer sollen Nachrichten von anderen Nutzern sehen können

### U5 - Beiträge liken und kommentieren
**Beschreibung**: Als Nutzer:in möchte ich Beiträge anderer liken und kommentieren können, damit ich mit Mitschüler:innen interagieren kann.

### U6 - Inhalte moderieren
**Beschreibung**: Als Administrator:in möchte ich unangemessene Inhalte löschen oder sperren können, damit die Plattform sicher und respektvoll bleibt.


# Sprints

## Anmerkung
Sprint 1 und 2 beinhalten keine dokumentierten Weekly's. Diese wurden grundsätzlich immer durchgeführt jedoch vergessen zu dokumentieren. Abgesehen von wenigen Ausnahmen haben diese, wie ab Sprint 3 dokumenteirt, immer stattgefunden. Auch wurden einige Planings für kommende Sprints nicht korrekt durchgeführt da die definition vom Scrum System und Sprints nicht von allen verstanden wurde. Bei einer Wiederholung wäre die erste Handlung vor jeglicher Arbeit das klären aller unkarheiten über die anstehende Vorgehensweise.

## Sprint 1 Backlog
**U01**: Als Nutzer:in möchte ich ein Konto erstellen und bearbeiten können um die Applikation nutzen zu können.

### Sprint 1 Retrospektive

#### Was lief gut?
- Frontend Setup erfolgreich abgeschlossen
- Datenbank mit Docker erfolgreich eingerichtet
- Erste technische Basis für das Projekt geschaffen

#### Was lief schlecht?
##### Problem 1: Frontend Setup nicht konsistent erstellt
**Beschreibung:**
Das Frontend-Setup sollte mit allen Frameworks und Grundfunktionen erstellt werden.
Es gab Probleme mit verschiedenen Frameworks,
wesswegen viele Arbeitsschritte immer wieder aufgearbeitet werden mussten, um kompatibel mit der neuen Version zu sein.

**Ursache:**
Zu Beginn wurden Frameworks gewählt, ohne die Anforderungen genau zu definieren.
Entscheidungen wurden zu früh getroffen und später wieder geändert.
Obwohl wir es zuvor im Team besprochen haben, welche Versionen/Frameworks wir nehmen, gab es aufgrund von Meinungsverschiedenheiten und Kompatibilitätsproblemen immer wieder Änderungen.

**Erkenntnis:**
Häufige Änderungen am Setup verursachen unnötigen Aufwand.
Ein stabiles Grundsetup ist wichtiger als viele Features am Anfang.
Das Austesten der Versionen und das Informieren über die Version im Vorhinein würde viel Zeit sparen, damit danach so wenig wie möglich noch geändert werden muss.

**Verbesserungsmassnahme:**
- Änderungen am Setup dürfen nur nach Teamabsprache erfolgen.
- Neue Frameworks werden nur eingeführt, wenn ein konkreter Nutzen besteht.
- Vor der Einführung neuer Frameworks informiert sich das Team über Kompatibilität und Auswirkungen.


##### Problem 2: Review/Abnahme oberflächlich
**Beschreibung:**
Die Reviews und Abnahmen von Pull-Requests wurden jeweils nur kurz und nicht gründlich überprüft,
was zu Fehlern führte. Man wollte schnell vorwärtsmachen, obschon doch der Anfang des Projektes am wichtigsten für ein gründliches Setup wäre.

**Ursache:**
Kriterien für die Abnahme waren nicht definiert.
Fokus lag stärker auf Entwicklung als auf Qualitätssicherung.

**Erkenntnis:**
Klare Review-Kriterien verbessern die Codequalität.
Gute Reviews verhindern spätere Fehler, vor allem beim Setup sehr wichtig.

**Verbesserungsmassnahme:**
Vor dem Merge müssen mindestens zwei Teammitglieder den Code reviewen.
Codequalität wird bei Reviews gezielt überprüft.


## Sprint 2 Backlog
**U01**: Als Nutzer:in möchte ich ein Konto erstellen und bearbeiten können um die Applikation nutzen zu können.
### Sprint 2 Retrospektive

#### Was lief gut?
- Tabellenstruktur für Benutzer erfolgreich implementiert
- Mehr Erfahrung mit der verwendeten Technologie gesammelt
- Grundlegende Architektur des Projekts wurde erweitert
- Grunddesign der Register Page erfolgreich umgesetzt
- Erste API-Struktur erfolgreich aufgebaut

#### Was lief schlecht?
##### Problem 1: Frontend und Backend nicht vollständig integriert
**Beschreibung:**
Einzelne Komponenten waren fertig, das Gesamtsystem jedoch noch nicht integriert.
Die Benutzeroberfläche funktionierte teilweise, jedoch fehlte die Kommunikation mit dem Backend.

**Ursache:**
API-Endpunkte waren während der Frontend-Entwicklung noch nicht final definiert.
Änderungen an der API führten zu Anpassungen im Frontend.
Fokus lag zuerst auf Einzelkomponenten statt auf vollständigen Workflows.

**Erkenntnis:**
Frontend und Backend müssen frühzeitig gemeinsam getestet werden.
Schnittstellen zwischen Komponenten sollten früh definiert werden.
Vollständige User-Flows sind wichtiger als isolierte Einzelteile.

**Verbesserungsmassnahme:**
- Für neue Features werden zuerst Schnittstellen definiert.
- Features gelten erst als abgeschlossen, wenn Frontend und Backend verbunden sind.

##### Problem 2: Features fast fertig, aber nicht mergebar
**Beschreibung:**
Features waren funktional fast fertig, erfüllten aber noch nicht alle Anforderungen.
Die Implementierung funktionierte teilweise, war jedoch noch nicht stabil genug.
Testing und Review fanden erst spät statt.

**Ursache:**
Fehlende klare Kriterien für „fertig“.
Merge-Konflikte entstanden durch parallele Änderungen.
Fokus lag auf Entwicklung statt auf Abschluss.

**Erkenntnis:**
Kleine, abgeschlossene Tasks sind einfacher reviewbar.
Features sollten früher getestet werden.
Klare Abschlusskriterien verbessern die Planung.

**Verbesserungsmassnahme:**
- Pull Requests werden kleiner gehalten.
- Technische Anforderungen werden früher überprüft.

## Sprint 3 Backlog
**U01**: Als Nutzer:in möchte ich ein Konto erstellen und bearbeiten können um die Applikation nutzen zu können.

**U03**: Als Nutzer:in möchte ich mein Profil mit Profilbild, Biografie und Interessen erstellen und bearbeiten können, damit andere mehr über mich erfahren.

## Sprint 3 - 20.04.2026 Scrum Weekly

### Sprint-Ziel
- Login-System erweitern
- JWT-Authentifizierung implementieren
- Grundlage für den Global Chat erstellen

### Fortschritt

#### Flavio
**Done**
- Lokales Backend installiert
- Java Version auf Java 21 aktualisiert
- Spring Version aktualisiert

**In Progress**
- Loginpage implementiert
  - Pull Request offen
  - 1 Review ausstehend

#### Noah
**Done**
- JWT im Backend implementiert

**Todo**
- Letzten Backend-Task für den Global Chat implementieren

#### Tobias
**Todo**
- Review der Loginpage durchführen

#### Esteban
**Done**
- Loginpage Pull Request reviewed
- README erweitert
  - OneLiner fürs Ausführen des Projekts ergänzt

### Probleme / Blocker
- Mehrere Pull Requests warteten auf Reviews
- Frontend-Integration teilweise abhängig von offenen Backend-Änderungen


## Sprint 3 - 27.04.2026 Scrum Weekly

### Sprint-Ziel
- Frontend und Backend weiter integrieren
- JWT-Authentifizierung im Frontend einbauen
- Codequalität und Projektstruktur verbessern

### Fortschritt

#### Flavio
**Done**
- API Requests korrekt angebunden

**In Progress**
- Pull Request offen zur Review

#### Esteban
**Done**
- ESLint Konfiguration erstellt

#### Noah
**In Progress**
- JWT Token im Frontend integrieren

#### Tobias
**In Progress**
- Unterstützung bei Reviews und Testing

### Probleme / Blocker
- Frontend teilweise abhängig von offenen Pull Requests
- Integration zwischen Frontend und Backend benötigt zusätzliche Abstimmung


## Sprint 3 Review

### Demonstrierte Funktionen

- Login-System weiterentwickelt
- JWT-Authentifizierung im Backend implementiert
- API-Anbindung verbessert
- Projektstruktur und Codequalität verbessert

### Erhaltenes Feedback

- Die technische Umsetzung ist nachvollziehbar aufgebaut
- Die Benutzeroberfläche wirkt noch uneinheitlich
- Frontend und Backend sollten stärker integriert werden
- Die Navigation zwischen den Seiten könnte verbessert werden

### Übernahme ins Product Backlog

- Einheitliches Layout für Hauptseiten erstellen
- Navigation-Bar implementieren
- Frontend und Backend früher gemeinsam testen
- JWT-Integration im Frontend abschliessen


### Sprint 3 Retrospektive

#### Was lief gut?
- Die technische Basis des Projekts wurde weiter stabilisiert
- JWT-Authentifizierung konnte erfolgreich im Backend implementiert werden
- Die Loginpage wurde weitgehend umgesetzt
- Pull Requests und Reviews wurden regelmässiger verwendet
- Das Team arbeitete parallel an Frontend, Backend und Projektstruktur
- Die Codequalität wurde durch die ESLint-Konfiguration verbessert
- Das README wurde erweitert und das lokale Setup vereinfacht

#### Was lief schlecht?

##### Problem 1: Pull Requests und Reviews verzögerten den Fortschritt

**Beschreibung:**
Mehrere Pull Requests konnten nicht direkt gemerged werden, da Reviews ausstanden. Dadurch waren andere Aufgaben teilweise blockiert.

**Ursache:**
Reviews wurden nicht fest eingeplant und hatten teilweise keine klare Priorität. Zusätzlich waren einige Teammitglieder von offenen Änderungen anderer abhängig.

**Erkenntnis:**
Regelmässige und schnelle Reviews sind wichtig, damit andere Teammitglieder weiterarbeiten können. Offene Pull Requests können den gesamten Fortschritt verlangsamen.

**Verbesserungsmassnahme:**
- Pull Requests sollen innerhalb von spätestens zwei Tagen reviewed werden
- Reviews werden als feste Aufgabe im Sprint eingeplant
- Kleine Pull Requests sollen bevorzugt werden, um Reviews zu vereinfachen


##### Problem 2: Frontend und Backend waren noch nicht vollständig integriert

**Beschreibung:**
Mehrere Features funktionierten einzeln, waren jedoch noch nicht vollständig miteinander verbunden.
Die JWT-Integration im Frontend war noch in Arbeit.

**Ursache:**
Frontend und Backend wurden teilweise unabhängig voneinander entwickelt.
Änderungen an der API führten zu zusätzlichem Anpassungsaufwand im Frontend.

**Erkenntnis:**
Schnittstellen zwischen Frontend und Backend müssen früh definiert und getestet werden.
Regelmässige Integration verhindert spätere Probleme.

**Verbesserungsmassnahme:**
- Frontend und Backend sollen früher gemeinsam getestet werden
- API-Endpunkte werden vor der Integration dokumentiert
- Integrationstests werden während des Sprints durchgeführt


## Sprint 4 Backlog

**U01**: Als Nutzer:in möchte ich ein Konto erstellen und bearbeiten können um die Applikation nutzen zu können.

**U03**: Als Nutzer:in möchte ich mein Profil mit Profilbild, Biografie und Interessen erstellen und bearbeiten können, damit andere mehr über mich erfahren.

**U04**: Als Schüler:in möchte ich Beiträge mit Text und Bildern posten können, damit ich Informationen und Erlebnisse teilen kann.


## Sprint 4 - 04.05.2026 Scrum Weekly

### Sprint-Ziel
- Login-System final integrieren
- Grundlage für den globalen Chat erweitern
- Layout und Struktur der Hauptseiten verbessern

### Fortschritt

#### Flavio
**In Progress**
- Login-Page im Frontend
  - Pull Request in Review
  - 1 Review ausstehend

- Layout für Main-Pages
  - Navigation-Bar
  - Standard-Styles
  - Grundstruktur der Seiten

#### Esteban
**Done**
- Global-Messages Repository erstellt
  - Erweiterbar für weitere Chats
  - Wartbare Struktur aufgebaut

**In Progress**
- Pull Request vorbereiten

#### Noah
**In Progress**
- JWT im Frontend integrieren
  - Warten auf finale Login-Page

**Done**
- Projektdokumentation gemäss Bewertungskriterien erweitert

#### Tobias
**Nicht anwesend**

### Probleme / Blocker
- JWT-Integration abhängig von offener Login-Page
- Reviews verzögerten teilweise den Fortschritt
- Einzelne Features waren voneinander abhängig


## Sprint 4 - 11.05.2026 Scrum Weekly

### Sprint-Ziel
- Frontend und Backend weiter integrieren
- Globalen Chat vorbereiten
- Dokumentation und Projektstruktur verbessern

### Fortschritt

#### Flavio
**Done**
- Login-Page Pull Request reviewed

**In Progress**
- Layout für Main-Pages erweitern

**Todo**
- Frontend für globalen Chat in den Ferien umsetzen

#### Noah
**In Progress**
- Finale JWT-Integration im Frontend
  - Login-Page jetzt in main verfügbar

**Done**
- Dokumentation erweitert und verbessert

#### Esteban
**Done**
- Globaler Chat Pull Request bereit zur Review
- Rückmeldungen aus dem Pull Request korrigiert

**In Progress**
- Neue Backend-Tasks gemeinsam definieren

#### Tobias
**Krank**

### Probleme / Blocker
- Mehrere Features waren von abgeschlossenen Pull Requests abhängig
- Durch Abwesenheiten waren einzelne Aufgaben verzögert
- Integration zwischen Frontend und Backend benötigte zusätzliche Abstimmung

## Sprint 4 - 01.06.2026 Scrum Weekly

### Sprint-Ziel

- Globalen Chat fertigstellen
- JWT-Authentifizierung abschliessen
- Offene Pull Requests reviewen und mergen
- Projektdokumentation vervollständigen
- Release erstellen

### Fortschritt

#### Flavio

**In Progress**

- Backend Pull Request in Review
- JSON Web Token Pull Request überprüft

  - Wenige Kommentare offen
- Layout Pull Request bereit zur Review

**Todo**

- Chatansicht bis 03.06.2026 fertigstellen
- Release vorbereiten

#### Tobias

**In Progress**

- Nutzeransicht weiterentwickeln

**Todo**

- Nutzeransicht bis zum Release abschliessen

#### Noah

**Done**

- Projektdokumentation erweitert

**In Progress**

- JWT Pull Request verbessern
- JWT Pull Request mergen

#### Esteban

**Abwesend**

- Terminbedingt nicht anwesend

### Probleme / Blocker

- Mehrere Pull Requests befinden sich noch im Review-Prozess
- Fertigstellung einzelner Features abhängig von offenen Reviews
- Abwesenheit eines Teammitglieds reduziert die verfügbare Entwicklungskapazität

## Sprint 4 Review

### Demonstrierte Funktionen

- Login-System weiter integriert
- JWT-Authentifizierung im Frontend erweitert
- Grundlage für den globalen Chat geschaffen
- Layout der Hauptseiten verbessert

### Erhaltenes Feedback

- Die Login-Funktion ist nachvollziehbar aufgebaut
- Die Benutzeroberfläche wirkt noch uneinheitlich
- Die Navigation zwischen den Seiten könnte verbessert werden
- Die Validierung und die Fehlermeldungen könnten verbessert werden

### Übernahme ins Product Backlog

- Einheitliches Layout für alle Hauptseiten erstellen
- Navigation-Bar einführen
- Verbesserung der Registrierseite hinsichtlich Benutzerfreundlichkeit
  - Formularvalidierung verbessern
  - Fehlermeldungen verbessern


# Fortschrittsübersicht

Die Velocity konnte aufgrund der kleinen Teamgrösse und des überschaubaren Projektumfangs nicht sinnvoll gemessen werden.

Der Projektfortschritt wurde stattdessen über Sprint Backlogs, Pull Requests, Issues und Scrum Weeklys verfolgt.



# Projektabschluss

Nach Abschluss der Entwicklungsarbeiten wird ein finaler Pull Request vom Branch `main` auf den Branch `release/v1.0` erstellt.

Vor dem Merge werden nochmals alle offenen Pull Requests, Reviews und Tests überprüft. Anschliessend wird der finale Stand als Release veröffentlicht.

Mit dem erfolgreichen Merge auf den Release-Branch gilt das Projekt als abgeschlossen. Die definierten Anforderungen für den Projektumfang wurden umgesetzt und die Projektarbeit beendet.
