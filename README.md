![Say Note](docs/banner.jpg)

# Say Note

A voice-first notes and tasks app. You talk, it writes the note down, files it under the right topic and pulls out the tasks with their dates. Arabic and English.

**ساي نوت: اتكلم وخلاص، والتطبيق يكتب كلامك ويطلّع منه مهامك بمواعيدها.**

> The first version is being prepared for release. The source code is private; this page shows what the app does. All tasks in the screenshots are sample data.

## Screens

| Today | Tasks | Board | Focus |
|---|---|---|---|
| <img src="docs/today.jpg" width="200" alt="Today"> | <img src="docs/tasks.jpg" width="200" alt="Task list"> | <img src="docs/board.jpg" width="200" alt="Task board"> | <img src="docs/focus.jpg" width="200" alt="Focus timer"> |

## Features

- **Voice to tasks:** a recording becomes a written note, and the tasks in it get their own dates and reminders
- **Today view:** what is late, what is due and what is done
- **Tasks three ways:** list, drag-and-drop board, and calendar
- **Focus timer** linked to the task you are working on
- **Topics as conversations** that hold voice notes, text and files, and can be shared
- **Android home screen widgets** for quick recording, today's tasks and the focus timer
- **Optional encryption** for topics you want to keep private

## Engineering

- Flutter with `flutter_bloc`, `get_it` and `go_router`
- Firebase Auth, Cloud Firestore and Cloud Functions, with Gemini for transcription and task extraction
- Local-first writes: changes to private topics show at once and sync in the background
- Recordings made offline are kept and transcribed when the connection returns
