# EarTikl catalog API

The [web player](https://github.com/Ear-Tikl/tiklr-next-custom-player) gets its tracks, artists, and user records here. MongoDB holds the catalog. Track records carry a `src` URL that the browser plays. The API doesn’t generate music or save clips from the Flask service.

## Run locally

Start MongoDB and use JDK 21 with the Gradle 8.7 wrapper. [MongoConfig.java](src/main/java/ai/eartikle/backend/config/MongoConfig.java) uses the `musicPlayerDB` database. Set the local URI and point the scheduled health check at your own server.

```bash
export PROJECT_MONGODB_URI=mongodb://127.0.0.1:27017
export DEPLOYMENT_ENDPOINT=http://localhost:8080
./gradlew bootRun
```

On PowerShell, set the same variables with `$env:` and use `.\gradlew.bat bootRun`.

```bash
curl 'http://localhost:8080/api/musics?query=piano&page=0&size=5'
```

The search returns a page with a `content` array. With an empty database that array is empty. The [schema examples](src/main/resources/schema/) are handy for making local sample records, and the app doesn’t import them on startup. See [MusicController.java](src/main/java/ai/eartikle/backend/controller/MusicController.java) for track routes or open `/swagger-ui.html` on the running server.

## Tests and packaging

`./gradlew test` runs a single [Spring context test](src/test/java/ai/eartikle/backend/BackendApplicationTests.java). The [Dockerfile](Dockerfile) expects a JAR from `./gradlew clean bootJar`. Run, test, and packaging steps are from source inspection.

Keep this behind a local development setup with sample users. The user API has no server-side authentication and its records include a password field. [GPLv3 licence](LICENSE).
