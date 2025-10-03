# Spring Boot + Vue 3 Starter

Eine schlanke Full‑Stack‑Vorlage mit **Spring Boot (REST‑API)** und **Vue 3 (Vite)**. Ideal als Basis für CRUD‑Apps, Prototypen oder Lehrprojekte. Backend standardmäßig mit **H2‑In‑Memory‑DB**, Frontend mit **Axios** und **Vite‑Proxy** auf `/api`.

## 🚀 Features
- Spring Boot 3, REST‑Controller, Validation
- JPA + H2 (optional: Postgres‑Konfiguration siehe unten)
- Beispiel‑Entity **Task** inkl. CRUD‑Endpoints
- Vue 3 + Vite, Axios‑Client, einfache Task‑Liste
- CORS‑Konfiguration & Vite‑Proxy für lokale Entwicklung

## 🧰 Tech‑Stack
- **Backend:** Java 17+, Spring Boot 3, Spring Web, Spring Data JPA, Validation, Lombok, H2
- **Frontend:** Vue 3, Vite, Axios
- **Build/Tools:** Maven, Node.js 18+

## ✅ Voraussetzungen
- **Java 17+**
- **Maven 3.9+**
- **Node.js 18+** (inkl. npm)

## 📁 Projektstruktur
```
spring-vue-app/
├─ backend/
│  ├─ pom.xml
│  └─ src/main/java/com/example/app/... (API, Service, Repo, Model)
│  └─ src/main/resources/application.properties
└─ frontend/
   ├─ package.json
   ├─ vite.config.js
   └─ src/(App.vue, components/TaskList.vue, api.js, main.js)
```

## 🏁 Schnellstart
```bash
# 1) Backend starten
cd backend
mvn spring-boot:run        # → http://localhost:8080

# 2) Frontend starten
cd ../frontend
npm install
npm run dev                # → http://localhost:5173
```
> Der Vite‑Dev‑Server proxyt Requests von `/api` automatisch an `http://localhost:8080`.

## 🔌 API (Beispiel)
**Basis‑URL:** `http://localhost:8080/api/tasks`

**Model (Task)**
```json
{
  "id": 1,
  "title": "Beispiel",
  "completed": false
}
```

**Endpoints**
- `GET /api/tasks` – Liste aller Tasks
- `POST /api/tasks` – Task anlegen
- `PUT /api/tasks/{id}` – Task aktualisieren
- `DELETE /api/tasks/{id}` – Task löschen

**cURL‑Beispiele**
```bash
# Alle Tasks
curl http://localhost:8080/api/tasks

# Anlegen
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Neu","completed":false}'

# Aktualisieren
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Neu (done)","completed":true}'

# Löschen
curl -X DELETE http://localhost:8080/api/tasks/1
```

## ⚙️ Konfiguration
### Backend (`backend/src/main/resources/application.properties`)
```properties
spring.application.name=app

# H2 In-Memory DB
spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
spring.h2.console.path=/h2

spring.jackson.serialization.indent_output=true
```

### CORS (`CorsConfig`)
- Erlaubt `http://localhost:5173` (Vite) auf `/api/**` mit GET/POST/PUT/DELETE/PATCH.

### Frontend (`frontend/vite.config.js`)
```js
export default defineConfig({
  server: {
    proxy: {
      '/api': 'http://localhost:8080'
    }
  }
})
```

## 🐘 Optional: PostgreSQL statt H2
1. Dependency in `pom.xml` ergänzen (falls nicht vorhanden):
```xml
<dependency>
  <groupId>org.postgresql</groupId>
  <artifactId>postgresql</artifactId>
  <scope>runtime</scope>
</dependency>
```
2. `application.properties` anpassen:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/app
spring.datasource.username=app
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
```
3. DB anlegen und starten (z. B. lokal oder via Docker).

## 🏗️ Build & Produktion
```bash
# Backend als JAR bauen
cd backend
mvn clean package     # target/app-0.0.1-SNAPSHOT.jar

# Frontend builden
cd ../frontend
npm run build         # erstellt dist/
```
Typisch werden `frontend/dist` (statisches Bundle) von einem Webserver (z. B. Nginx) ausgeliefert und das Spring‑Boot‑Backend separat betrieben. Alternativ kann das Frontend auch ins Boot‑Jar integriert werden (nicht Teil dieser Vorlage).

## 🔍 Nützliche Befehle
```bash
# Backend Tests (falls vorhanden)
mvn test

# Linter/Format (je nach Setup)
# npm run lint
```

## 🧪 Erweiterungen (Ideen)
- Authentifizierung (Spring Security, JWT)
- Paging/Sorting (Spring Data), DTOs/MapStruct
- Globales Fehler‑Handling (ControllerAdvice)
- Docker/Docker‑Compose für DB + Services

## 🛠️ Troubleshooting
- **Port belegt (8080/5173):** Prozess beenden oder Port in `application.properties`/Vite ändern.
- **CORS‑Fehler:** Origin/Proxy prüfen; `CorsConfig` und `vite.config.js` beachten.
- **Axios 404:** Base‑URL `/api` verwenden und Backend läuft?
- **H2 Konsole:** `http://localhost:8080/h2` (JDBC‑URL siehe Properties)

## 📜 Lizenz
Wähle eine Lizenz (z. B. MIT) und füge eine `LICENSE` hinzu.

## 👤 Autor & Kontakt
Tanja Koschevnikov — TUHH Projekte (Java/Frontend/Backend), Python (Pandas, Keras) u. a.

