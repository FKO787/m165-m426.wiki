> **Status:** Provisorisch — Stand: Frühe Projektphase.
> Abschnitte mit **TBD** müssen noch definiert oder ergänzt werden.

Diese Seite dokumentiert die Konfigurationsschritte sowie alle Konfigurationswerte und -dateien des Projekts.
Für die benötigte Software (JDK, Node.js, Docker, …) siehe [Requirements](Requirements).

---

## 1. Projekt aufsetzen

### 1.1 Repository klonen

```bash
git clone https://github.com/FKO787/m165-m426.git
cd m165-m426
```

### 1.2 Abhängigkeiten installieren

**Frontend:**
```bash
cd frontend
npm install
```

**Backend:**
Maven-Abhängigkeiten werden beim ersten Start automatisch heruntergeladen (Maven Wrapper im Repo enthalten). Optional vorab auflösen:
```bash
cd backend
./mvnw dependency:resolve       # Git Bash / Linux / macOS
```

> ⚠️ **`JAVA_HOME` muss auf JDK 21 zeigen** — `java -version` allein reicht nicht, da Maven `JAVA_HOME` verwendet, nicht den PATH.
> Prüfen: `echo $JAVA_HOME` (Git Bash) / `$env:JAVA_HOME` (PowerShell) → muss `…jdk-21…` ausgeben.
> Setzen (PowerShell, dauerhaft): `[System.Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Eclipse Adoptium\jdk-21.0.9.10-hotspot", "User")` → danach neues Terminal öffnen.

### 1.3 Datenbank starten

```bash
cd docker/postgres
docker compose up -d
```

Bereit, wenn `docker compose ps` den Container `m165-m426-postgres` als `healthy` zeigt.

**Stoppen:**
```bash
docker compose down             # Container stoppen (Daten bleiben)
docker compose down -v          # Container + Volume löschen
```

### 1.4 Projekt starten

Je eine Komponente pro Terminal:

```bash
# Backend (aus backend/)
./mvnw spring-boot:run          # Git Bash / Linux / macOS
.\mvnw.cmd spring-boot:run      # PowerShell
# (Windows CMD: mvnw.cmd spring-boot:run)

# Frontend (aus frontend/)
npm start
# → http://localhost:4200
```

### 1.5 Kurzübersicht: Typischer Start

```
1. docker compose up -d          (aus docker/postgres/)
2. ./mvnw spring-boot:run        (aus backend/)
3. npm start                     (aus frontend/)
4. Browser → http://localhost:4200
```

---

## 2. Konfigurationswerte

### 2.1 Backend (`backend/src/main/resources/application.properties`)

| Eigenschaft                     | Wert                                            | Hinweis                                  |
|---------------------------------|-------------------------------------------------|------------------------------------------|
| `spring.application.name`       | `m165-m426`                                     | —                                        |
| `spring.datasource.url`         | `jdbc:postgresql://localhost:5432/m165-m426_db` | DB muss laufen (Docker)                  |
| `spring.datasource.username`    | `admin`                                         | —                                        |
| `spring.datasource.password`    | `project@bztf`                                  | ⚠️ Nur für lokale Entwicklung            |
| `spring.jpa.hibernate.ddl-auto` | `create`                                        | Schema wird bei jedem Start neu erstellt — alle Daten werden gelöscht und durch `DatabaseInitializer` neu befüllt |

> ⚠️ **Achtung:** Die Zugangsdaten sind im Klartext in `application.properties`. Das ist für die lokale Entwicklung akzeptabel.
> Für produktive Umgebungen müssen diese durch Umgebungsvariablen oder ein Secrets-Management ersetzt werden.

> **TBD:** Sobald Authentifizierung implementiert ist (JWT, OAuth, …), kommen hier weitere Eigenschaften hinzu.

### 2.2 Datenbank (`docker/postgres/docker-compose.yml`)

| Parameter                      | Wert                                                                            |
|--------------------------------|---------------------------------------------------------------------------------|
| Docker Image                   | `postgres:18.3`                                                                 |
| Container-Name                 | `m165-m426-postgres`                                                            |
| Datenbank (`POSTGRES_DB`)      | `m165-m426_db`                                                                  |
| Benutzer (`POSTGRES_USER`)     | `admin`                                                                         |
| Passwort (`POSTGRES_PASSWORD`) | `project@bztf`                                                                  |
| Host-Port                      | `5432` → `5432` (Container)                                                     |
| Volume                         | `postgres_data` (persistent)                                                    |
| Healthcheck                    | `pg_isready -U admin -d m165-m426_db`                                           |

### 2.3 Frontend

**Angular CLI (`frontend/angular.json`)**

| Parameter                  | Wert              |
|----------------------------|-------------------|
| Dev-Server Port            | `4200` (Standard) |
| Source Root                | `src/`            |
| Component-Budget (initial) | max. 500 kB       |

**TypeScript (`frontend/tsconfig.json`)**

| Parameter            | Wert     |
|----------------------|----------|
| `target`             | `ES2022` |
| `strict`             | `true`   |
| `noImplicitOverride` | `true`   |

**Prettier (`frontend/.prettierrc`)**

| Parameter     | Wert                    |
|---------------|-------------------------|
| `printWidth`  | `100`                   |
| `singleQuote` | `false` (double quotes) |
| HTML-Parser   | Angular                 |

**ESLint (`frontend/eslint.config.js`)**

| Regel              | Wert                             |
|--------------------|----------------------------------|
| Component-Selector | kebab-case, Präfix `app`         |
| Directive-Selector | camelCase, Attribut-Präfix `app` |

---

## 3. Code Formatter Backend

Spotless Maven Plugin mit Eclipse-Formatter-Konfiguration (`eclipse-formatter.xml`):

| Parameter        | Wert        |
|------------------|-------------|
| Indent           | 4 Spaces    |
| Max. Zeilenlänge | 200 Zeichen |

```bash
./mvnw spotless:apply     # Formatierung anwenden (Git Bash)
./mvnw spotless:check     # Formatierung prüfen  (Git Bash)
```

> **Hinweis:** Code, der auf anderen Branches ohne Spotless entwickelt wurde (z.B. bei Merges), kann Formatierungsverstösse enthalten. `spotless:apply` nach jedem Merge empfohlen.

---

## 4. Offene Konfigurationspunkte (TBD)

| ID | Thema                                                              | Abhängigkeit                               |
|----|--------------------------------------------------------------------|--------------------------------------------|
| ~~C3~~ | ~~CORS-Konfiguration (Frontend 4200 ↔ Backend 8080)~~          | ✅ Erledigt — `@CrossOrigin` in `UserApi.java` gesetzt        |
| C4 | Auth-Konfiguration (JWT-Secret, OAuth-Client-ID/-Secret)           | Session-basierte Auth implementiert; JWT-Branch in Arbeit |
| C5 | Umgebungsvariablen / `.env`-Support einführen                      | Nötig vor Deployment                       |
| C6 | NoSQL-Verbindungskonfiguration                                     | Falls M165 eine zweite Datenbank erfordert |
| C7 | Produktiv-Konfiguration (DB-Credentials via Env-Vars, Prod-Profil) | Deployment-Ziel noch unklar                |
