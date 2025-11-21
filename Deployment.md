This page describes how to deploy the Gestion-des-salles Flutter web application using GitHub and Vercel, including Firebase integration and build instructions.

### 1.1 Ensure Flutter is Installed and Configured

Run the following commands to check your Flutter and Dart versions, switch to the stable channel, upgrade Flutter, and enable web support:

```bash
flutter --version
dart --version
flutter channel stable
flutter upgrade
flutter config --enable-web


** 1.2 Verify Connected Devices **

Check which devices (emulators or browsers) are available for Flutter:

flutter devices


Navigate to your project folder:

cd C:\sallemanager
flutter pub get


Run the app locally for testing:

flutter run -d chrome