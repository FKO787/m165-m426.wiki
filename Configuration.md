# Configuration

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
./mvnw dependency:resolve       # Linux / macOS / Git Bash
mvnw.cmd dependency:resolve     # Windows CMD
```

> ⚠️ **JDK 25 muss als `JAVA_HOME` gesetzt sein**, sonst schlägt der Build mit "release version 25 not supported" fehl.
> Prüfen: `java -version` muss `25.x.x` ausgeben. Falls nicht, `JAVA_HOME` auf das Installationsverzeichnis von JDK 25 setzen:
> - Windows (PowerShell): `[System.Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Eclipse Adoptium\jdk-25.0.2.10-hotspot", "User")`
> - Danach neues Terminal öffnen.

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
./mvnw spring-boot:run          # Linux / macOS / Git Bash
mvnw.cmd spring-boot:run        # Windows CMD

# Frontend (aus frontend/)
npm start
# → http://localhost:4200
```

> ⚠️ **Aktueller Stand Backend:** `spring-boot-starter-web` ist noch nicht in `pom.xml` eingetragen. Das bedeutet: Das Backend kompiliert, verbindet sich zur Datenbank und beendet sich sofort wieder — es gibt noch keinen HTTP-Server und keinen Port 8080. Das `# → http://localhost:8080` oben gilt erst, sobald der Web-Starter hinzugefügt ist. Getestet: Bau und DB-Verbindung funktionieren korrekt.

### 1.5 Kurzübersicht: Typischer Start

```
1. docker compose up -d          (aus docker/postgres/)
2. ./mvnw spring-boot:run        (aus backend/)   ← beendet sich noch sofort (kein web starter)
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
| `spring.jpa.hibernate.ddl-auto` | `update`                                        | Schema wird beim Start auto-aktualisiert |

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
| Healthcheck                    | `pg_isready -U admin -d m165-m426_db` (Intervall: 10s, Timeout: 5s, Retries: 5) |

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
./mvnw spotless:apply     # Formatierung anwenden
./mvnw spotless:check     # Formatierung prüfen
```

---

## 4. Offene Konfigurationspunkte (TBD)

| ID | Thema                                                              | Abhängigkeit                               |
|----|--------------------------------------------------------------------|--------------------------------------------|
| C1 | Node.js-Mindestversion in Requirements dokumentiert (≥ 20.x, getestet mit v20.19.5) | ✅ erledigt |
| C2 | `spring-boot-starter-web` zu `pom.xml` hinzufügen (kein HTTP-Server ohne diesen) | **Blockiert** Backend-Entwicklung |
| C2b | Backend-Port explizit konfigurieren (`server.port`) | Erst relevant nach C2 |
| C3 | CORS-Konfiguration (Frontend 4200 ↔ Backend 8080)                  | Nötig sobald Frontend API-Calls macht      |
| C4 | Auth-Konfiguration (JWT-Secret, OAuth-Client-ID/-Secret)           | Architekturentscheid Auth-Mechanismus      |
| C5 | Umgebungsvariablen / `.env`-Support einführen                      | Nötig vor Deployment                       |
| C6 | NoSQL-Verbindungskonfiguration                                     | Falls M165 eine zweite Datenbank erfordert |
| C7 | Produktiv-Konfiguration (DB-Credentials via Env-Vars, Prod-Profil) | Deployment-Ziel noch unklar                |
