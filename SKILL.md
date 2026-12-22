---
name: android-debug-screen-launcher
description: Creates a debug-only Android launcher that opens a chosen screen directly, skipping splash, login, onboarding, or home, without changing the production entry point. Use when the user wants a debug shortcut, wants Android Studio Run to open a specific screen, wants to skip navigation while debugging UI, or references an app/src/debug folder, specific activity run configuration, or adb launch command for a screen. Works for Activity, XML View, Fragment, and Compose single-activity apps, including Kotlin Multiplatform Android apps.
compatibility: Android Gradle project with a debuggable build type and access to the Android app module.
metadata:
  keywords:
  - android
  - debug
  - launcher
  - specific activity
  - run configuration
  - compose
  - activity
  - src/debug
  - adb
  - fast debug
---

# Android Debug Screen Launcher

Create a local, debug-only entry point that opens any chosen screen directly. The goal is fast UI
iteration: pressing Run or starting an adb command installs the debug build and lands on the target
screen, while release builds and the normal launcher stay untouched.

Prefer keeping every generated file inside the Android app module's `src/debug/` source set. Avoid
adding production navigation hooks just for debugging.

## Workflow

### 1. Inspect the project

Before editing, find:

- Android app module path, namespace, and `applicationId` (`settings.gradle*`,
  `app/build.gradle*`, `android-*.kts`, manifest).
- Whether the project uses **XML Views/Activities/Fragments** or a **Compose single-Activity +
  navigation graph**, or a hybrid.
- Existing debug source set (`src/debug/java`, `src/debug/kotlin`, `src/debug/AndroidManifest.xml`).
- Main Activity type and startup setup: `ComponentActivity` vs `AppCompatActivity`/`FragmentActivity`,
  DI modules, `installSplashScreen`, edge-to-edge, theme, language/layout-direction wrappers, and
  ViewBinding/DataBinding setup when present.
- Target screen entry point:
  - Activity: class name and required Intent extras.
  - XML layout/Fragment: layout resource, Fragment class, container setup, and required arguments.
  - Compose screen/graph: public composable, route, required callbacks, ViewModel/DI assumptions,
    and whether it provides its own theme.
- Android Studio module name in `.idea/workspace.xml` or `.idea/gradle.xml` when creating the run
  configuration.

If the target screen cannot be entered without private production state, stop and ask the user
before adding any tracked production hook. Do not guess credentials or mutate app data unless the
user explicitly wants test data.

### 2. Choose the smallest approach

1. **Target is an Activity:** create a debug `Debug<Screen>LauncherActivity` that starts the target
   Activity directly, optionally forwarding extras. Use this for XML Views and Compose Activities
   alike.
2. **Target is an XML View screen or Fragment inside a single Activity:** create a debug Activity
   that uses the same base class and theme as the main Activity (`AppCompatActivity` when AndroidX
   Fragments/AppCompat theme are used, otherwise `ComponentActivity`). Inflate the target XML layout
   with `setContentView(...)`, initialize ViewBinding/bindings as production does, or attach the target
   Fragment to a `FragmentContainerView`. Use `finish()` for back actions.
3. **Compose screen or navigation graph is publicly callable:** create a debug Activity that hosts
   the target composable/graph directly. Copy only the required startup setup from the main
   Activity (DI, theme, edge-to-edge, layout direction). Wrap the graph in the same theme it uses in
   production. Provide minimal callbacks (`finish()`, no-op, or debug equivalents).
4. **Screen is part of a Compose app with a start-route parameter:** host the app/graph directly from
   the debug Activity if that API is public. If adding an optional start-route parameter is truly
   necessary, keep it a small parameterized API change and tell the user it will appear in Git.
   For local-only debug work, avoid changing production files.
5. **Screen needs private dependencies or deep state:** propose the smallest injectable entry hook
   and confirm before touching production code.

For Compose single-Activity apps, launching the screen's graph directly is usually cleaner than
altering the global back stack. For XML/Fragment apps, prefer hosting the target layout/Fragment
directly over adding a production deep-link or extra. If a "back" action would have nowhere to go,
use `finish()` or add a debug-only fallback.

### 3. Create debug-only files

Use the current project's source language and folder conventions. Prefer `src/debug/java/` for
Kotlin files on Android projects: Android Studio reliably indexes it for run-configuration
validation.

Create:

