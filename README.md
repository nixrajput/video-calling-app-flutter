# LiveBox : A Video Calling App

LiveBox is a video calling and conferencing app that allows you to make video calls with your friends and family.

[<img src='screenshots/download.png' height='50' alt='Download' title='Download'>][releases]

- The app is developed using Flutter and Agora SDK.

- The app is currently in development and is not yet available on Play Store.

- The app is currently available for Android only.

- We are open to contributions. If you want to contribute, please read the [CONTRIBUTING.md](CONTRIBUTING.md) file.

- Feel free to open an issue or a pull request.

## Setup

You need Flutter 3.3.10. The code does not compile with a current version, such as 3.44.

1. Create the two files that are not in the repo, because they hold your own keys and server addresses:

   ```bash
   cp -n lib/constants/secrets.example.dart lib/constants/secrets.dart
   cp -n lib/constants/urls.example.dart lib/constants/urls.dart
   ```

2. Replace each `XXX-XXX-XXX-XXX` in both files with your value.
3. Run the app:

   ```bash
   flutter pub get
   flutter run
   ```

CAUTION: Everybody can read the values of `secrets.dart` in a published APK. Never use a GitHub token there that can change anything.

In December 2026, `flutter analyze` and the compilation of the Dart code were tested. The Android build and a call were not tested then.

## Screenshots

### Login Screen

<img src="screenshots/1.png" alt="" width="400" />

### Registration Screen

<img src="screenshots/2.png" alt="" width="400" />

### Home Screen

<img src="screenshots/3.png" alt="" width="400" />

### Join Meeting Screen

<img src="screenshots/4.png" alt="" width="400" />

## Download

You can download the app from the [releases page][releases].

## Authors

- **[Nikhil Rajput][portfolio]** - *Owner & Lead Developer*

## Features

- [x] User Authentication
- [x] Change Profile Picture
- [x] Change Username
- [x] Change Password
- [x] Change Name
- [x] Video Calling & Conferencing

## Future Plans

- [ ] Video quality selection and control
- [ ] Video recording
- [ ] Video frame rate control
- [ ] End to end encryption
- [ ] Video switching and screen sharing
- [ ] Face detection and beautification

## License

This project is licensed under the GPL-3.0 License - see the [LICENSE](LICENSE) file for details

## Connect With Me

[Website][website] | [GitHub][github] | [Facebook][facebook] | [Twitter][twitter] | [LinkedIn][linkedin] | [Instagram][instagram]

[github]: https://github.com/nixrajput
[website]: https://nixlab.co.in
[facebook]: https://facebook.com/nixrajput07
[portfolio]: https://nixrajput.com
[twitter]: https://twitter.com/nixrajput07
[instagram]: https://instagram.com/nixrajput
[linkedin]: https://linkedin.com/in/nixrajput
[releases]: https://github.com/nixrajput/video-calling-app-flutter/releases
