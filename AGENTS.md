# AI agent guidelines

## Project

**video-calling-app-flutter**: a video calling app for Android with the name LiveBox, built with Flutter, the Agora SDK and GetX.

This is an old project. Keep it working and safe. Do not modernize or restructure it unless the owner asks.

## Checks

Run these commands with Flutter 3.3.10 before you call a change done. CI runs the same ones, a secret scan of the whole history and a vulnerability scan of `pubspec.lock`. The repo has no tests.

```bash
flutter pub get
flutter analyze --no-pub
flutter build bundle
```

They need `lib/constants/secrets.dart` and `lib/constants/urls.dart`. CI copies them from the `.example.dart` files. If you add a constant to one of the two, add it to its example file too.

## Good to know

- Use Flutter 3.3.10. The SDK constraint in `pubspec.yaml` is below Dart 3, and CI uses this version.
- CI does not build the Android app. Before you merge a change in `android/`, such as a Dependabot PR for Gradle, build the APK yourself.
- `secrets.dart` and `urls.dart` are in `.gitignore`. Never commit them. Everybody can read their values in a released APK.
- The app itself looks for updates in the newest GitHub release. It needs a tag such as `v1.0.1+03` and a file `app-release.apk`. So never create a release without the signed APK. The owner makes each release by hand.
- The `*.g.dart` files are generated. After you change a model, run `flutter pub run build_runner build --delete-conflicting-outputs`.

## CI

- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout, unless a later step pushes.
- Never use `pull_request_target`.
- When you add a package manager, add an entry to `.github/dependabot.yml`.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
