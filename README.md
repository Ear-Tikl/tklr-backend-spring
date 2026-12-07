# EarTikl catalog API

This Spring Boot service stores catalog and user records in MongoDB and feeds the [EarTikl player](https://github.com/Ear-Tikl/tiklr-next-custom-player). It returns music metadata and media URLs, including the `src` field that the browser plays. Music generation lives in a separate [Flask service](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server). There is no call from this backend to Flask and no automatic import of generated audio.

## Entry points

| Source | Role |
| --- | --- |
| [BackendApplication.java](src/main/java/ai/eartikle/backend/BackendApplication.java) | Spring Boot entry point. Enables scheduling and paginated JSON responses with a `content` array. |
| [MusicController.java](src/main/java/ai/eartikle/backend/controller/MusicController.java) | Catalog list, lookup, creation, and deletion. The list accepts `query` for case-insensitive partial track-name matching. Both top tracks and trends sort by `playedCount`. |
| [ArtistController.java](src/main/java/ai/eartikle/backend/controller/ArtistController.java) | Artist records and a top-artists list. |
| [UserController.java](src/main/java/ai/eartikle/backend/controller/UserController.java) | User records and their stored favorite tracks, favorite artists, and playlists. |
| [MongoConfig.java](src/main/java/ai/eartikle/backend/config/MongoConfig.java) | Reads `project.mongodb.uri` and uses the `musicPlayerDB` database. |

The user API is a prototype data API. The project has no server-side authentication layer and the [User entity](src/main/java/ai/eartikle/backend/mongo/entity/User.java) includes a password field. Keep it local and use synthetic user data. The music update route currently maps the literal `/id` despite requiring a path variable.

## Run locally

Use JDK 21, the Gradle 8.7 wrapper, and a running MongoDB instance. The [build](build.gradle) uses Spring Boot 3.3, Spring Data MongoDB, Actuator, and springdoc OpenAPI. No GPU or cloud service is required for local catalog requests.

From the repository root, override the MongoDB URI and the [scheduled health check](src/main/java/ai/eartikle/backend/cron/ActuatorPingCron.java) before starting. These examples use a disposable local MongoDB instance. If using a managed database, supply your own URI through the same setting.

```bash
export PROJECT_MONGODB_URI='mongodb://127.0.0.1:27017'
export DEPLOYMENT_ENDPOINT='http://localhost:8080'
./gradlew bootRun
```

On Windows PowerShell, set the values with `$env:PROJECT_MONGODB_URI` and `$env:DEPLOYMENT_ENDPOINT`, then run `.\gradlew.bat bootRun`. The settings are in [application.properties](src/main/resources/application.properties). The scheduled task contacts the configured health URL once a minute.

```bash
curl http://localhost:8080/actuator/health
curl 'http://localhost:8080/api/musics?query=piano&page=0&size=5'
```

A running but empty database returns an empty `content` array for the search. The JSON files in [schema/](src/main/resources/schema/) are examples and the application has no automatic seeding step. With the app running, open `http://localhost:8080/swagger-ui.html` or read `/api-docs`.

## Tests and packaging

- `./gradlew test` (Windows: `.\gradlew.bat test`) runs the single [Spring context-load test](src/test/java/ai/eartikle/backend/BackendApplicationTests.java). Set the same local overrides before testing. The test does not exercise the catalog API or assert MongoDB queries.
- The [Dockerfile](Dockerfile) expects a prebuilt application JAR and copies `build/libs/*.jar` into a JDK 21 image. If using it, build with `./gradlew clean bootJar` first and configure the container's MongoDB URI and health endpoint explicitly.
- Run and packaging instructions are based on source inspection. The Gradle wrapper started locally and the build was stopped before the tests. There is no checked-in deployment workflow.

See [LICENSE](LICENSE) for GPLv3.
