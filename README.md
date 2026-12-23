# Virtual Scroll Access System

**[Eason Wang](https://github.com/Sakuraa-Dv) · Software developer · University of Sydney · 2026**

![Java 21](https://img.shields.io/badge/Java-21-1E4976)
![JUnit 5](https://img.shields.io/badge/JUnit-5-25734A)
![Gradle](https://img.shields.io/badge/Build-Gradle-02303A)
![JSON](https://img.shields.io/badge/Storage-JSON-525866)

Our SOFT2412 team built a Java command-line application for managing digital files called *scrolls*. I implemented the features that let users **list, preview and download files**, along with JSON storage for user accounts.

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

The team used **JUnit 5** for testing, **Gradle** for builds and **Jenkins** for continuous integration. The project configured **JaCoCo** with a **76% line coverage threshold**. The final measured coverage is unverified.

---

*This portfolio summarises my work in SOFT2412 — Agile Software Development Practices. The team's source code, assessment materials and internal project history remain in the university's private repository.*
