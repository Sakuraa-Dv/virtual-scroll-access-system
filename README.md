# Virtual Scroll Access System

**[Eason Wang](https://github.com/Sakuraa-Dv) · Software developer · University of Sydney · 2026**

[![Java verification](https://github.com/Sakuraa-Dv/virtual-scroll-access-system/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sakuraa-Dv/virtual-scroll-access-system/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-1E4976)
![JUnit Jupiter 6.0.1](https://img.shields.io/badge/JUnit-6.0.1-25734A)
![Gradle](https://img.shields.io/badge/Build-Gradle-02303A)
![JSON](https://img.shields.io/badge/Storage-JSON-525866)

Our SOFT2412 team built a Java command-line application for managing digital files called *scrolls*. I implemented the features that let users **list, preview and download files**, along with JSON storage for user accounts.

## Explore the code

| Feature | Implementation | Tests |
| --- | --- | --- |
| User records | [JSON repository](app/src/main/java/au/edu/sydney/a2t0303/storage/JsonUserRepository.java) | [Persistence tests](app/src/test/java/au/edu/sydney/a2t0303/storage/JsonUserRepositoryTest.java) |
| File preview | [Preview service](app/src/main/java/au/edu/sydney/a2t0303/service/ScrollPreviewService.java) | [Preview tests](app/src/test/java/au/edu/sydney/a2t0303/service/ScrollPreviewServiceTest.java) |
| Downloads | [Download service](app/src/main/java/au/edu/sydney/a2t0303/service/ScrollDownloadService.java) | [Integration tests](app/src/test/java/au/edu/sydney/a2t0303/AppDownloadIntegrationTest.java) |

## Run locally

Use a JDK 21 installation. The first build needs internet access to fetch Gradle, plugins and dependencies. Run these commands from the repository root on macOS or Linux.

```sh
./gradlew :app:shadowJar
java -jar app/build/libs/vsas-all.jar
```

Use a local terminal for interactive password entry. Try browsing as a guest first. This teaching application creates a demo administrator with a fixed password and stores local state under `data/` by default. Use synthetic files and a fresh data directory. Do not deploy it as a shared service or use real credentials.

To run the tests, generate a coverage report and check the configured threshold, run the following command.

```sh
./gradlew :app:test :app:jacocoTestReport :app:check
```

Open `app/build/reports/jacoco/test/html/index.html` after report generation.

## Build and test checks

On each push to `main` and each pull request, [GitHub Actions](.github/workflows/ci.yml) runs JUnit on Java 21, enforces the **76% line coverage threshold** and checks that Gradle produces a non-empty executable JAR. Open a workflow run and download **verification-reports** to inspect the test and JaCoCo reports for that commit. Reports are retained for seven days.

### Local baseline at publication

All **485 tests passed** on the team's application. JaCoCo recorded **1,991 of 2,172 lines** covered. The figures below describe that local run. The badge above tracks the latest main branch build.

| Metric | Result |
|---|---:|
| Automated Tests | 485 |
| Passed | 485 |
| Failed | 0 |
| Skipped | 0 |
| Test Success Rate | 100% |
| Line Coverage | 91.67% |
| Branch Coverage | 82% |
| Instruction Coverage | 92% |
| Method Coverage | 95.97% |
| Class Coverage | 100% |

The measured line coverage exceeded the configured
76% threshold by 15.67 percentage points.

### Coverage by Module

| Module | Instruction | Branch |
|---|---:|---:|
| CLI | 89% | 80% |
| Storage | 91% | 82% |
| Service | 96% | 84% |
| Application | 96% | 75% |
| Model | 100% | 73% |

## My contributions

I authored **7 merged pull requests** in the team's private repository. Four of those changes included **43 distinct JUnit test methods** across unit and integration tests.

| Area | What I contributed |
| --- | --- |
| Data integrity | Implemented storage and retrieval of user records, rejected duplicate IDs and usernames, and tested whether deletions persisted after reloading. |
| File management | Built three commands so users could browse available files, inspect a preview and download a selected file. |
| Login privacy | Updated the login prompt to hide passwords as users typed. |
| Packaging | Configured Gradle to build an executable JAR and documented how to run the application without an IDE. |
| Collaboration | Documented the initial storage design and reviewed a teammate's changes to user administration. |

## Engineering example · Protecting stored records

A missing data file and a damaged one can look identical to a user opening the application. Treating both as an empty account list risks overwriting records that could still be recovered.

I tested these situations separately. A first launch could initialise new storage, while malformed JSON had to leave the existing file intact. I also checked that duplicate records were rejected and that deleted accounts stayed deleted after the data was loaded again.

## Testing

| Merged change | New JUnit test methods |
| --- | ---: |
| File listing | 4 |
| User data persistence | 7 |
| File preview | 15 |
| File download and integration | 17 |
| **Total** | **43** |

I counted distinct methods marked with `@Test` in the additions to these four pull requests. Some changes included teammates' commits, so the count describes the merged changes as a whole.

The team used **JUnit Jupiter 6.0.1** for testing, **Gradle** for builds and **Jenkins** for continuous integration. The project configured **JaCoCo** with a **76% line coverage threshold**.

## Team credit

The SOFT2412 team at the University of Sydney built this project together in 2026. I published this snapshot with permission from my teammates and the university. The pull requests described above belong to the original private repository. The import commit in this repository represents the whole team's work.

This edition uses a different local demo password. Course handouts, internal reports, team records and the original Git history are excluded.
