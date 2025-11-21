This page describes how to deploy the **Gestion-des-salles** Flutter web application using **GitHub** and **Vercel**, including Firebase integration and build instructions.


# 1. Deployment Workflow Overview

The deployment workflow consists of the following steps:

1. **Local Development:** Developers work on their machines, testing features in Flutter Web.  
2. **Version Control:** Push code to GitHub using Git.  
3. **Continuous Deployment:** Vercel automatically fetches the repository and triggers a build.  
4. **Build & Deployment:** Flutter Web app is compiled, prepared, and deployed.  
5. **Live Application:** Access the application via the Vercel URL.  

This workflow ensures continuous deployment, easy updates, and seamless integration between Flutter Web, Firebase, and Vercel.

![vercel](https://github.com/user-attachments/assets/8ce436bd-f30e-4b0d-ae4f-8b6788363ce3)
---

# 2. Flutter Web Build

## 2.1  Ensure Flutter is installed and configured

Run the following commands to check your Flutter and Dart versions, switch to the stable channel, upgrade Flutter, and enable web support:

```bash
flutter --version
dart --version
flutter channel stable
flutter upgrade
flutter config --enable-web 

```

## 2.2  Verify connected devices

```bash

flutter devices

```

## 2.3 Navigate to your project folder

```bash

cd C:\sallemanager
flutter pub get

``` 

## 2.4 Run the app locally for testing

```bash

flutter run -d chrome

``` 

# 3. Build Command for Deployment

Run the following to create a production-ready web build:

```bash

flutter/bin/flutter build web --release

``` 

Output directory:  

```bash

build/web

``` 

# 4. GitHub → Vercel Integration

## 4.1 Push your Flutter project to GitHub:

```bash

git add .
git commit -m "Prepare for Vercel deployment"
git push origin main

```

## 4.2 Log in to [Vercel](https://vercel.com/)
 and import your repository.

## 4.3 Configure build settings:

Framework Preset: Other

Build Command: 

  ```bash

flutter/bin/flutter build web --release   

   ```

Output Directory:   

```bash

build/web           

  ```

## 5. Vercel automatically builds and deploys your project after each push to GitHub.

## 6. Access the live application at the URL provided by Vercel

https://gestion-des-salles-l4fp-lescrh3fb-ikram-s-projects-10a02058.vercel.app/







