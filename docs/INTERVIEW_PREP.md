# WhatToWear — Interview Prep (SBS Junior Software Developer)

This doc grows with the project. After each day, add one talking point to `docs/learning-log.md`, and once a milestone is done, practice its questions **out loud**. The answers below are *outlines*, not scripts: write your own answer in your own words, then check it against the outline. An interviewer can tell a memorized answer from an understood one within two follow-up questions.

---

## 1. How WhatToWear maps to the job posting

| Posting asks for | Where WhatToWear proves it | Milestone |
|---|---|---|
| Java + OOP principles | `ClothingRule` interface, records, enums, encapsulated `Preferences` | Sprint 1 (Days 3–5) |
| Design, develop, test, debug | Rules engine built test-first, parameterized scenario tests | Days 3–5 |
| RESTful APIs, web apps | Spring Boot REST API + Thymeleaf UI | Days 8, 11, 14 |
| Software integration across systems | Calling the external Open-Meteo API, handling its failures | Days 6–7, 13 |
| SQL / databases | Hand-written Flyway migrations, JPA, reading generated SQL | Days 9–10, 12 |
| Unit + integration testing, QA | JUnit 5, Mockito, MockMvc, WireMock, Testcontainers | Every day |
| Troubleshooting defects / performance | Timeout + 5xx handling; (stretch) caching measured before/after | Days 7, stretch |
| Deployments + configuration management | Docker, docker-compose, env-var config, Flyway versioned schema | Days 9, 13 |
| CI/CD | GitHub Actions running `./mvnw verify` + image build | Day 15 |
| Unix/Linux | All work done from the terminal; app runs in Linux containers | Day 1 onward |
| Git / version control | Branch → PR → review → merge for every task | Day 1 onward |
| Code reviews | Self-review + reviewed PRs, review notes in PR history | Every PR |
| Agile (sprints, standups, retros) | GitHub Projects board, 3 one-week sprints, retros in the learning log | Days 1, 5, 12, 15 |
| Technical documentation | README, architecture diagram, Swagger/OpenAPI docs, learning log | Days 8, 15 |
| Cloud (AWS) interest | (stretch) App Runner + RDS + SSM Parameter Store | Post-MVP |
| **Modeling and analytics framework** | The recommendation *model*: inputs → personal feels-like → rules → output with reasons; feedback history tunes the model and can be measured | Days 3–5, 12 |

**Your modeling/analytics story:** "I treated the recommendations as a model, not a pile of if-statements. It has explicit inputs, a formula, rules that explain their output, and a feedback loop. I stored every piece of feedback so I could measure how often the model was wrong and tune it." Strengthen this with the stretch idea of an analytics endpoint (for example, a SQL query showing which conditions most often produce "too cold").

---

## 2. Resume bullets (fill in the real numbers when you have them)

Use these only once the work is real. Swap in your actual counts.

- Built **WhatToWear**, a Java 21 / Spring Boot REST application that recommends clothing from live weather data (Open-Meteo) and a user's personal temperature profile.
- Designed an extensible rules engine using the **strategy pattern** (`ClothingRule` interface): new rules plug in with no changes to the engine.
- Implemented a **feedback loop** that tunes each user's personal "feels like" model, with feedback history stored in **PostgreSQL** for analysis.
- Wrote **__ unit and integration tests** (JUnit 5, Mockito, MockMvc, WireMock, Testcontainers); CI on **GitHub Actions** runs the full suite on every pull request.
- Containerized the app and database with **Docker / docker-compose**; managed schema changes with versioned **Flyway** migrations.
- Ran the project in **one-week Agile sprints** with a GitHub Projects backlog, PR-based code review, and sprint retrospectives.

---

## 3. The 60-second pitch (practice until it sounds like you)

> "WhatToWear answers a question I have every morning: it's 55 and windy, I run cold, what do I wear? It's a Spring Boot REST API with a simple web UI. It pulls live weather from Open-Meteo, calculates a *personal* feels-like temperature from your profile, then runs a set of clothing rules that each return an item and the reason for it. If you tell it you were too cold, it adjusts your profile, so it gets more accurate over time. I built it to learn the stack your team uses: Java, Spring, SQL with Postgres, JUnit and integration testing, Docker, and CI with GitHub Actions. I wrote every line myself and can walk you through any part of it."

---

## 4. Likely questions, by milestone

For each one: write your answer, say it out loud, then compare with the outline.

### Day 1 — Tools, Git, Linux, Agile
- **What's the difference between the JDK, the JRE, and the JVM?** *Outline:* JVM runs bytecode; JRE = JVM + standard libraries (to run); JDK = JRE + compiler and tools (to build). "Write once, run anywhere" comes from compiling to bytecode, not machine code.
- **Walk me through how you'd contribute a change with Git.** *Outline:* pull latest `main` → create branch → small commits with clear messages → push → open PR → review → address feedback → merge → delete branch.
- **What's the difference between `git merge` and `git rebase`?** *Outline:* merge keeps history and adds a merge commit; rebase replays your commits on top for a linear history; never rebase shared history.
- **What is a sprint, a standup, and a retro?** *Outline:* fixed-length work cycle; daily sync on yesterday/today/blockers; end-of-sprint review of what to keep/change. Give your real example from the project board.
- **How would you find which process is using port 8080 on Linux?** *Outline:* `lsof -i :8080` or `ss -ltnp | grep 8080`; then `ps -p <pid>`.

