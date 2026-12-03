# notes_app

Flutter client for the notes API in [tirgul7-server](https://github.com/rogersafieh/tirgul7-server). The app loads, adds, and deletes notes, and it shows an error state when a request fails.

**Rojeh Safieh** — final-year Software Engineering student, cybersecurity track, Kinneret Academic College.

## Stack

- Flutter (`notes_app` in `pubspec.yaml`). Dart SDK constraint `^3.13.7`. `.metadata` records the Flutter stable channel.
- HTTP calls use the [`http`](https://pub.dev/packages/http) package (`^1.6.0`).
- The UI is Flutter Material: indigo `colorSchemeSeed`, debug banner hidden, and the layout is right to left.
- The API is the FastAPI backend at [github.com/rogersafieh/tirgul7-server](https://github.com/rogersafieh/tirgul7-server). This repository is the client.

## Features

The screen title is `הפתקים שלי`. Each note is a JSON object with an integer `id` and a string `text`.

- **Load.** On startup, and from the refresh button, the app calls `GET /notes` (HTTP 200) and lists each note's id and text.
- **Add.** The field hint is `פתק חדש`. `הוספה` or submitting the field sends `POST /notes` with `{"text": "<text>"}` and expects HTTP 201. Empty text is ignored. On success the field is cleared and the returned note is appended.
- **Delete.** The delete icon calls `DELETE /notes/{id}` (HTTP 200), then loads the list again.
- **Loading.** A progress indicator is shown while the list request is in flight.
- **Errors.** If the list request fails, the body shows a cloud-off icon, `אין חיבור לשרת`, the current server URL, and a `נסו שוב` button that loads again. A failed add shows the snackbar `השליחה נכשלה. השרת רץ?`. A failed delete shows the snackbar `המחיקה נכשלה`. Any other HTTP status is treated as a failure.

## Run

Start the backend first, then this app.

1. Run the FastAPI server from [tirgul7-server](https://github.com/rogersafieh/tirgul7-server) so it is reachable on port 8000.
2. In this repository:

```bash
flutter run
```

### API base URL

`serverUrl` in `lib/api.dart` is the base URL. The client appends `/notes` and `/notes/{id}`.

| Target | Base URL |
| --- | --- |
| Web | `http://127.0.0.1:8000` |
| Android | `http://10.0.2.2:8000` |
| Every other target | `http://127.0.0.1:8000` |

`10.0.2.2` is the Android emulator address for the host machine. The `api.dart` comment names the iOS simulator, Windows, and macOS for `http://127.0.0.1:8000`; that same URL is what the code returns for every target other than web and Android. Change `serverUrl` if the API is on another host or port.

## Project structure

```
lib/main.dart              Notes screen (load, add, delete, error states)
lib/api.dart               serverUrl, Note, fetchNotes, addNote, deleteNote
test/widget_test.dart      Generated Flutter counter widget test
pubspec.yaml               Package name, SDK constraint, dependencies
analysis_options.yaml      flutter_lints; analyzer excludes the platform folders
android/  ios/  linux/     Flutter platform runners
macos/  web/  windows/
```

`test/widget_test.dart` is still the template counter test. It builds `MyApp` and expects a counter.

## GitHub language label

The GitHub language label shows C++ only because of Flutter's generated platform runner folders. `linux/runner` and `windows/runner` are C++ template code (`*.cc` and `*.cpp`). The notes client is the Dart in `lib/`.
