## Git Messages

Commit Messages beschreiben, was in einem Commit verändert wurde. Damit sie auf einem Blick verstehen werden können, sollten sie mit einem einheitlichen Schema und auf Englisch geschrieben werden. Das Schema sieht wie folgt aus:

```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

### Type

Der **`<type>`** beschreibt die <ins>Art des Commits</ins> und den Zweck und Auswirkung der Änderungen. Es muss einer der folgenden Werte sein:

**`feat`**  
Ein <ins>neues Feature</ins> im Projekt

**`fix`**  
Eine <ins>Fehlerbehebung</ins> im Code

**`refactor`**  
<ins>Logische Änderungen</ins> im Code, die weder einen Fehler beheben noch ein Feature hinzufügen   
_(Extrahieren von Logik zu einer anderen oder neuen Methode, Inline von Code)_

**`test`**  
Änderungen im <ins>Code für Tests</ins>  
Alles, was für Testcode `feat`, `fix` oder `refactor` wäre, wird stattdessen mit `test` markiert.

**`comments`**  
Änderungen von <ins>Kommentare und Beschreibungen</ins> im Code

**`style`**  
<ins>Stylistische Änderungen</ins> im Code, die keinen Einfluss auf die Logik haben   
_(Einzug, Leerzeichen und Semikolons, Formatierung, Reihenfolge von Methoden, Namensänderungen)_

**`build`**  
Änderungen im Projekt, die sich auf das <ins>Buildsystem und externe Abhängigkeiten</ins> auswirken   
_(Neue Abhängigkeiten, Versionenänderungen, Konfiguration der Formatierer)_

**`docs`**  
Änderungen an der <ins>Dokumentation</ins>  
_(README, Wiki, Projektbeschreibung)_

#### Scope

Der **`[scope]`** ist optional. Es soll den Kontext genauer beschreiben, wie z. B. `architecture`, `ui`, `security`. Es wird mit Klammern umschlossen. 

### Description

Die **`<description>`** ist die kurz und knappe Beschreibung der Änderungen, und wird wie folgt aufgebaut:
- Es wird die imperative Gegenwartsform verwendet: "_change_", nicht "_changed_" oder "_changes_"
- Der erste Buchstabe wird kleingeschrieben
- Kein Punkt (.) am Ende
- Möglichst in einem Satz
- Methoden werden so erwähnt: "namedMethod()"

### Body

Der **`[body]`** ist optional. Wenn eine Begründung oder zusätzliche Details nötig sind, kann hier eine detaillierte Beschreibung der Änderungen eingefügt werden. Es wird davor eine Leerzeile gesetzt, und verwendet weiterhin die imperative Gegenwartsform, dafür aber mit vollständigen Sätze und Schlusspunkt.

### Footer

Der **`[footer]`** ist optional. Wird in diesem Commit ein Issue verändert, kann es hier referenziert werden. Mit dem Befehl "Closes" oder "Reopens", gefolgt von der Referenz zur Issue, kann es automatisch geöffnet bzw. geschlossen werden. Sind mehrere Issues gleichzeitig betroffen, werden sie mit einem Komma getrennt:
- Closes #123, #456, #789

### Beispiele

`feat: add user confirmation before deleting account`

`feat(ui): add navbar and drawer`

`fix: prevent division by null`

`fix: use correct name for wrongly named setter`

`refactor(utils): add new DateFormatter class, move date formatting there`

`style: rename oldName() to newName()`

`style: properly apply new formatting`

`docs: add image examples`

`build: update to Java 25, adjust code where required`

```
fix(ui): replace navbar with sidebar

Navbar has problematic compatibility with internal packages.

Closes #123
```

### Links

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Angular  Commit Message Guideline](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