### Sprint 1 — OOP and the rules engine (Days 3–5)
- **Explain the four OOP principles with an example from your project.** *Outline:* encapsulation (Preferences protects its offset limits), abstraction (engine only knows `ClothingRule`), inheritance vs. composition (you favored interfaces), polymorphism (each rule's `apply` behaves differently).
- **Why did you use an interface for rules?** *Outline:* open/closed principle; add a rule without touching the engine; easy to test each rule alone. Name it: strategy pattern.
- **What's a Java record and when wouldn't you use one?** *Outline:* immutable data carrier with generated equals/hashCode/toString; not for JPA entities (they need mutability and a no-arg constructor).
- **Why `Optional` instead of returning null?** *Outline:* makes "might be absent" part of the type; forces callers to handle it; avoids NPEs. Don't use it for fields or parameters.
- **`==` vs `.equals()`?** *Outline:* reference identity vs. logical equality; why records/strings need `.equals()`.
- **How did you test the engine?** *Outline:* pure Java with no Spring; parameterized tests over weather scenarios; each rule tested alone, then the engine with a known scenario.

### Sprint 2 — APIs, integration, database (Days 6–12)
- **What makes an API RESTful?** *Outline:* resources with URLs, HTTP verbs with their meanings, stateless requests, correct status codes (201 + Location on create, 404, 400).
- **PUT vs. PATCH vs. POST?** *Outline:* PUT replaces (idempotent), PATCH partially updates, POST creates (not idempotent).
- **What is dependency injection and why does Spring use it?** *Outline:* objects receive their dependencies instead of creating them; loose coupling; easy to swap fakes in tests; constructor injection is preferred.
- **Controller vs. service vs. repository — why separate them?** *Outline:* single responsibility per layer; test business logic without HTTP or a DB.
- **How do you handle an external API being down?** *Outline:* timeouts, catch 5xx, translate to your own exception, return a clean error (503), tested with WireMock. Stretch: retries with backoff, caching last-known weather.
- **What does JPA/Hibernate do, and what's the N+1 problem?** *Outline:* maps objects to tables and writes SQL; N+1 = one query for a list then one per row; fix with joins/fetch joins. Mention you read the generated SQL with `show-sql`.
- **Why use Flyway instead of letting Hibernate create tables?** *Outline:* versioned, reviewable, repeatable schema changes; every environment gets the same schema; that's configuration management for the database.
- **Write a SQL query:** "For each user, count their TOO_COLD feedback in the last 30 days." *Practice:* `SELECT user_id, COUNT(*) FROM feedback WHERE rating = 'TOO_COLD' AND created_at > now() - interval '30 days' GROUP BY user_id;` Then explain `GROUP BY` vs `WHERE` vs `HAVING`.
- **Unit test vs. integration test — give an example of each from your project.** *Outline:* rule test with no Spring vs. Testcontainers test against real Postgres.
- **What's a transaction and when did you need one?** *Outline:* all-or-nothing writes; saving feedback and updating the offset together.

### Sprint 3 — Docker, CI/CD, shipping (Days 13–15)
- **Image vs. container?** *Outline:* image = packaged template; container = running instance.
- **Why a multi-stage Dockerfile?** *Outline:* build with the full JDK + Maven, run on a slim JRE image; smaller and safer final image.
- **How is configuration different between your laptop and production?** *Outline:* same code, different environment variables / Spring profiles; secrets never in Git (stretch: SSM Parameter Store).
- **What does your CI pipeline do, and what happens when it fails?** *Outline:* on each push/PR, runs `./mvnw verify` and builds the image; a red build blocks the merge; you read the logs, reproduce locally, fix.
- **What would you change to deploy this to AWS?** *Outline:* container on App Runner/Elastic Beanstalk, RDS Postgres, config in SSM, IAM least privilege, a deploy step in CI.

### Debugging and troubleshooting (the job lists this explicitly)
- **Tell me about a bug you found in this project and how you fixed it.** *Keep a running list in the learning log.* Structure: symptom → how you reproduced it → root cause → fix → the test you added so it can't come back.
- **The recommendation endpoint got slow. How would you investigate?** *Outline:* measure first (logs, Actuator metrics); isolate (is it the weather call, the DB, or the engine?); fix the biggest cost (e.g., cache weather for 10 minutes); measure again.

---

## 5. Behavioral questions (use STAR: Situation, Task, Action, Result)

Prepare one story for each, ideally one from your internship (data cleaning and resolution) and one from this project.
- A time you had to learn a new technology quickly. *(This project: learning Spring Boot.)*
- A time you got code review feedback you disagreed with, or that changed your approach.
- A time you found and fixed a data-quality problem. *(Your internship is gold here: tie it to "mission-critical data people rely on for decisions.")*
- A time you had to work with ambiguous requirements.
- How you use AI tools responsibly. *Outline:* you write and understand the code, you use AI to explain and review, you verify against official docs, and you never merge a line you can't explain. Be ready to talk about why that matters on a classified program where some tools may not be allowed.

---

## 6. Role-specific notes for SBS / the Intelligence Community

- The role requires an **active TS/SCI** and willingness to take a **CI polygraph**. Be ready to speak plainly and honestly about your clearance status; don't guess about the process in an interview.
- Expect questions about **working in restricted environments**: no internet on some networks, limited tools, strict change control. Good signals from this project: tests that run offline (WireMock), reproducible builds (Maven wrapper, Docker), and versioned config (Flyway).
- "Real-time decision-making" and "modernization" in the posting: your talking points are reliability (graceful failure when an upstream API is down), clear explanations of outputs (the `reasons` list), and incremental improvement of an existing app (how you'd add a rule without breaking others).

---

## 7. Practice routine

- **After each day:** one interview talking point in `docs/learning-log.md`.
- **End of each sprint:** answer that sprint's questions out loud, timed (aim for 1–2 minutes each). Record yourself once.
- **Before applying:** do the 60-second pitch, then demo the app live in under 5 minutes: onboarding → recommendation → "too cold" → warmer recommendation → show a test and the CI run.