- `<appModule>/src/debug/AndroidManifest.xml` with an exported debug activity:
  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <manifest xmlns:android="http://schemas.android.com/apk/res/android">
      <application>
          <!-- Debug-only shortcut into <Screen>. Exported so adb can start it. -->
          <activity
              android:name="<applicationId>.debug.Debug<Screen>LauncherActivity"
              android:exported="true" />
      </application>
  </manifest>
  ```
- `<appModule>/src/debug/java/<packagePath>/debug/Debug<Screen>LauncherActivity.kt` (or `.java`).
- Follow the main Activity's DI lifecycle. For example, with an Activity-scoped dependency graph,
  load it in `onCreate` and unload it in `onDestroy`; with Hilt, use the same entry-point pattern as
  the main Activity.
- Reuse the app theme and startup behavior so the debug screen looks like production.
- Keep the class name, package, and adb command in a short KDoc comment.

Use `assets/DebugScreenLauncherActivity.kt.template` for Compose hosting,
`assets/DebugScreenLauncherViewActivity.kt.template` for XML Views/Fragments, and
`assets/AndroidManifest.xml.template` as starting points. See `references/patterns.md` for
Activity, XML Views/Fragment, Compose, and multi-screen examples.

### 4. Add an Android Studio run configuration

Create `.idea/runConfigurations/Debug_<Screen>.xml` using
`assets/runConfiguration.xml.template`:

- `module name`: use the real Android Studio module from `.idea/workspace.xml` if present (often
  `<ProjectName>.<appModule>`).
- `MODE`: `specific_activity`
- `ACTIVITY_CLASS`: fully qualified debug launcher Activity.
- `SKIP_ACTIVITY_VALIDATION`: `true`. Android Studio sometimes rejects debug-only classes that are
  added after its last Gradle sync; skipping validation avoids that false error while the class is
  still verified by Gradle and the merged manifest.
- `ACTIVITY_EXTRA_FLAGS`: optional `--es key value` / `--ez flag true` extras.

Tell the user to run **File → Sync Project with Gradle Files** and select the new configuration
from the Run dropdown. `.idea` is usually Git-ignored; confirm with `git check-ignore`.

### 5. Keep Git clean when requested

If the user wants debug work hidden from Git changes:

1. Keep all debug files under the debug source set and the local `.idea/runConfigurations/` folder.
2. Append the debug source path (for example `<appModule>/src/debug/`) to `.git/info/exclude` —
   local to this clone, no tracked `.gitignore` change.
3. Never stage or commit the debug-only folder unless the user explicitly asks.
4. Verify `git status --short` is clean.

If the user wants to track the debug shortcut in Git instead, skip `.git/info/exclude` and say so.

### 6. Verify

Adjust the module path to the project:

```bash
./gradlew :<appModule>:assembleDebug
```

Verify:

- Build succeeds.
- The debug launcher class exists in `build/intermediates` output.
- The merged debug manifest contains the debug activity with `android:exported="true"`.
- `git status --short` matches the user's requested visibility.
- If the project's instructions require permission for visual/device tests, do not launch or install on
  a device without asking. Offer the commands:

```bash
./gradlew :<appModule>:installDebug
adb shell am start -n <applicationId>/.debug.Debug<Screen>LauncherActivity
```

Use `<applicationId>` from Gradle or the manifest; if the activity is in a different package, use the
fully qualified component name.

### 7. Explain and hand off

Tell the user:

- Which debug-only files were created.
- Why production files were left untouched (or exactly which production files changed, if any).
- The Run configuration name and whether Android Studio needs a Gradle sync/restart.
- The adb command.
- How to remove the debug shortcut later: delete the debug files, delete the run configuration, and
  remove the `.git/info/exclude` line.

## Rules and pitfalls

- Do not change the production launcher Activity or release behavior for a local debug shortcut.
- Do not use `Theme.Translucent.NoTitleBar` when the debug Activity itself hosts Compose/XML UI
  content; it is only for launchers that immediately start another Activity and finish. Use the app
  theme so the screen renders normally.
- For XML Views/Fragments, match the main Activity's base class and AppCompat/Material theme; using
  `ComponentActivity` with an AppCompat theme or support Fragment can fail at runtime.
- Do not leave an empty back stack. If the debug host is a navigation graph, either start from a
  root route underneath it or make the graph's exit callback `finish()`.
- Do not forget DI/binding setup; a screen that works in production may need the Activity-scoped
  graph, ViewBinding initialization, or entry point loaded before UI content renders.
- Do not commit secrets, generated images, or test credentials.
- Prefer small reused helpers for startup setup when a project already has them; otherwise keep the
  debug Activity self-contained so deleting the debug folder removes all changes.
- When multiple screens are needed, either create one debug Activity per screen or one exported
  debug router Activity reading an intent extra for the destination. Keep it debug-only.
