# 📝 Notes App
 
**A Flutter notes app that lets you create, edit and delete colorful notes, all stored locally on your device so they work fully offline.**
 
<p align="center">
  <img src="screenshots/1.png" width="260" alt="Screenshot 1" />
  <img src="screenshots/2.png" width="260" alt="Screenshot 2" />
  <img src="screenshots/3.png" width="260" alt="Screenshot 3" />
</p>
 
---
 
## Features
 
- **Add notes** from a bottom sheet with a title, content and a color of your choice
- **Edit notes** by tapping a card: change the title, the content or the color
- **Delete notes** straight from the card with the trash icon
- **Offline storage:** notes are saved on the device with Hive and are still there after you close the app
- **Form validation:** empty titles or content are rejected with a "Required field" message
- **Loading overlay** while a note is being saved
- **Dark theme** with the Poppins font and a clean card-based layout
- Each note shows the **date it was created**
 
## Tech stack
 
| Area | Technology |
|---|---|
| Framework | **Flutter** / **Dart** |
| State management | **flutter_bloc** (Cubit) |
| Local database | **Hive** + `hive_flutter` (code generation with `hive_generator` and `build_runner`) |
| Loading overlay | `modal_progress_hud_nsn` |
| Icons | `font_awesome_flutter` |
| Font | Poppins |
 
## How it works
 
```
 NotesView ──► NotesCubit ──► Hive box (note_box) ──► List<NoteModel> ──► note cards
     │                                ▲
     │ tap "+"                        │ box.add(note)
     ▼                                │
 Bottom sheet ──► AddNoteCubit ───────┘
                       │
                       └─► Loading ► Success / Fail ► NotesCubit.getAllNotes() refreshes the list
```
 
On startup, `main.dart` initializes Hive, registers the `NoteModel` adapter and opens the `note_box` box. `NotesCubit` reads every note from the box and the home screen renders them as cards. Adding a note goes through `AddNoteCubit`, which emits loading, success and failure states, then asks `NotesCubit` to reload the list. Editing and deleting call `save()` and `delete()` directly on the `HiveObject`, then refresh the list.
 
## Project structure
 
```
lib/
├── Cubets/      # add_note_cubit and notes_cubit (state management)
├── Models/      # NoteModel (Hive type) and its generated adapter
├── Views/       # notes_view (home) and edit_view
├── Widgets/     # app bar, note card, list, form, text field, button, color pickers, bottom sheet
├── constants.dart
├── simple_block_observer.dart
└── main.dart
```
 
## Getting started
 
**Prerequisites:** [Flutter SDK](https://docs.flutter.dev/get-started/install) and an emulator or a physical device. No API key or internet connection is needed.
 
```bash
git clone https://github.com/AhmedHossamEissa1/notes_app.git
cd notes_app
flutter pub get
flutter run
```
 
> The Hive adapter (`note_model.g.dart`) is already included. If you change `NoteModel`, regenerate it with `dart run build_runner build --delete-conflicting-outputs`.
 
## Known limitations and next steps
 
- [ ] The **search icon** in the app bar is only a placeholder. Add search by title and content
- [ ] The edit screen **doesn't pre-fill** the current title and content, and doesn't highlight the note's current color
- [ ] No **empty state** message when there are no notes yet
- [ ] Delete happens instantly with **no confirmation or undo**
- [ ] A failed save only prints to the console. Show a SnackBar with the error
- [ ] The date is stored as a plain string without zero padding (e.g. `2024-11-2`). Store a `DateTime` and format it when displaying
- [ ] A fixed 1-second delay is added when saving a note. Remove it
- [ ] `ColorsListView` and `EditColorsListView` are almost identical. Merge them into one reusable widget
- [ ] Add a light theme and a theme toggle
- [ ] Add unit and widget tests for the cubits and the model
 
## Author
 
**Ahmed Hossam**
[Portfolio](https://ahmedhossameissa1.github.io/my-portfolio/) · [GitHub](https://github.com/AhmedHossamEissa1) · [LinkedIn](https://www.linkedin.com/in/ahmed-hossam-a426aa2b1/)
 
