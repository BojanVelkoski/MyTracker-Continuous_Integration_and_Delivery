# MyTracker — личен дневник

Spring Boot (Maven) + PostgreSQL backend, React (Vite) frontend.

## Run

1. Database: `docker compose up -d` (PostgreSQL 17 on port 5432, db/user/password `mytracker`).
   Other database: set `DB_URL`, `DB_USER`, `DB_PASSWORD`.
2. Backend: run `MyTrackerApplication` in IntelliJ (JDK 21), or `mvnw spring-boot:run`. Runs on http://localhost:8080
3. Frontend while developing: `cd frontend`, `npm install`, `npm run dev`, then open http://localhost:5173
   (calls to `/api` go to the backend).
   `npm run build` writes the app into `src/main/resources/static`, so the backend serves it on :8080 as well.

## Backend layers

- `domain`: entities with their business rules (`model`), repositories (`repository`), business exceptions (`exception`).
- `application`: services with the use cases and transactions (`service`), records for input and output (`dto`).
- `web`: thin REST controllers (`controller`), session check (`security`), exception → HTTP mapping (`ErrorHandler`).

## API

| | |
|---|---|
| `POST /api/auth/register`, `/login`, `/logout`, `GET /api/auth/me` | session in an HttpOnly cookie |
| `GET /api/days` | dates that have content, newest first |
| `GET/PUT /api/days/{yyyy-mm-dd}` | notes, meals, supplements of a day |
| `GET /api/days/summary?year=&month=` | month summary, built fresh on every call |
| `POST /api/images` (multipart `files`, `date` / `folderId` / `notebook`) | upload pictures |
| `GET /api/images?date=`, `GET /api/images/notebook`, `GET /api/images/{id}/raw` | list / load pictures |
| `PUT /api/images/{id}/move`, `DELETE /api/images/{id}` | move to a folder / delete |
| `GET/POST /api/nodes`, `GET/PUT/DELETE /api/nodes/{id}` | notebook folders and files |
