This page describes how to deploy the **Gestion-des-salles** Flutter web application using **GitHub** and **Vercel**, including Firebase integration and build instructions.

---

# 1. Flutter Web Build

## 1.1  Ensure Flutter is installed and configured

Run the following commands to check your Flutter and Dart versions, switch to the stable channel, upgrade Flutter, and enable web support:

```bash
flutter --version
dart --version
flutter channel stable
flutter upgrade
flutter config --enable-web 

```

## 1.2  Verify connected devices

```bash

flutter devices

```

## 1.3 Navigate to your project folder

```bash

cd C:\sallemanager
flutter pub get

``` 

## 1.4 Run the app locally for testing

```bash

flutter run -d chrome

``` 

# 2. Build Command for Deployment

Run the following to create a production-ready web build:

```bash

flutter/bin/flutter build web --release

``` 

Output directory:  

```bash

build/web

``` 

# 3. GitHub → Vercel Integration

## 1. Push your Flutter project to GitHub:

```bash

git add .
git commit -m "Prepare for Vercel deployment"
git push origin main

```

## 2. Log in to [Vercel](https://vercel.com/)
 and import your repository.

## 3. Configure build settings:

Framework Preset: Other

Build Command: 

  ```bash

flutter/bin/flutter build web --release   

   ```

Output Directory:   

```bash

build/web           

  ```

## 4. Vercel automatically builds and deploys your project after each push to GitHub.

## 5. Access the live application at the URL provided by Vercel

https://gestion-des-salles-l4fp-lescrh3fb-ikram-s-projects-10a02058.vercel.app/



![vercel](https://github.com/user-attachments/assets/8ce436bd-f30e-4b0d-ae4f-8b6788363ce3)



