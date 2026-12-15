# GradeApp

> **Status: frozen, not maintained.** This is a class team project from fall 2020, preserved as it was left. No updates, fixes or dependency bumps are planned.

GradeApp is an Android app for tracking courses, assignments and grades. It was a **team project for CST438** (the app's own string resources call it the "CST438 Group Project"), written in Java by a three-person team between 2020-09-02 and 2020-11-14.

## What the app does

- Create an account and log in (local user table)
- Create and list courses a user is enrolled in; edit and delete a course
- Add, edit and delete assignments for a course (assignment dashboard)
- Grade categories and grades per assignment
- Data lives in an on-device Room (SQLite) database, with a `Prepopulate` helper for seed data

## Team

Credited by GitHub handle, with commit counts from the repository's contributor list:

| Contributor | Commits |
|---|---|
| [JasonBuckley](https://github.com/JasonBuckley) | 138 |
| [XYIAN](https://github.com/XYIAN) (Kyle Dilbeck) | 22 |
| [JonathanCabrera](https://github.com/JonathanCabrera) | 1 |

Counts are by GitHub account and undercount commits made under other author names or emails; commit counts are not a measure of contribution.

### Kyle's areas (from the git history)

- The course page and course list (`CoursePage`, its recycler/adapter work, `CourseController`) and the create-course screen (`CreateCourse`)
- The course editor strings and layout used when editing a course
- Pieces of the login and create-account screens
- An attempt at continuous integration on Travis CI in November 2020 (run the instrumented tests on an emulator). The config targeted travis-ci.org, which has since shut down, so it was removed from the repo; it is still in the git history.

## Stack (as it was)

- Java (the Travis config used JDK 8), Android Gradle plugin 3.6.2, Gradle 5.6.4 wrapper
- `compileSdkVersion` 29, `minSdkVersion` 26, `targetSdkVersion` 29, build tools 29.0.3
- Room 1.1.1 (`android.arch.persistence.room`), AppCompat 1.2.0, ConstraintLayout 2.0.1, RecyclerView 1.1.0, CardView 1.0.0
- Tests: JUnit 4.12, AndroidX Test / Espresso 3.3.0

## Tests

Instrumented tests (they need an emulator or device) live under [`app/src/androidTest`](app/src/androidTest): database tests for each table (users, courses, enrollment, assignments, grade categories, grades, inter-table queries), model tests, controller tests (login, create account, course, assignment, grade) and a prepopulate test.

## Building

This probably needs work on a modern toolchain (old Android Gradle plugin and Room 1.1.1 artifacts). To try it the way it was built: open the project in Android Studio of that era (2020), let it create `local.properties` with your SDK path, then run the `app` module, or `./gradlew connectedAndroidTest` with an emulator for the tests.

## Notes

- Continuous integration ran on Travis CI in 2020; that config was removed because the service it targeted is gone.
- Machine-specific IDE files that had been committed (`.idea/`, `.gradle/`, `*.iml`, `local.properties`) were untracked in a separate cleanup.
