# EarTikl catalog API

The [EarTikl player](https://github.com/Ear-Tikl/tiklr-next-custom-player) comes here for its tracks, artists, and user records. MongoDB holds the catalog. A track record carries a `src` URL, which the browser uses to fetch and play the audio. Favorites and playlists are available through the user routes.

## The endpoints the player uses

| Endpoint | What it returns |
| --- | --- |
| `GET /api/musics` | A page of tracks. Add `query=piano` to match any track with “piano” in its name, regardless of case. |
| `GET /api/musics/top-musics`, `GET /api/musics/trends` | Two lists ordered by play count. |
| `GET /api/artists`, `GET /api/artists/top-artists` | The artist list and the list used for the player’s top-artists section. |
| `GET /api/users/{id}/favorites`, `GET /api/users/{id}/playlists` | The selected user’s saved tracks and playlists. |

[BackendApplication.java](src/main/java/ai/eartikle/backend/BackendApplication.java) starts Spring Boot and configures page serialization. The player reads the resulting `content` array. The [music controller](src/main/java/ai/eartikle/backend/controller/MusicController.java), [artist controller](src/main/java/ai/eartikle/backend/controller/ArtistController.java), and [user controller](src/main/java/ai/eartikle/backend/controller/UserController.java) show the rest of the routes.

## Run locally

Use JDK 21, the Gradle 8.7 wrapper, and a local MongoDB instance. [MongoConfig.java](src/main/java/ai/eartikle/backend/config/MongoConfig.java) uses the `musicPlayerDB` database. The [scheduled health check](src/main/java/ai/eartikle/backend/cron/ActuatorPingCron.java) calls the configured deployment URL once a minute, so point that setting at localhost while developing.

```bash
export PROJECT_MONGODB_URI=mongodb://127.0.0.1:27017
export DEPLOYMENT_ENDPOINT=http://localhost:8080
./gradlew bootRun
```

On PowerShell, set the same variables with `$env:` and run `.\gradlew.bat bootRun`. From another terminal, try the health and search endpoints.

```bash
curl 'http://localhost:8080/actuator/health'
curl 'http://localhost:8080/api/musics?query=piano&page=0&size=5'
```

Use the [schema examples](src/main/resources/schema/) to add your own sample records. The search returns an empty `content` array until the database has a match. Once the server is running, you can also open `/swagger-ui.html` or fetch the OpenAPI JSON at `/api-docs`.

## Test and package

`./gradlew test` runs the [Spring context test](src/test/java/ai/eartikle/backend/BackendApplicationTests.java). Use the same local environment variables for that test. For a container build, run `./gradlew clean bootJar` first. The [Dockerfile](Dockerfile) copies the resulting JAR from `build/libs/` into a JDK 21 image. These run and packaging steps were checked against the source.

Keep the API local and use sample accounts. The user endpoints have no server-side authentication and the user records include a password field. [GPLv3 licence](LICENSE).
