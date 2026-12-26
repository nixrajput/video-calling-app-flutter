# Contributing to LiveBox

Thanks for your interest in LiveBox. Please follow the [Code of Conduct](https://github.com/nixrajput/.github/blob/main/CODE_OF_CONDUCT.md).

## Set up

```bash
git clone https://github.com/nixrajput/video-calling-app-flutter.git
cd video-calling-app-flutter
git config commit.template .gitmessage
```

Install Flutter 3.3.10. The [README](README.md#setup) describes the two files that you must create.

## The checks

```bash
flutter pub get
flutter analyze --no-pub
flutter build bundle
```

CI runs the same commands with the example files. It also scans the history for secrets and the packages for known vulnerabilities. It does not build the Android app, and the repo has no tests. So try your change on a device or an emulator.

## Workflow

1. Create a branch from `master` with a descriptive name, such as `fix/empty-input`.
2. Change only what the PR is about.
3. If users see the change, update the README in the same PR.
4. Open the PR. Its title becomes the commit message, so write it as a Conventional Commit: `fix: handle empty input`.

## Report a problem

Bugs and ideas go to [Issues](https://github.com/nixrajput/video-calling-app-flutter/issues). Never report a vulnerability in a public issue. Follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md) instead.
