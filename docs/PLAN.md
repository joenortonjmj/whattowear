# WhatToWear — Project Plan (Java / Spring Boot portfolio project)

## Context
You're applying for a Junior Software Developer role at SBS (Java, Spring Boot, REST APIs, SQL, JUnit, Git, Maven, Linux, Docker, CI/CD, AWS, Agile, modeling/analytics). You want one portfolio project that shows those skills **and** teaches you Java for real, so you can explain every line in an interview.

**WhatToWear** solves your everyday problem: "It's 55°F and cloudy. I run cold, but I like shorts. What do I wear?" It pulls live weather (Open-Meteo: free, no API key), combines it with a detailed preference profile, and returns an outfit recommendation **with the reasons behind it**.

Decisions so far: interview prep added (see `docs/INTERVIEW_PREP.md`), Spring Boot + a simple web UI, Open-Meteo, an MVP in about 3 weeks part-time (15 sessions of about 2–3 hours), a learning-first pace (you're new to Java), concepts explained before you use them, and day-by-day tasks.

## How we'll work (the "smart human + AI" agreement)
- **You write the code.** Claude explains the concept first, then reviews what you wrote. Claude only writes boilerplate (config, Dockerfile, CI YAML) after you've read it and can explain it.
- Each day ends with: tests passing, a commit pushed, and 2–3 sentences in `docs/learning-log.md` (what you learned, plus one "interview talking point").
- Rule: if you can't explain a line, it doesn't get merged.
- Interview prep lives in [`docs/INTERVIEW_PREP.md`](INTERVIEW_PREP.md). At the end of each sprint, answer that sprint's questions out loud.
- Look things up in the official docs first (Spring guides, Baeldung, Oracle Java tutorials), then ask Claude. That's the habit employers want to see.

---

## Part 1 — Concepts primer (read the matching entry before each day)
Each entry covers what it is, why it exists, and where it shows up in WhatToWear.

### Java foundations
- **JDK / JVM:** The JDK is your toolbox (the `javac` compiler plus libraries). The JVM runs the compiled bytecode. *Why it exists:* write once and run on any OS, which is why government and enterprise systems rely on Java. *In WTW:* JDK 21.
- **Class vs. object:** A class is a blueprint (`UserProfile`). An object is one actual thing built from it (Joe's profile).
- **Encapsulation:** Fields are private and changed only through methods, so the object protects its own rules (for example, the sensitivity offset can never go above ±10).
- **Interface + polymorphism:** An interface is a contract ("anything that is a `ClothingRule` has `apply(context)`"). Many classes can fulfill it differently, and the engine just loops over "rules" without caring which one it has. *Why it exists:* you add a new rule without touching the engine (the open/closed principle). **This is the heart of WTW and your best OOP interview story.**
- **Records:** Compact, immutable data classes (`record WeatherSnapshot(double tempF, double windMph, ...)`). *Why they exist:* they replace about 50 lines of getters, equals, and hashCode. They're good for data that shouldn't change.
- **Enums:** A fixed set of named values (`TemperatureSensitivity { RUNS_COLD, NEUTRAL, RUNS_HOT }`). They're safer than strings because typos fail at compile time.
- **`Optional`:** A box that may be empty. A rule returns `Optional<Suggestion>` because it might not apply, and you skip `null` and the `NullPointerException` that comes with it.
- **Collections and streams:** `List`, `Map`, and `.stream().filter().map()`. You'll use them to gather rule results.

### Build and tooling
- **Maven:** A build tool. `pom.xml` lists dependencies (libraries Maven downloads for you) and runs the lifecycle: `compile → test → package (.jar) → verify`. `./mvnw` is the Maven *wrapper*, so everyone uses the same Maven version. *Why it exists:* without it you'd hand-download jars and write build scripts yourself.
- **Git:** It saves snapshots (commits) of your code. A *branch* is a parallel line of work, and a *pull request (PR)* asks to merge a branch, which is where code review happens. *In WTW:* one branch and one PR per GitHub Issue.
- **Linux terminal:** `cd`, `ls`, `cat`, `grep`, `curl`, `ps`, `chmod`, environment variables. The SBS servers almost certainly run Linux, and you'll run everything from the terminal.

### Spring Boot and web
- **Framework vs. library:** You call a library. A framework calls *your* code. Spring calls your controllers when HTTP requests arrive.
- **Dependency Injection (DI) / Inversion of Control:** Your classes don't create their own helpers with `new`. Instead, Spring creates them (they're called "beans") and hands them in through constructors. *Why it exists:* it keeps classes loosely coupled and lets tests swap in fakes. *In WTW:* `RecommendationService` receives an `OpenMeteoClient` and a `UserRepository` without creating them.
- **Annotations:** Labels like `@RestController`, `@Service`, and `@Autowired` that tell Spring what a class is for.
- **Spring Boot:** Spring with sensible defaults. *Starters* bundle dependencies, *auto-configuration* sets them up, and an embedded Tomcat web server lets you run a jar with no separate server install.
- **HTTP + REST:** REST treats data as *resources* with URLs (`/api/users/42`) and HTTP verbs (GET reads, POST creates, PUT replaces, DELETE removes). Status codes report the outcome: 200 OK, 201 Created, 400 bad input, 404 not found, 500 server error.
- **JSON + Jackson:** JSON is the text format APIs speak. Jackson converts Java objects to and from JSON automatically.
- **Layered architecture:** **Controller** (HTTP in and out) → **Service** (business logic) → **Repository** (database). *Why it exists:* each layer has one job, so you can test the recommendation logic without a web server or a database.
- **DTO vs. entity:** An entity mirrors a database table. A DTO (data transfer object) is the shape you send over the API. Keeping them separate means a database change doesn't break your API.
- **`RestClient`:** Spring's tool for *calling* other APIs. You'll use it to call Open-Meteo.
- **Validation:** `@NotNull`, `@Min(0)`, and `@Valid` reject bad input with a 400 before it reaches your logic.
- **`@ControllerAdvice`:** One central place that turns exceptions into clean JSON error responses.
- **OpenAPI / Swagger UI:** Auto-generated, clickable API docs at `/swagger-ui.html`.
- **Thymeleaf:** Server-side HTML templates. Java fills in the page before sending it, so you don't need a separate JavaScript framework.

### Data
- **Relational database / SQL:** Tables, rows, primary keys, and foreign keys (`preferences.user_id → users.id`). You'll practice `SELECT`, `JOIN`, `INSERT`, and `UPDATE` in `psql`.
- **PostgreSQL:** A widely used open-source relational database.
- **JPA / Hibernate (ORM):** It maps Java classes to tables, so `userRepository.save(user)` writes SQL for you. *Tradeoff:* it's convenient, but you still need to know the SQL it generates, which is an interview favorite.
- **Flyway migrations:** Versioned SQL files (`V1__create_users.sql`, `V2__add_feedback.sql`) applied in order. *Why they exist:* every environment (laptop, CI, AWS) ends up with the same schema. This is configuration management for the database.
- **Transactions:** All-or-nothing groups of database writes (`@Transactional`).

### Testing
- **Test pyramid:** Many fast *unit* tests (one class), fewer *integration* tests (several parts together), and very few end-to-end tests.
- **JUnit 5:** It runs tests, and `assertEquals` / `assertThat` checks results. `@ParameterizedTest` runs one test over many input rows, which is great for weather scenarios.
- **Mockito:** It creates fake versions of dependencies, so you test one class on its own.
- **MockMvc:** It sends fake HTTP requests to controllers without starting a real server.
- **WireMock:** A fake Open-Meteo server, so tests never depend on the internet or the real weather.
- **Testcontainers:** It starts a real Postgres in Docker for integration tests, then throws it away.

### Delivery
- **Docker:** An *image* is a packaged app plus everything it needs. A *container* is a running image. *Why it exists:* "works on my machine" becomes "works everywhere." A **Dockerfile** builds the image, and **docker-compose** runs the app and Postgres together.
- **CI/CD:** *Continuous Integration* builds and tests every push automatically (GitHub Actions). *Continuous Delivery/Deployment* automatically ships passing builds to an environment.
- **Agile / Scrum:** Work is split into short *sprints* (we'll use 1 week). The *backlog* is the list of Issues, *sprint planning* picks which ones come next, a *standup* is a daily "yesterday / today / blockers," and a *retro* asks what to improve. You'll do a solo version on a GitHub Projects board.
- **AWS (stretch):** Rented cloud infrastructure. *App Runner / Elastic Beanstalk* runs your container, *RDS* is managed Postgres, *SSM Parameter Store* holds configuration and secrets, and *IAM* controls who can do what.

---

## Part 2 — What we're building

### Architecture
```
Browser (Thymeleaf pages) ──► Spring Boot app (com.whattowear)
                               ├─ web/        Controllers (REST JSON + UI pages)
                               ├─ user/       UserProfile, Preferences (entity, repo, service, DTOs)
                               ├─ weather/    OpenMeteoClient, WeatherSnapshot, geocoding
                               ├─ recommend/  RecommendationEngine, ClothingRule + rules
                               ├─ feedback/   TOO_COLD / JUST_RIGHT / TOO_HOT → tunes the offset
                               └─ common/     exceptions, @ControllerAdvice
                               ├──► Open-Meteo API     └──► PostgreSQL (Flyway)
```
Project location: `/home/user/whattowear`. We push to your GitHub repo every day because this container is temporary.

### The model
1. **Weather input:** temperature, apparent ("feels like") temperature, wind speed and gusts, humidity, precipitation probability, UV index, cloud cover, and the next ~12 hours of the hourly forecast.
2. **Personal feels-like:** `apparentTemp + sensitivityOffset + windAdjust + rainAdjust`. The `sensitivityOffset` starts from onboarding and **changes with feedback**.
3. **Rules:** one or more `ClothingRule` implementations per zone (top, bottom, outer layer, footwear, accessories). Examples:
   - Shorts if personal feels-like ≥ `shortsThreshold` (default 68°F; yours might be 55°F).
   - A windbreaker if gusts are over 20 mph; a rain jacket if precipitation probability is at least 40%.
   - Sunglasses and sunscreen if UV ≥ 6.
   - "Bring a layer" if the temperature drops 10°F or more within the forecast window.
4. **Output:** a `Recommendation` record with items per zone, plus a human-readable `reasons` list.

### REST API (MVP)
`POST /api/users` · `GET /api/users/{id}` · `PUT /api/users/{id}/preferences` · `GET /api/locations?query=` · `GET /api/weather?lat=&lon=` · `GET /api/users/{id}/recommendation?hours=12` · `POST /api/users/{id}/feedback` · `GET /api/health`

---

## Part 3 — Day-by-day tasks (about 2–3 hours each)

### Sprint 1 (Week 1): Foundations + the engine in pure Java

**Day 1 — Tools, Linux, Git, Agile board** *(read: JDK/JVM, Git, Linux terminal, Agile)*
- [ ] Install JDK 21 (Temurin), IntelliJ IDEA Community, and Git. On Windows, also install WSL Ubuntu.
- [ ] Do 30 minutes of terminal practice: `pwd`, `ls -la`, `mkdir`, `cat`, `grep`, `curl`, `echo $PATH`.
- [ ] Run `git config` for your name and email. Create the `whattowear` GitHub repo with a README and a Java `.gitignore`.
- [ ] Create a GitHub Projects board (Backlog / In Progress / Done) and one Issue per day below.
- **Done when:** `java -version` shows 21, and the repo is cloned locally.

**Day 2 — First Spring Boot app** *(read: Maven, framework vs. library, Spring Boot, annotations, HTTP/REST)*
- [ ] Generate the project at start.spring.io (Maven, Java 21, Web, Validation, Thymeleaf, Actuator). Add Data JPA, Postgres, and Flyway later, on Day 9.
- [ ] Tour `pom.xml`, `WhatToWearApplication.java`, and `application.yml`.
- [ ] Run `./mvnw spring-boot:run` and hit `/actuator/health` with curl.
- [ ] Write a `HealthController` that returns `{"status":"UP","app":"whattowear"}`, plus one MockMvc test.
- [ ] Make your first branch → commit → PR → merge.
- **Done when:** `./mvnw test` passes, and the PR is merged.

**Day 3 — Domain types: records and enums** *(read: class vs. object, records, enums, encapsulation)*
- [ ] Create the enums `TemperatureSensitivity`, `ClothingZone`, and `FeedbackRating`.
- [ ] Create the records `WeatherSnapshot`, `Preferences` (thresholds, sensitivity, layering preference, rain tolerance), and `Suggestion(zone, item, reason)`.
- [ ] Write `FeelsLikeCalculator` with the personal feels-like formula, and give it 5+ unit tests.
- **Done when:** you can explain record vs. class, and why the calculator is easy to test.

**Day 4 — The `ClothingRule` interface + first rules** *(read: interface + polymorphism, Optional)*
- [ ] Write `interface ClothingRule { Optional<Suggestion> apply(RuleContext ctx); }`.
- [ ] Implement `BottomRule` (shorts / pants / thermal) and `TopRule` (tee / long sleeve / sweater).
- [ ] Write a `@ParameterizedTest` with a CSV table: temperature, sensitivity, threshold → expected item.
- **Done when:** at least 10 scenario rows pass.

**Day 5 — The rest of the rules + `RecommendationEngine`; sprint review** *(read: collections and streams, test pyramid, JUnit)*
- [ ] Implement `OuterLayerRule`, `FootwearRule`, `AccessoriesRule`, and `ForecastChangeRule`.
- [ ] Write `RecommendationEngine`, which takes `List<ClothingRule>`, streams over them, and builds a `Recommendation` with its reasons.
- [ ] Write a test for the scenario "55°F, 22 mph gusts, runs cold, shorts threshold 55" and check the expected outfit and reasons.
- [ ] Hold the Sprint 1 review and retro in the learning log. Plan Sprint 2 by moving Issues on the board.
- **Done when:** the engine works with **zero Spring code**, and everything is green.

### Sprint 2 (Week 2): Live weather, database, and the API

**Day 6 — Calling Open-Meteo** *(read: JSON + Jackson, DTO vs. entity, RestClient, DI)*
- [ ] Use `curl` against the Open-Meteo forecast URL for your city and read the JSON.
- [ ] Create DTO records that match the response (`current`, `hourly`).
- [ ] Add a `RestClient` bean in `config/` and write `OpenMeteoClient.fetch(lat, lon)` → `WeatherSnapshot`.
- [ ] Keep the base URL in `application.yml` (it's configuration, so it doesn't belong in code).
- **Done when:** a temporary `CommandLineRunner` prints live weather, then you delete it.

**Day 7 — Testing the client with WireMock** *(read: Mockito, WireMock)*
- [ ] Save a sample Open-Meteo response as `src/test/resources/open-meteo-sample.json`.
- [ ] Write a WireMock test that checks the JSON is mapped correctly.
- [ ] Handle failures: a 5xx response or a timeout raises `WeatherUnavailableException`, and you test that too.
- **Done when:** the tests pass with your Wi-Fi off.

**Day 8 — The first real endpoint** *(read: layered architecture, `@ControllerAdvice`, OpenAPI)*
- [ ] Register the rules and the engine as Spring beans. Spring injects `List<ClothingRule>` automatically, which is a good moment to see how DI works.
- [ ] Add `RecommendationService` (weather + default preferences → engine) and a `GET /api/recommendation?lat=&lon=` controller.
- [ ] Add springdoc-openapi and try the endpoint in Swagger UI.
- [ ] Write a MockMvc test with a mocked service.
- **Done when:** your browser shows a real recommendation for your city.

**Day 9 — PostgreSQL, SQL, and Flyway** *(read: relational DB/SQL, Postgres, Flyway, Docker basics)*
- [ ] Write a `docker-compose.yml` with only Postgres for now, then run `docker compose up -d`.
- [ ] Connect with `psql`. Create a table by hand, insert rows, and run a JOIN query.
- [ ] Add the Data JPA, Postgres, and Flyway dependencies.
- [ ] Write `V1__create_users_and_preferences.sql` **by hand** (primary keys, a foreign key, NOT NULL, CHECK constraints).
- **Done when:** the app starts, and `\dt` in psql shows the tables plus `flyway_schema_history`.

**Day 10 — JPA entities and repositories** *(read: JPA/Hibernate, transactions)*
- [ ] Create the `UserProfile` and `PreferencesEntity` entities (one-to-one) and a `UserRepository extends JpaRepository`.
- [ ] Write `UserService` with `@Transactional`, plus entity ↔ DTO mapping.
- [ ] Turn on `spring.jpa.show-sql` and read the SQL Hibernate generates.
- **Done when:** a test saves a user, loads it back, and the logged SQL makes sense to you.

**Day 11 — User and preferences API, validation, errors** *(read: REST status codes, validation)*
- [ ] Add `POST /api/users` (returns 201 + Location header), `GET /api/users/{id}` (404 if missing), and `PUT /api/users/{id}/preferences`.
- [ ] Add validation on the DTOs, for example `@Min(30) @Max(90)` on thresholds.
- [ ] Add a `GlobalExceptionHandler` that returns `{error, message, timestamp}` JSON.
- [ ] Change the recommendation endpoint to `GET /api/users/{id}/recommendation`.
- [ ] Write MockMvc tests for the 201, 400, and 404 cases.
- **Done when:** sending bad input returns a clean 400 that explains what's wrong.

**Day 12 — Feedback loop + full integration test; sprint review** *(read: Testcontainers)*
- [ ] Write `V2__create_feedback.sql`, the `Feedback` entity, and `POST /api/users/{id}/feedback`.
- [ ] Add the logic: TOO_COLD moves the offset −1°F and TOO_HOT moves it +1°F, capped at ±10. Store every feedback row so the history can be analyzed later.
- [ ] Write a Testcontainers integration test: create a user → recommend → send TOO_COLD → recommend again, and check that the outfit got warmer.
- [ ] Hold the Sprint 2 review and retro, and plan Sprint 3.
- **Done when:** the end-to-end test passes against a real Postgres.

### Sprint 3 (Week 3): Containerize, UI, CI, ship

**Day 13 — Docker the whole app + geocoding** *(read: Docker images vs. containers, Dockerfile)*
- [ ] Write a multi-stage `Dockerfile`: build with Maven, then run on a slim JRE image.
- [ ] Add the app service to `docker-compose.yml`, with configuration passed in as environment variables.
- [ ] Add `GET /api/locations?query=Baltimore` using the Open-Meteo geocoding API, with a WireMock test.
- **Done when:** after a fresh clone, `docker compose up` alone runs everything.

**Day 14 — Thymeleaf UI** *(read: Thymeleaf, server-side rendering)*
- [ ] Build a shared layout template with simple CSS (for example Pico.css or plain CSS).
- [ ] Build the onboarding questionnaire: city search, "do you run cold?", shorts/pants limits, layering, rain tolerance, activity level.
- [ ] Build the "What should I wear?" page with an outfit card per zone, the reasons, and the next-12-hours note.
- [ ] Add the feedback buttons (too cold / just right / too hot).
- **Done when:** someone else can finish onboarding and get an outfit without your help.

**Day 15 — CI, README, release; final retro** *(read: CI/CD)*
- [ ] Add `.github/workflows/ci.yml`, which runs `./mvnw verify` on every push and PR, then a Docker image build.
- [ ] Write the README: the problem, a screenshot or GIF, the architecture diagram, `docker compose up`, a Swagger link, a "skills demonstrated" table, and "what I'd do next."
- [ ] Do your own full code-review pass, then run `/code-review` as a second opinion and fix what's valid.
- [ ] Tag `v1.0.0` and write release notes. Hold the final retro in the learning log.
- **Done when:** CI is green, and the README alone is enough for a stranger to run the app.

### After the MVP (stretch, in priority order)
1. **AWS deploy:** App Runner (or Elastic Beanstalk) + RDS Postgres + SSM Parameter Store, with a deploy step added to CI.
2. **Wardrobe:** `ClothingItem` with category, warmth 1–5, waterproof, and windproof, so the engine picks your actual clothes.
3. **Caching:** cache weather with Spring Cache + Caffeine for 10 minutes. Measure before and after.
4. **Spring Security login:** each person sees only their own profile.
5. **Day planner:** "I'm out from 8am to 7pm" picks clothes for the whole forecast window.

---

## Verification
- `./mvnw verify` runs all the tests: unit, MockMvc, WireMock, and Testcontainers.
- After a fresh clone, `docker compose up` works, and `curl localhost:8080/api/health` returns UP.
- In Swagger UI: create a user → set preferences → get a recommendation whose reasons match your city's real weather.
- In the UI: onboarding → recommendation → "too cold" → the next recommendation is warmer.
- The GitHub Actions run is green on `main`, and `docs/learning-log.md` has an entry for each of the 15 days.
