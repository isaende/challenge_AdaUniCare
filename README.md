# AdaUniCare

> A collaborative project with **Unimed CNU**, created to address a company challenge through a more personal, health-centered digital experience.

## Project context

People have different routines, needs, and health goals. A one-size-fits-all health experience can make it harder for people to find useful guidance and stay engaged with their well-being.

AdaUniCare is our response to that challenge: a health app concept focused on **user hyper-personalization**. It brings everyday health information and useful care tools together in one place, with a friendly assistant called Ada and a set of features designed around the user's health journey. The goal is to make the experience feel more relevant, approachable, and supportive—not just present generic health content.

This repository contains an Android demo app and a Kotlin/Ktor backend for the educational health chat. It is a project prototype; features and integrations should not be interpreted as a replacement for professional medical care.

## App screens and functions

### Home — `TelaInicio`

The personalized dashboard brings key information and shortcuts together:

- A welcome area and profile avatar.
- A health summary with heart rate, sleep duration, and steps when Health Connect data is available.
- Health Connect connection status and connect/retry/update actions.
- An Ada AI card with a health-related insight and a shortcut to chat.
- Quick actions for telemedicine, exams, medications, emergencies, hydration, and steps.

### Ada health chat — `TelaChatMedico`

A conversational interface for general health education, backed by the Ktor service:

- Ask health-related questions and receive responses in Brazilian Portuguese.
- Messages are sent to the backend and answered by the configured Ollama model.
- Responses are categorized as educational, urgent, safe refusal, or error.
- The service screens for urgent-sounding messages and provides an urgent-care warning.
- The assistant is explicitly limited: it does not diagnose, prescribe, recommend a dosage, or replace a healthcare professional.
- The interface displays this limitation to users and validates message length.

### Exams — `TelaExames`

A personal place to keep exam files accessible in the app:

- Select and upload an image or PDF from the device.
- Add or edit the exam name and date before saving.
- Browse saved exam entries and open an exam file with a compatible app.
- Exam metadata and a local copy of each selected file are stored on the device.

The visible “All / Sent / Results” tabs are part of the interface; the current implementation displays the sent-exams list.

### Medications — `TelaMedicamentos`

Tools for organizing medication reminders:

- Add a medication with its name, dosage, and scheduled time.
- Enable a reminder alarm and receive a device notification, subject to notification permissions.
- See the next dose and mark a medication as taken for the day.
- View the saved medication list, ordered by time.
- Medication entries are stored locally on the device.

### Emergency — `TelaEmergencia`

Quick access to emergency information and first-aid resources:

- Emergency contact numbers for SAMU (192), Fire Department (193), and Police (190).
- Links to a first-aid video and a first-aid guide.
- A prominent SOS/emergency information card.

### Hydration — `TelaHidratacao`

A daily water-intake tracker to encourage healthy routines:

- Track progress toward the screen's 2.5 L daily goal.
- Add common amounts (250 ml, 500 ml, or 1 L) or enter a custom amount.
- Review today's intake entries and their times.
- Daily records are stored locally and reset for a new day.
- Includes a hydration encouragement card from Ada.

### Steps and activity — `TelaPassos`

A step-count view connected to Health Connect:

- Show today's steps and progress toward a 10,000-step goal.
- Display remaining steps and percentage of the goal.
- Refresh the step data through Health Connect.
- Present a personalized-workouts entry point; workout plans are marked as coming soon in the current app.

### Health Connect permissions rationale — `PermissionsRationaleActivity`

Explains why the app requests access to health data. The integration currently reads steps, sleep sessions, and heart-rate records after the user grants permission. Health data is used for the in-app summary and activity experience.

## Personalization approach

The app's hyper-personalization concept is reflected in the health snapshot, focused shortcuts, Ada-branded guidance, and tools for individual routines such as hydration, activity, and medication schedules. Health Connect data is permission-based and stays under the user's control.

Some surfaces are still prototype-level: for example, the home insight is currently demo content, personalized workout plans are not implemented yet, and some menu items are visual placeholders. The chat is an educational assistant and does not currently receive the user's Health Connect metrics as conversational context.

## Project structure

```text
.
├── appdemo/     # Android app (Jetpack Compose)
├── backend/     # Ktor JVM service for the Ada health chat
├── gradle/      # Gradle wrapper configuration
├── build.gradle.kts
└── settings.gradle.kts
```

## Technology

- Kotlin and Gradle Kotlin DSL
- Android with Jetpack Compose and Material 3
- Android Health Connect
- Ktor client and server
- Kotlinx Serialization and Coroutines
- Ollama-compatible chat API (configured by default for MedGemma 1.5 4B)

## Health and safety note

AdaUniCare is a prototype for health education and well-being support. It is not a medical device or a substitute for diagnosis, treatment, emergency services, or advice from a qualified healthcare professional. In an emergency, contact local emergency services.

## Acknowledgements

Developed as a collaborative project with **Unimed CNU**.
