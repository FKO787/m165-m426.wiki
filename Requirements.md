# Requirements (Technische Voraussetzungen)

> **Status:** Provisorisch — Stand: Frühe Projektphase.
> Abschnitte mit **TBD** müssen noch verifiziert oder ergänzt werden.

Diese Seite listet die Software, die lokal installiert sein muss, bevor das Projekt aufgesetzt werden kann.
Für die eigentlichen Konfigurationsschritte und -werte siehe [Configuration](Configuration).

---

## Benötigte Software

| Tool           | Mindestversion                   | Hinweis                                                                                      |
|----------------|----------------------------------|----------------------------------------------------------------------------------------------|
| JDK            | **25**                           | [Adoptium Temurin](https://adoptium.net/) o.ä.; Maven-Wrapper (`mvnw`) ist im Repo enthalten |
| Node.js        | **TBD** (schätzungsweise ≥ 20.x) | Genaue Mindestversion noch nicht festgelegt; Angular 21 erfordert eine aktuelle LTS-Version  |
| npm            | **11.11.0**                      | Wird mit Node.js mitgeliefert; `package.json` setzt `packageManager: npm@11.11.0`            |
| Docker         | aktuell                          | Für die PostgreSQL-Datenbank in der Entwicklungsumgebung                                     |
| Docker Compose | **v2+**                          | Bei modernem Docker Desktop inklusive (`docker compose`, ohne Bindestrich)                   |
| Git            | aktuell                          | Zum Klonen des Repositories                                                                  |

> **TBD:** Minimale Node.js-Version muss vom Team explizit festgelegt und hier nachgetragen werden.
