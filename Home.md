# SET08103 Group 4 - Population Reporting System

A Java console app that produces population reports from the MySQL `world` database: country, city, capital city, population breakdown, population totals and language reports, chosen from a menu.

## Quick links
| What | Where |
|---|---|
| Code (default branch) | [main](https://github.com/Lancelcode/set08103-group4-coursework) |
| Kanban board | [Group_4 project](https://github.com/users/Lancelcode/projects/1) |
| User stories (US01-US06) | [Issues #13-#18](https://github.com/Lancelcode/set08103-group4-coursework/issues?q=label%3A%22user+story%22) |
| Sprints | [Milestones](https://github.com/Lancelcode/set08103-group4-coursework/milestones) and [sprint notes](https://github.com/Lancelcode/set08103-group4-coursework/tree/main/docs/sprints) |
| Use cases UC01-UC06 | [docs/use-cases](https://github.com/Lancelcode/set08103-group4-coursework/tree/main/docs/use-cases) |
| Use case and activity diagrams | [docs/diagrams](https://github.com/Lancelcode/set08103-group4-coursework/tree/main/docs/diagrams) |
| Product backlog | [backlog](https://github.com/Lancelcode/set08103-group4-coursework/blob/main/backlog) |
| How we work / Definition of Done | [CONTRIBUTING](https://github.com/Lancelcode/set08103-group4-coursework/blob/main/docs/CONTRIBUTING.md) and [DoD](https://github.com/Lancelcode/set08103-group4-coursework/blob/main/docs/DEFINITION_OF_DONE.md) |
| Code of Conduct | [CODE_OF_CONDUCT.md](https://github.com/Lancelcode/set08103-group4-coursework/blob/main/CODE_OF_CONDUCT.md) |
| Releases (JAR) | [Releases](https://github.com/Lancelcode/set08103-group4-coursework/releases) |
| CI | [GitHub Actions](https://github.com/Lancelcode/set08103-group4-coursework/actions) |

## Branching (GitFlow)
`feature/*` -> PR into `develop` (reviewed and approved) -> `release` -> `main`, tagged as a GitHub release, then `main` is merged back into `develop`.

## Run it
1. `mvn -B package`
2. `docker compose up --build` runs every report once against MySQL
3. Or `docker compose up -d mysql`, then `java -jar target/set08103-group4-jar-with-dependencies.jar` for the menu

## Team
| Member | GitHub | Main work |
|---|---|---|
| Djiby | Lancelcode | Repo set-up, CI/Docker, JAR, menu, language report (US06), use cases, process docs |
| Julia | jkasiuk | Country reports (US01), most PR reviews |
| Hassan | Hasni243 | City reports (US02), capital city reports (US03) |
| Kyle | Ky1eM05 | Population totals (US05) |
| Zain | zainali-uni | Population breakdown (US04), use case and activity diagrams |
