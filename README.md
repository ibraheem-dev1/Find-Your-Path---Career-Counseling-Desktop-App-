# Career Counseling App (JavaFX Frontend)

A JavaFX desktop app that guides students through interest discovery, knowledge tests, and IQ/personality assessments to suggest study fields and careers. This repository is the frontend module built with Maven and JavaFX.

The project helps students choose academic paths by collecting basic profile data, running tailored quizzes for different education levels (Before 10, After 10, After 12), and combining results to recommend suitable fields and career directions.

## What the app does

- Entry flow: Start screen -> Main screen -> Student login/sign-up
- Registration collects user profile (name, CNIC, email, DOB, gender)
- Menu routes users to three counseling tracks:
  - Before 10 (interest discovery + knowledge test + IQ test)
  - After 10 (background questions + field test + IQ test)
  - After 12 (interest questions + field test + IQ test + optional personality test)
- Career suggestion logic based on combined scores and selected field

## How to run

Prerequisites:
- JDK 23 (project uses preview features in the compiler config)
- Maven wrapper included

From the project root:

Windows:
```
./mvnw.cmd clean javafx:run
```

macOS/Linux:
```
./mvnw clean javafx:run
```

The JavaFX plugin launches:
- Main class: `com.example.frontend_of_project.HelloApplication`
- First screen: `Start.fxml`

## Data files created at runtime

- `Student.txt` (stores registered users)
- `btest<index>.txt` (stores Before 10 test scores per student)

These files are created in the working directory when you run the app.

## Project structure

- `src/main/java/com/example/frontend_of_project`
  - `HelloApplication` - JavaFX entry point
  - `Start`, `Main` - Start and Main screens
  - `Students`, `Signup`, `Registration` - authentication and profile flow
  - `Menu` - routing to counseling tracks
  - `before10Controller`, `a10controller`, `After12Controller` - core track controllers
  - `IQTestController`, `fsciqController`, `fsciq3Controller` - IQ tests for different tracks
  - `PersonalityController` - personality test and job suggestions
  - `Questions`, `Test`, and `*questions` - question models and banks
  - `Career` and `*SubField` enums - field and career suggestion logic

- `src/main/resources/com/example/frontend_of_project`
  - FXML views for each screen and flow
  - Image assets under `Images/`

## Notes

- The UI uses a mix of local images and remote image URLs in FXML backgrounds.
- Some screens are intentionally marked for future work (e.g., results view).

## Dependencies

- JavaFX 17.0.6 (controls, fxml)
- FormsFX 11.6.0
- JUnit 5.10.2 (test scope)
