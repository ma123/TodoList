# Todo List

A simple to-do app for Android that groups tasks under tags. Everything is stored on the device in SQLite.

The app name on the phone is **Todo**; the Java package is `sk.source.simplet`.

## Features

- **Tags** (for example *Work*, *Shopping*) on the first screen. Add a tag from the text field; long-press a tag to rename or delete it.
- **Todos inside each tag.** Tap a tag to see its tasks and add new ones.
- **Todo detail:** edit the text, set the priority (`!`, `!!`, `!!!`), pick a due date with a date picker, mark it as done, or delete it after a confirmation dialog.
- The creation date is stored with every todo and tag.

## How the data is stored

`database/Database.java` is a `SQLiteOpenHelper` with three tables:

| Table | Columns |
| --- | --- |
| todos | id, text, status (done or not), priority, due date, created at |
| tags | id, name, created at |
| todo_tags | id, todo id, tag id, created at |

The link table lets a todo be attached to a tag.

## Project structure

```text
src/sk/source/simplet/
├── MainActivity.java            Tag list: add, rename, delete
├── TodoActivity.java            Todos for one tag
├── ShowTodoActivity.java        Todo detail: priority, date, done, delete
├── DialogConfirmDeleteTodo.java Delete confirmation
├── adapter/                     List rows for tags and todos
└── database/                    SQLite helper and the Todo and Tag models
res/                             Layouts, themes, and strings
```

## Building it

This is an Eclipse ADT project from 2015 (`target=android-19`, minimum Android 4.0 / API 14). Eclipse ADT is no longer supported, so the easiest way to build it today is to import it into Android Studio:

1. In Android Studio choose **File → New → Import Project** and select this folder. Android Studio converts the Eclipse project to Gradle.
2. If asked, raise `compileSdk` and `targetSdk` to a version you have installed. The code uses only basic framework classes (activities, list views, `SQLiteOpenHelper`, `DatePickerDialog`), so it builds with newer SDKs.
3. Run it on a device or emulator.

`bin/SimpleT.apk` is an old debug build; `bin/` and `gen/` are generated folders.
