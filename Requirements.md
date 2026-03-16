# Requirements (Technische Voraussetzungen)

> **Status:** Provisorisch — Stand: Frühe Projektphase.

Diese Seite listet die Software, die lokal installiert sein muss, bevor das Projekt aufgesetzt werden kann.
Für die eigentlichen Konfigurationsschritte und -werte siehe [Configuration](Configuration).

---

## Benötigte Software

| Tool           | Mindestversion  | Hinweis                                                                                                                                                                                                                                                 |
|----------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JDK            | **25** (strikt) | [Adoptium Temurin 25](https://adoptium.net/) o.ä.; ältere Versionen (z.B. 21) funktionieren **nicht** — Maven bricht mit "release version 25 not supported" ab. Maven-Wrapper (`mvnw`) ist im Repo enthalten, JDK muss aber separat installiert werden. |
| Node.js        | **≥ 20.x**      | Getestet mit v20.19.5; Angular 21 erfordert eine aktuelle LTS-Version                                                                                                                                                                                   |
| npm            | **≥ 11.x**      | `package.json` setzt `packageManager: npm@11.11.0`; getestet mit 11.10.1 (funktioniert)                                                                                                                                                                 |
| Docker         | aktuell         | Für die PostgreSQL-Datenbank in der Entwicklungsumgebung                                                                                                                                                                                                |
| Docker Compose | **v2+**         | Bei modernem Docker Desktop inklusive (`docker compose`, ohne Bindestrich)                                                                                                                                                                              |
| Git            | aktuell         | Zum Klonen des Repositories                                                                                                                                                                                                                             |
