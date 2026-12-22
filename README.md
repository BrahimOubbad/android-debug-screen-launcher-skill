# Android Debug Screen Launcher Skill

A reusable agent skill for creating a debug-only Android launcher that opens a chosen screen
directly, skipping splash, login, onboarding, or home. It keeps the production launcher untouched
and can optionally keep all generated files local/ignored so the Git working tree stays clean.

Works with Activity-based apps, Fragment hosts, Compose single-Activity apps, and Kotlin
Multiplatform Android app modules.

## Install

Copy this folder to your agent skills directory, for example:

```bash
cp -r android-debug-screen-launcher-skill ~/.config/opencode/skills/android-debug-screen-launcher
```

Other agents that support `SKILL.md` skills can use the folder directly or load its `SKILL.md`.

## Usage

Ask an agent something like:

> Make a debug shortcut that opens the target screen directly when I run Android debug. Keep the
> debug files ignored from Git and add an Android Studio run configuration.

The skill inspects the project, picks an Activity or Compose screen entry point, adds files under
`<appModule>/src/debug/`, creates an Android Studio specific-activity run configuration, and
verifies the debug build.

See `SKILL.md` for the full workflow and `references/patterns.md` for implementation examples.

## Publish to GitHub

From this folder:

```bash
git init
git add .
git commit -m "feat: add android debug screen launcher skill"
gh repo create android-debug-screen-launcher-skill --public --source=. --remote=origin --push
```

Or create the repository in GitHub first, add its remote, and push:

```bash
git remote add origin git@github.com:<user>/android-debug-screen-launcher-skill.git
git branch -M main
git push -u origin main
```

Then share the repository URL or the raw `SKILL.md` with any agent that supports skills.
