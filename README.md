# quarkus-tls-config-bug

[![CI](https://github.com/lloydmeta/quarkus-tls-config-bug/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/lloydmeta/quarkus-tls-config-bug/actions/workflows/ci.yaml?query=branch%3Amain)

Behaviour monitor for a Quarkus regression in which a `@QuarkusTest` run by Gradle resolved `%prod` TLS key store paths instead of `%test` ones.  Upstream issue: [quarkusio/quarkus#53151](https://github.com/quarkusio/quarkus/issues/53151).

## What this repo guards

`src/main/resources/application.properties` defines per-profile PEM key store paths for a named TLS configuration:

```properties
quarkus.http.tls-configuration-name=https
%test.quarkus.tls.https.key-store.pem.0.cert=server.crt
%test.quarkus.tls.https.key-store.pem.0.key=server.key
%prod.quarkus.tls.https.key-store.pem.0.cert=/app/certificates/tls.crt
%prod.quarkus.tls.https.key-store.pem.0.key=/app/certificates/tls.key
```

Expected behaviour: under `@QuarkusTest` the `test` profile is active, so Quarkus loads `server.crt` and `server.key` (present in `src/main/resources/`), starts HTTP and HTTPS listeners, and `GreetingResourceTest` passes.

Regression behaviour: Quarkus resolves the `%prod` paths and fails to start:

```
Caused by: java.io.UncheckedIOException: Unable to read file /app/certificates/tls.crt
    at io.quarkus.tls.runtime.config.TlsConfigUtils.read(TlsConfigUtils.java:52)
    ...
Caused by: java.nio.file.NoSuchFileException: /app/certificates/tls.crt
```

The test asserts the expected behaviour, so a pass means the regression is absent.  Only Gradle builds are exercised; Maven is not covered.

## Current status on Quarkus 4

Not affected.  `GreetingResourceTest` passes with the `io.quarkus` Gradle plugin and `quarkus-bom` at 4.0.1 and at 4.0.2 (local runs on 2026-12-14, JDK 25.0.5, Gradle 9.9.3; the 4.0.2 run logged `Listening on: http://localhost:... and https://localhost:...`).  See the CI badge above for the latest result on `main`.

## Upstream history

* Cause: [quarkusio/quarkus#53080](https://github.com/quarkusio/quarkus/pull/53080) (milestone 3.32.4) changed the Gradle plugin's `BeforeTestAction` to copy the plugin's effective Quarkus configuration into the Test JVM's system properties.  Per [#53180](https://github.com/quarkusio/quarkus/pull/53180), that copy included profile configuration recorded during the build, so the test runner used `prod` instead of `test`.
* Report: [#53151](https://github.com/quarkusio/quarkus/issues/53151), closed by the revert [#53169](https://github.com/quarkusio/quarkus/pull/53169) (milestone 3.32.5).
* Re-implementation: [#53180](https://github.com/quarkusio/quarkus/pull/53180) (milestone 3.35.0.CR1) propagates only Gradle-specific configuration sources and system properties, and applies the test profile after them.
* Workaround for affected versions, from [a maintainer comment on #53151](https://github.com/quarkusio/quarkus/issues/53151#issuecomment-4089603851): set `quarkus.profile=test` on the Gradle `test` task, or move `%test` properties into a configuration file under `src/test/resources`.

### Affected versions

The `io.quarkus` Gradle plugin version decides the outcome; the BOM version does not.  Results of throwaway local runs on 2026-12-14 (`./gradlew clean test`, JDK 25.0.5, Gradle 9.9.3):

| Gradle plugin | BOM | Result |
| --- | --- | --- |
| 3.32.3 | 3.32.3 | pass |
| 3.32.3 | 3.32.4 | pass |
| 3.32.4 | 3.32.3 | fail (`/app/certificates/tls.crt`) |
| 3.32.4 | 3.32.4 | fail (`/app/certificates/tls.crt`) |
| 3.33.0 | 3.32.4 | fail (`/app/certificates/tls.crt`) |
| 3.33.1 | 3.33.1 | pass |
| 3.34.0 | 3.32.4 | fail (`/app/certificates/tls.crt`) |
| 3.34.1 | 3.34.1 | pass |
| 3.35.0 | 3.32.4 | pass |
| 3.35.1 | 3.35.1 | pass |
| 4.0.1 | 4.0.1 | pass |
| 4.0.2 | 4.0.2 | pass |

Platform BOMs 3.33.0, 3.34.0 and 3.35.0 are not published on Maven Central, hence the 3.32.4 BOM in those rows.  The 3.32 line has no fixed release: there is no 3.32.5 tag upstream and no 3.32.5 plugin on the Gradle plugin portal.  The source of `BeforeTestAction.java` agrees with the table: the #53080 change is present at tags 3.32.4, 3.33.0 and 3.34.0, absent at 3.32.3, 3.33.1 and 3.34.1, and replaced by the #53180 version at 3.35.0.

This repo's own CI history is consistent but partly inferred, as the logs have expired: runs with plugin 3.32.4 failed (including with BOM 3.34.6), and `main` went green when [#4](https://github.com/lloydmeta/quarkus-tls-config-bug/pull/4) bumped the plugin to 3.35.0 while the BOM was still 3.32.4.  [#2](https://github.com/lloydmeta/quarkus-tls-config-bug/pull/2) (3.32.3) passed in CI.

## Reading CI

CI ([`ci.yaml`](.github/workflows/ci.yaml)) runs `./gradlew clean test` on pushes and pull requests to `main`.  Dependabot checks the plugin and BOM daily and [`dependaflows.yaml`](.github/workflows/dependaflows.yaml) approves its PRs and enables auto-merge, so each new Quarkus release gets a CI run on its bump PR.

* Green: Quarkus started under the `test` profile with the `%test` key store, and the endpoint answered.  The regression is absent for the pinned version.
* Red with `NoSuchFileException: /app/certificates/tls.crt` in the test report: the regression is back.  Check recent changes to the Gradle plugin's `BeforeTestAction` and compare with #53151.
* Red for any other reason (dependency resolution, Gradle or JDK incompatibility, port clash): unrelated to the monitored behaviour, so the monitor is blind until it is fixed.

## Reproducing

```bash
QUARKUS_HTTP_TEST_PORT=0 QUARKUS_HTTP_TEST_SSL_PORT=0 ./gradlew clean test
```

The port variables are optional and avoid clashes with anything already bound to 8081 or 8444.  To check another Quarkus version, change the inlined plugin and BOM versions in `build.gradle.kts`.

## Requirements

* Java 25
* Gradle 9.6 or later, as required by Quarkus 4 ([migration guide](https://github.com/quarkusio/quarkus/wiki/Migration-Guide-4.0)); the wrapper pins 9.9.3
* Quarkus 4.0.2
