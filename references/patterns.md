# Implementation patterns

## 1. Activity-based app

If the target screen is already an Activity, launch it directly:

```kotlin
class DebugTargetLauncherActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (savedInstanceState == null) {
            startActivity(
                Intent(this, TargetActivity::class.java).apply {
                    // add only extras the target Activity accepts
                    putExtra(TargetActivity.EXTRA_ITEM_ID, intent.getStringExtra("item_id"))
                },
            )
        }
        finish()
    }
}
```

Use a translucent theme only when the launcher finishes immediately. If the target Activity needs a
logged-in state or injected globals, copy the same initialization or pass it through a debug fixture.

## 2. Compose single-Activity app

Host the target composable or navigation graph directly inside the debug Activity. Keep the same
theme, DI setup, edge-to-edge, and layout direction as the main Activity.

```kotlin
class DebugTargetLauncherActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            AppTheme {
                TargetGraph(onBackClick = ::finish)
            }
        }
    }
}
```

Avoid modifying the production `NavHost` start destination. If the graph is normally wrapped by a
provider that loads ViewModels or app state, include that provider or create a small debug-only
wrapper in `src/debug`.

## 3. Compose Navigation with a start destination

If the production `App()` accepts a start route, pass the target route from the debug Activity in
the same way as production. If it does not, prefer hosting the target graph directly over adding a
production parameter. If a parameter is necessary, keep it optional with the production default and
tell the user that file is now a real tracked change.

## 4. Multi-module or Kotlin Multiplatform Android app

The Android app module may only contain thin Activities calling a shared Compose `App()`. The debug
Activity can live in `<appModule>/src/debug/java/...` and call a public shared graph/composable,
while reusing the same `Application`/DI init as the main Activity. Keep all debug-only files in the
Android module's debug source set; do not modify shared common code unless there is no public entry
point.

General pattern:

- Debug Activity hosts the public shared screen/graph directly.
- It reproduces only the startup setup the screen needs: DI module load/unload, splash installation,
  edge-to-edge, theme, and layout direction.
- All files live under `<appModule>/src/debug/`, optionally ignored locally through
  `.git/info/exclude`.
- The Android Studio run configuration uses a specific-activity launch with
  `SKIP_ACTIVITY_VALIDATION=true`.

## 5. Multiple debug screens

Create one Activity per screen for clarity, or one debug router with an intent extra:

```kotlin
enum class DebugDestination { Home, Search, Profile }

val destination = intent.getStringExtra("destination") ?: DebugDestination.Home.name
```

Keep the router exported and debug-only. Document one adb command per destination.

## 6. Verification checklist

- [ ] Debug activity extends `ComponentActivity` (or another Android Activity type).
- [ ] `android:exported="true"` is in `src/debug/AndroidManifest.xml`.
- [ ] Activity class exists under `src/debug/` and is compiled into the debug variant.
- [ ] Run configuration uses the correct Gradle module and fully qualified activity class.
- [ ] `SKIP_ACTIVITY_VALIDATION=true` is set for debug-only classes.
- [ ] `./gradlew :<appModule>:assembleDebug` succeeds.
- [ ] Merged manifest contains the activity.
- [ ] `.git/info/exclude` ignores the debug folder when the user wants a clean worktree.
- [ ] `git status --short` is clean if local-only.
