# Quiz App — Activity #15

a flutter quiz app that fetches multiple-choice trivia questions from [QuizAPI](https://quizapi.io/) and lets users test their knowledge.

## Features

- fetches 10 random programming questions from quizapi
- shuffled answer options per question
- instant visual feedback (green = correct, red = wrong)
- score tracking with a progress bar
- results screen with performance message and replay option
- error handling with retry button

## Running the App

you need a free API key from [quizapi.io](https://quizapi.io/).

```bash
flutter pub get
flutter run --dart-define=QUIZ_API_KEY=YOUR_API_KEY
```

## Building the Release APK

```bash
flutter build apk --release --dart-define=QUIZ_API_KEY=YOUR_API_KEY
```

the apk will be at `build/app/outputs/flutter-apk/app-release.apk`.

## Project Structure

```
lib/
├── main.dart               # app entry point
├── app_config.dart         # api key access via dart-define
├── models/
│   └── question.dart       # question data model
├── services/
│   └── trivia_service.dart # quizapi network calls
└── screens/
    ├── quiz_screen.dart    # quiz ui with feedback
    └── result_screen.dart  # final score screen
```

## Notes

- API key is never hardcoded; it is passed at build time via `--dart-define`
- Internet permission is set in `AndroidManifest.xml`
