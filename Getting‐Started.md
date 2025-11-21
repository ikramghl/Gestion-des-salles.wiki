<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started Guide</h1>
<h2>Overview</h2>
<p>This guide will walk you through the complete setup process for the <strong>Fingerprint-Based Room Access Control System</strong>, from cloning the repository to running your first access control test.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#clone-the-repository">Clone the Repository</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#install-dependencies">Install Dependencies</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#firebase-setup">Firebase Setup</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#run-the-flutter-dashboard">Run the Flutter Dashboard</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#upload-arduino-sketch">Upload Arduino Sketch</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#initial-system-configuration">Initial System Configuration</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Prerequisites</h2>
<h3>Required Software</h3>
<p>Before you begin, ensure you have the following installed:</p>
<h4>1. Development Tools</h4>

Software | Version | Download Link | Purpose
-- | -- | -- | --
Git | Latest | https://git-scm.com/downloads | Version control
Flutter SDK | 3.10+ | https://flutter.dev/docs/get-started/install | Dashboard development
Dart SDK | Included with Flutter | - | Programming language
Arduino IDE | 2.0+ | https://www.arduino.cc/en/software | Arduino programming
VS Code (Optional) | Latest | https://code.visualstudio.com/ | Code editor


<p><strong>Installation Steps</strong>:</p>
<ol>
<li>Click <strong>Sketch → Include Library → Manage Libraries</strong></li>
<li>Search for library name</li>
<li>Click <strong>Install</strong></li>
<li>Wait for installation</li>
<li>Repeat for all libraries</li>
</ol>
<hr>
<h2>Firebase Setup</h2>
<h3>Step 1: Create Firebase Project</h3>
<ol>
<li>Go to https://console.firebase.google.com/</li>
<li>Click <strong>Add project</strong></li>
<li>Enter project name: <code>fingerprint-access-control</code></li>
<li>Enable Google Analytics (optional)</li>
<li>Click <strong>Create project</strong></li>
<li>Wait for project creation</li>
</ol>
<h3>Step 2: Enable Authentication</h3>
<ol>
<li>In Firebase Console, click <strong>Authentication</strong> in left sidebar</li>
<li>Click <strong>Get started</strong></li>
<li>Click <strong>Sign-in method</strong> tab</li>
<li>Click <strong>Email/Password</strong></li>
<li>Toggle <strong>Enable</strong></li>
<li>Click <strong>Save</strong></li>
</ol>
<h3>Step 3: Create Firestore Database</h3>
<ol>
<li>Click <strong>Firestore Database</strong> in left sidebar</li>
<li>Click <strong>Create database</strong></li>
<li>Select <strong>Start in production mode</strong></li>
<li>Choose a location (closest to your region)</li>
<li>Click <strong>Enable</strong></li>
</ol>
<h3>Step 4: Set Up Security Rules</h3>
<ol>
<li>In Firestore Database, click <strong>Rules</strong> tab</li>
<li>Replace existing rules with:
<pre><code class="language-javascript">rules_version = '2';service cloud.firestore {  match /databases/{database}/documents {    // Allow authenticated users to read/write    match /{document=**} {      allow read, write: if request.auth != null;    }  }}
</code></pre></li>
<li>Click <strong>Publish</strong></li>
</ol>
<p><strong>Note</strong>: These are basic rules. See <a href="https://claude.ai/chat/link-to-security-rules">Backend Architecture</a> for production rules.</p>
<h3>Step 5: Get Firebase Configuration</h3>
<h4>For Flutter Dashboard:</h4>
<ol>
<li>Click <strong>Project settings</strong> (gear icon)</li>
<li>Scroll to <strong>Your apps</strong> section</li>
<li>Click <strong>Web app</strong> icon (&lt;/&gt;)</li>
<li>Register app with nickname: <code>Flutter Dashboard</code></li>
<li>Copy the Firebase configuration</li>
<li>Create file: <code>flutter_dashboard/lib/firebase_options.dart</code></li>
<li>Paste configuration</li>
</ol>
<p><strong>Example <code>firebase_options.dart</code></strong>:</p>
<pre><code class="language-dart">class DefaultFirebaseOptions {
  static const FirebaseOptions web = FirebaseOptions(
    apiKey: 'YOUR_API_KEY',
    appId: 'YOUR_APP_ID',
    messagingSenderId: 'YOUR_SENDER_ID',
    projectId: 'YOUR_PROJECT_ID',
    authDomain: 'YOUR_AUTH_DOMAIN',
    storageBucket: 'YOUR_STORAGE_BUCKET',
  );
}
</code></pre>
<h4>For Arduino:</h4>
<ol>
<li>In <strong>Project settings</strong>, note your <strong>Project ID</strong></li>
<li>In <strong>Project settings → Service accounts</strong>, click <strong>Generate new private key</strong></li>
<li>Save the JSON file (don't commit to Git!)</li>
<li>For Arduino, you'll need:
<ul>
<li>Project ID</li>
<li>Web API Key (from Project settings → General)</li>
</ul>
</li>
</ol>
<h3>Step 6: Create Initial Data Structure</h3>
<ol>
<li>In Firestore Database, click <strong>Start collection</strong></li>
<li>Create these collections:
<ul>
<li><code>users</code></li>
<li><code>rooms</code></li>
<li><code>access_logs</code></li>
</ul>
</li>
<li>Add sample documents to test (see <a href="https://claude.ai/chat/link">Database Structure</a>)</li>
</ol>
<hr>
<h2>Run the Flutter Dashboard</h2>
<h3>Step 1: Connect to Firebase</h3>
<p>The project already has <code>firebase.json</code> configured. You need to:</p>
<ol>
<li>
<p>Ensure you're in the project root:</p>
<pre><code class="language-bash"># Should be in Gestion-des-salles/
</code></pre>
</li>
<li>
<p>Install FlutterFire CLI (if not already installed):</p>
<pre><code class="language-bash">dart pub global activate flutterfire_cli
</code></pre>
</li>
<li>
<p>Configure FlutterFire:</p>
<pre><code class="language-bash">flutterfire configure
</code></pre>
</li>
<li>
<p>Select your Firebase project</p>
</li>
<li>
<p>Select platforms: Web, Windows, macOS, Linux, Android, iOS</p>
</li>
</ol>
<h3>Step 2: Run on Web (Development)</h3>
<pre><code class="language-bash">flutter run -d chrome
</code></pre>
<p><strong>Expected Output</strong>:</p>
<pre><code>Launching lib/main.dart on Chrome in debug mode...
Waiting for connection from debug service on Chrome...
Debug service listening on ws://127.0.0.1:xxxxx
Application started at http://localhost:xxxxx
</code></pre>
<p>The dashboard will automatically open in Chrome.</p>
<h3>Step 3: Run on Desktop (Windows/macOS/Linux)</h3>
<p><strong>Windows</strong>:</p>
<pre><code class="language-bash">flutter run -d windows
</code></pre>
<p><strong>macOS</strong>:</p>
<pre><code class="language-bash">flutter run -d macos
</code></pre>
<p><strong>Linux</strong>:</p>
<pre><code class="language-bash">flutter run -d linux
</code></pre>
<h3>Step 4: Build for Production</h3>
<p><strong>Web</strong>:</p>
<pre><code class="language-bash">flutter build web --release
</code></pre>
<p>Output in: <code>build/web/</code></p>
<p><strong>Desktop</strong>:</p>
<pre><code class="language-bash">flutter build windows --release  # Windows
flutter build macos --release    # macOS
flutter build linux --release    # Linux
</code></pre>
<h3>Step 5: First Login</h3>
<ol>
<li>Dashboard opens with login screen</li>
<li>Create admin account:
<ul>
<li>Go to Firebase Console → Authentication → Users</li>
<li>Click <strong>Add user</strong></li>
<li>Enter email: <code>admin@example.com</code></li>
<li>Enter password: Choose strong password</li>
<li>Click <strong>Add user</strong></li>
</ul>
</li>
<li>Return to dashboard and login with credentials</li>
</ol>
<hr>
<h2>Upload Arduino Sketch</h2>
<h3>Step 1: Configure Arduino Settings</h3>
<ol>
<li>Open Arduino IDE</li>
<li>Open sketch: <code>arduino/fingerprint_access_control/fingerprint_access_control.ino</code></li>
<li>Locate configuration section at top of file</li>
</ol>
<h3>Step 2: Update WiFi Credentials</h3>
<pre><code class="language-cpp">// WiFi Configuration
const char* WIFI_SSID = "YourWiFiName";
const char* WIFI_PASSWORD = "YourWiFiPassword";
</code></pre>
<p>Replace with your actual WiFi credentials.</p>
<h3>Step 3: Update Firebase Configuration</h3>
<pre><code class="language-cpp">// Firebase Configuration
const char* FIREBASE_PROJECT_ID = "your-project-id";
const char* FIREBASE_API_KEY = "your-web-api-key";
const char* ARDUINO_EMAIL = "arduino-room-a@system.local";
const char* ARDUINO_PASSWORD = "SecurePassword123";
</code></pre>
<p><strong>Steps to get values</strong>:</p>
<ol>
<li><strong>FIREBASE_PROJECT_ID</strong>: From Firebase Console → Project Settings</li>
<li><strong>FIREBASE_API_KEY</strong>: From Firebase Console → Project Settings → Web API Key</li>
<li><strong>ARDUINO_EMAIL</strong>: Create in Firebase Console → Authentication → Users</li>
<li><strong>ARDUINO_PASSWORD</strong>: Set when creating Arduino user</li>
</ol>
<h3>Step 4: Update Room Configuration</h3>
<pre><code class="language-cpp">// Room Configuration
const char* ROOM_ID = "room_A";
const char* ROOM_NAME = "Engineering Lab A";
</code></pre>
<p>Match these with room documents in Firestore.</p>
<h3>Step 5: Select Board and Port</h3>
<ol>
<li>Connect Arduino to computer via USB</li>
<li>In Arduino IDE, go to <strong>Tools → Board</strong></li>
<li>Select your board:
<ul>
<li><strong>ESP32 Dev Module</strong> (for ESP32)</li>
<li><strong>NodeMCU 1.0 (ESP-12E Module)</strong> (for ESP8266)</li>
<li><strong>Arduino Nano</strong> (for Nano)</li>
</ul>
</li>
<li>Go to <strong>Tools → Port</strong></li>
<li>Select the COM port (Windows) or /dev/tty port (macOS/Linux)</li>
</ol>
<p><strong>Can't see port?</strong>:</p>
<ul>
<li>Check USB connection</li>
<li>Install USB drivers (CH340 or CP2102 drivers for ESP boards)</li>
<li>Try different USB cable</li>
</ul>
<h3>Step 6: Verify (Compile) Sketch</h3>
<ol>
<li>Click <strong>Verify</strong> button (✓ icon)</li>
<li>Wait for compilation</li>
<li>Check for errors in output window</li>
</ol>
<p><strong>Common Errors</strong>:</p>
<ul>
<li><strong>Missing library</strong>: Install required libraries</li>
<li><strong>Board not selected</strong>: Select correct board</li>
<li><strong>Syntax errors</strong>: Check code modifications</li>
</ul>
<h3>Step 7: Upload to Arduino</h3>
<ol>
<li>Click <strong>Upload</strong> button (→ icon)</li>
<li>Wait for upload process</li>
<li>Watch progress in output window</li>
</ol>
<p><strong>Upload Process</strong>:</p>
<pre><code>Connecting........___....
Writing at 0x00001000... (8%)
Writing at 0x00002000... (16%)
...
Writing at 0x0000e000... (100%)
Leaving...
Hard resetting via RTS pin...
</code></pre>
<h3>Step 8: Monitor Serial Output</h3>
<ol>
<li>Click <strong>Tools → Serial Monitor</strong></li>
<li>Set baud rate to <strong>115200</strong></li>
<li>Watch system boot sequence</li>
</ol>
<p><strong>Expected Output</strong>:</p>
<pre><code>[SYSTEM] Starting Fingerprint Access Control System...
[WIFI] Connecting to YourWiFiName...
[WIFI] Connected! IP: 192.168.1.100
[SENSOR] Initializing fingerprint sensor...
[SENSOR] Sensor initialized. Template count: 0
[FIREBASE] Authenticating...
[FIREBASE] Authentication successful!
[SYSTEM] System ready. Place finger to scan.
</code></pre>
<p><strong>Troubleshooting Boot Issues</strong>:</p>
<ul>
<li>WiFi connection failed → Check SSID/password</li>
<li>Sensor not found → Check wiring</li>
<li>Firebase auth failed → Check credentials</li>
<li>Continuous resets → Check power supply</li>
</ul>
<hr>
<h2>Initial System Configuration</h2>
<h3>Step 1: Create Admin User (Already done in Flutter section)</h3>
<p>Skip if already completed.</p>
<h3>Step 2: Create First Room</h3>
<ol>
<li>Login to Flutter Dashboard</li>
<li>Go to <strong>Rooms</strong> section</li>
<li>Click <strong>Add Room</strong></li>
<li>Fill in details:
<ul>
<li>Room Name: <code>Engineering Lab A</code></li>
<li>Room ID: <code>room_A</code> (must match Arduino config)</li>
<li>Building: <code>Engineering Block</code></li>
<li>Floor: <code>2</code></li>
<li>Capacity: <code>30</code></li>
<li>Door Lock Type: <code>electromagnetic</code></li>
</ul>
</li>
<li>Click <strong>Save</strong></li>
</ol>
<h3>Step 3: Create First Professor</h3>
<ol>
<li>Go to <strong>Users</strong> section</li>
<li>Click <strong>Add User</strong></li>
<li>Fill in details:
<ul>
<li>Name: <code>Dr. John Smith</code></li>
<li>Email: <code>john.smith@example.com</code></li>
<li>Department: <code>Computer Science</code></li>
<li>Role: <code>Professor</code></li>
<li>Status: <code>Active</code></li>
</ul>
</li>
<li>Add schedule:
<ul>
<li>Monday: <code>09:00-11:00</code>, <code>14:00-16:00</code></li>
<li>Wednesday: <code>09:00-11:00</code></li>
<li>Friday: <code>09:00-11:00</code></li>
</ul>
</li>
<li>Click <strong>Save</strong></li>
</ol>
<h3>Step 4: Enroll First Fingerprint</h3>
<ol>
<li>In user list, click <strong>Enroll Fingerprint</strong> for Dr. John Smith</li>
<li>Arduino LCD displays: "Place finger for enrollment"</li>
<li>Place finger on sensor</li>
<li>Remove finger when prompted</li>
<li>Place same finger again when prompted</li>
<li>System confirms: "Enrollment successful"</li>
<li>Dashboard shows fingerprint ID assigned (e.g., ID: 1)</li>
</ol>
<h3>Step 5: Test First Access</h3>
<ol>
<li>Place enrolled finger on sensor</li>
<li>Watch Arduino LCD:
<ul>
<li>"Scanning..."</li>
<li>"Verifying..."</li>
<li>"Access Granted" with green backlight</li>
<li>"Welcome Dr. Smith"</li>
</ul>
</li>
<li>Door should unlock for 10 seconds</li>
<li>Check dashboard:
<ul>
<li>Room status changes to "Occupied"</li>
<li>Access log appears with "Granted" status</li>
</ul>
</li>
</ol>
<hr>
<h2>Troubleshooting</h2>
<h3>Common Issues and Solutions</h3>
<h4>Issue 1: Flutter Build Fails</h4>
<p><strong>Error</strong>: <code>Unable to find suitable Flutter SDK</code></p>
<p><strong>Solution</strong>:</p>
<pre><code class="language-bash">flutter doctor
flutter pub get
flutter clean
flutter pub get
</code></pre>
<hr>
<h4>Issue 2: Arduino Can't Connect to WiFi</h4>
<p><strong>Error</strong>: <code>[WIFI] Connection failed</code></p>
<p><strong>Solutions</strong>:</p>
<ul>
<li>Check SSID and password (case-sensitive)</li>
<li>Ensure 2.4GHz network (ESP doesn't support 5GHz)</li>
<li>Check WiFi signal strength</li>
<li>Verify network allows IoT devices</li>
<li>Try resetting router</li>
</ul>
<hr>
<h4>Issue 3: Firebase Authentication Fails</h4>
<p><strong>Error</strong>: <code>[FIREBASE] Authentication failed: 400</code></p>
<p><strong>Solutions</strong>:</p>
<ul>
<li>Verify API key is correct</li>
<li>Check Arduino user exists in Firebase Authentication</li>
<li>Ensure Email/Password auth is enabled in Firebase</li>
<li>Check internet connectivity</li>
<li>Verify project ID matches</li>
</ul>
<hr>
<h4>Issue 4: Fingerprint Sensor Not Detected</h4>
<p><strong>Error</strong>: <code>[SENSOR] Sensor not found</code></p>
<p><strong>Solutions</strong>:</p>
<ul>
<li>Check wiring connections (RX/TX, VCC, GND)</li>
<li>Verify sensor is powered (LED should be on)</li>
<li>Check baud rate in code (default: 57600)</li>
<li>Try swapping RX/TX connections</li>
<li>Test with different serial pins</li>
<li>Check sensor with example sketches</li>
</ul>
<hr>
<h4>Issue 5: Door Lock Not Working</h4>
<p><strong>Problem</strong>: Lock doesn't activate when access granted</p>
<p><strong>Solutions</strong>:</p>
<ul>
<li>Check relay connections</li>
<li>Verify relay module is powered</li>
<li>Test relay manually (set pin HIGH in setup)</li>
<li>Check lock power supply (12V)</li>
<li>Measure voltage at relay output</li>
<li>Verify relay can handle lock current</li>
</ul>
<hr>
<h4>Issue 6: Dashboard Shows Old Data</h4>
<p><strong>Problem</strong>: Real-time updates not working</p>
<p><strong>Solutions</strong>:</p>
<ul>
<li>Check internet connection</li>
<li>Refresh browser/restart app</li>
<li>Verify Firestore rules allow reads</li>
<li>Check Firebase Console for errors</li>
<li>Clear browser cache</li>
<li>Check Firebase quota limits</li>
</ul>
<hr>
<h3>Getting Help</h3>
<p>If you encounter issues not covered here:</p>
<ol>
<li><strong>Check Serial Monitor</strong>: Look for error messages</li>
<li><strong>Check Firebase Console</strong>: Look for authentication/database errors</li>
<li><strong>Review Documentation</strong>: Refer to specific component docs</li>
<li><strong>GitHub Issues</strong>: Search existing issues or create new one</li>
<li><strong>Community Forum</strong>: Post on project discussion board</li>
</ol>
<hr>
<h3>Useful Commands Reference</h3>
<h4>Flutter Commands</h4>
<pre><code class="language-bash">flutter doctor              # Check installation
flutter pub get            # Install dependencies
flutter clean              # Clean build files
flutter run -d chrome      # Run on web
flutter build web          # Build for production
flutter pub outdated       # Check for updates
</code></pre>
<h4>Git Commands</h4>
<pre><code class="language-bash">git clone &lt;url&gt;            # Clone repository
git pull                   # Update repository
git status                 # Check changes
git add .                  # Stage changes
git commit -m "message"    # Commit changes
git push                   # Push to remote
</code></pre>
<h4>Arduino IDE</h4>
<ul>
<li><strong>Verify</strong>: Ctrl+R (Cmd+R on Mac)</li>
<li><strong>Upload</strong>: Ctrl+U (Cmd+U on Mac)</li>
<li><strong>Serial Monitor</strong>: Ctrl+Shift+M (Cmd+Shift+M on Mac)</li>
</ul>
<hr>
<h2>Next Steps</h2>
<p>Now that your system is running:</p>
<ol>
<li><strong>Add More Users</strong>: Enroll additional professors</li>
<li><strong>Add More Rooms</strong>: Set up multiple access points</li>
<li><strong>Configure Schedules</strong>: Customize access times</li>
<li><strong>Review Logs</strong>: Monitor access attempts</li>
<li><strong>Customize Settings</strong>: Adjust timeouts and behaviors</li>
<li><strong>Security Hardening</strong>: Implement production security rules</li>
</ol>
<p>Refer to the following documentation:</p>
<ul>
<li><a href="https://claude.ai/chat/link">Backend Architecture</a> - Firebase configuration</li>
<li><a href="https://claude.ai/chat/link">Embedded Layer</a> - Hardware details</li>
<li><a href="https://claude.ai/chat/link">Data Flow Diagrams</a> - System architecture</li>
<li><a href="https://claude.ai/chat/link">User Manual</a> - Dashboard usage guide</li>
</ul>
<hr>
<h2>System Requirements Summary</h2>
<h3>Minimum Requirements</h3>
<p><strong>Hardware</strong>:</p>
<ul>
<li>Computer: 4GB RAM, 10GB storage</li>
<li>Arduino: ESP32 or ESP8266</li>
<li>Internet: Stable WiFi connection</li>
</ul>
<p><strong>Software</strong>:</p>
<ul>
<li>Flutter 3.10+</li>
<li>Arduino IDE 2.0+</li>
<li>Modern web browser (Chrome, Firefox, Safari)</li>
</ul>
<h3>Recommended Setup</h3>
<p><strong>Hardware</strong>:</p>
<ul>
<li>Computer: 8GB RAM, 20GB storage</li>
<li>Arduino: ESP32 DevKit</li>
<li>Internet: 10 Mbps+ connection</li>
</ul>
<p><strong>Software</strong>:</p>
<ul>
<li>Flutter 3.16+</li>
<li>Arduino IDE 2.3+</li>
<li>VS Code with Flutter extension</li>
</ul>
<hr>
<p><strong>Congratulations!</strong> Your Fingerprint Access Control System is now set up and ready to use. 🎉</p></body></html><!--EndFragment-->
</body>
</html># Getting Started Guide

## Overview

This guide will walk you through the complete setup process for the **Fingerprint-Based Room Access Control System**, from cloning the repository to running your first access control test.

---

## Table of Contents

1. [[Prerequisites](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#prerequisites)](#prerequisites)
2. [[Clone the Repository](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#clone-the-repository)](#clone-the-repository)
3. [[Install Dependencies](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#install-dependencies)](#install-dependencies)
4. [[Firebase Setup](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#firebase-setup)](#firebase-setup)
5. [[Run the Flutter Dashboard](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#run-the-flutter-dashboard)](#run-the-flutter-dashboard)
6. [[Upload Arduino Sketch](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#upload-arduino-sketch)](#upload-arduino-sketch)
7. [[Initial System Configuration](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#initial-system-configuration)](#initial-system-configuration)
8. [[Troubleshooting](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#troubleshooting)](#troubleshooting)

---

## Prerequisites

### Required Software

Before you begin, ensure you have the following installed:

#### 1. Development Tools

| Software | Version | Download Link | Purpose |
|----------|---------|--------------|---------|
| **Git** | Latest | https://git-scm.com/downloads | Version control |
| **Flutter SDK** | 3.10+ | https://flutter.dev/docs/get-started/install | Dashboard development |
| **Dart SDK** | Included with Flutter | - | Programming language |
| **Arduino IDE** | 2.0+ | https://www.arduino.cc/en/software | Arduino programming |
| **VS Code** (Optional) | Latest | https://code.visualstudio.com/ | Code editor |

#### 2. Hardware Requirements

- Arduino board (ESP32 recommended, or ESP8266/Arduino Nano with WiFi module)
- Fingerprint sensor (R307, AS608, or GT-511C3)
- USB cable for Arduino programming
- All components listed in [[Embedded Layer Documentation](https://claude.ai/chat/link-to-hardware-list)](link-to-hardware-list)

#### 3. Accounts & API Keys

- **Firebase Account**: Free tier is sufficient
- **Google Account**: Required for Firebase
- **WiFi Network**: 2.4GHz network (ESP modules don't support 5GHz)

---

## Clone the Repository

### Step 1: Open Terminal/Command Prompt

**Windows**: Press `Win + R`, type `cmd`, press Enter  
**macOS/Linux**: Open Terminal from Applications

### Step 2: Navigate to Your Projects Directory

```bash
cd Documents
mkdir Projects
cd Projects
```

### Step 3: Clone the Repository

```bash
git clone https://github.com/ikramghl/Gestion-des-salles.git
```

### Step 4: Navigate to Project Directory

```bash
cd Gestion-des-salles
```

### Step 5: Verify Repository Structure

```bash
ls -la  # macOS/Linux
dir     # Windows
```

**Expected Structure**:
```
Gestion-des-salles/
├── android/
├── ios/
├── lib/
│   ├── main.dart
│   ├── pages/
│   └── ...
├── linux/
├── macos/
├── web/
├── windows/
├── test/
├── pubspec.yaml
├── firebase.json
├── README.md
└── .gitignore
```

**Note**: This is a Flutter project. The Arduino code will be in a separate folder or repository.

---

## Install Dependencies

### Flutter Dashboard Dependencies

#### Step 1: Navigate to Flutter Project

The project root is already the Flutter project, so you're in the right place:

```bash
# You should already be in Gestion-des-salles/
pwd  # Verify you're in the project root
```

#### Step 2: Verify Flutter Installation

```bash
flutter doctor
```

**Expected Output**:
```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.16.0)
[✓] Android toolchain
[✓] Chrome - develop for the web
[✓] VS Code (version 1.84.0)
[✓] Connected device (1 available)
```

**If there are issues**:
- Follow the instructions provided by `flutter doctor`
- Install missing components
- Run `flutter doctor` again to verify

#### Step 3: Get Flutter Dependencies

```bash
flutter pub get
```

**Expected Output**:
```
Running "flutter pub get" in Gestion-des-salles...
Resolving dependencies...
+ cloud_firestore 4.13.0
+ firebase_auth 4.15.0
+ firebase_core 2.24.0
...
Got dependencies!
```

#### Step 4: Check for Outdated Packages (Optional)

```bash
flutter pub outdated
```

If updates are available:
```bash
flutter pub upgrade
```

---

### Arduino Dependencies

#### Step 1: Install Arduino IDE

Download and install Arduino IDE 2.0+ from https://www.arduino.cc/en/software

#### Step 2: Install Board Support

**For ESP32**:
1. Open Arduino IDE
2. Go to **File → Preferences**
3. In "Additional Board Manager URLs", add:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Click **OK**
5. Go to **Tools → Board → Boards Manager**
6. Search for "ESP32"
7. Install "esp32 by Espressif Systems"
8. Wait for installation to complete

**For ESP8266**:
1. In "Additional Board Manager URLs", add:
   ```
   http://arduino.esp8266.com/stable/package_esp8266com_index.json
   ```
2. Go to **Tools → Board → Boards Manager**
3. Search for "ESP8266"
4. Install "esp8266 by ESP8266 Community"

#### Step 3: Install Required Libraries

Go to **Sketch → Include Library → Manage Libraries**

Install the following libraries:

| Library Name | Version | Purpose |
|-------------|---------|---------|
| **Adafruit Fingerprint Sensor Library** | Latest | Fingerprint sensor communication |
| **WiFi** (Built-in for ESP32/ESP8266) | - | WiFi connectivity |
| **HTTPClient** (Built-in for ESP32/ESP8266) | - | HTTP requests |
| **ArduinoJson** | 6.x | JSON parsing |
| **LiquidCrystal_I2C** | Latest | LCD display control |

**Installation Steps**:
1. Click **Sketch → Include Library → Manage Libraries**
2. Search for library name
3. Click **Install**
4. Wait for installation
5. Repeat for all libraries

---

## Firebase Setup

### Step 1: Create Firebase Project

1. Go to https://console.firebase.google.com/
2. Click **Add project**
3. Enter project name: `fingerprint-access-control`
4. Enable Google Analytics (optional)
5. Click **Create project**
6. Wait for project creation

### Step 2: Enable Authentication

1. In Firebase Console, click **Authentication** in left sidebar
2. Click **Get started**
3. Click **Sign-in method** tab
4. Click **Email/Password**
5. Toggle **Enable**
6. Click **Save**

### Step 3: Create Firestore Database

1. Click **Firestore Database** in left sidebar
2. Click **Create database**
3. Select **Start in production mode**
4. Choose a location (closest to your region)
5. Click **Enable**

### Step 4: Set Up Security Rules

1. In Firestore Database, click **Rules** tab
2. Replace existing rules with:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       // Allow authenticated users to read/write
       match /{document=**} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```
3. Click **Publish**

**Note**: These are basic rules. See [[Backend Architecture](https://claude.ai/chat/link-to-security-rules)](link-to-security-rules) for production rules.

### Step 5: Get Firebase Configuration

#### For Flutter Dashboard:

1. Click **Project settings** (gear icon)
2. Scroll to **Your apps** section
3. Click **Web app** icon (</>)
4. Register app with nickname: `Flutter Dashboard`
5. Copy the Firebase configuration
6. Create file: `flutter_dashboard/lib/firebase_options.dart`
7. Paste configuration

**Example `firebase_options.dart`**:
```dart
class DefaultFirebaseOptions {
  static const FirebaseOptions web = FirebaseOptions(
    apiKey: 'YOUR_API_KEY',
    appId: 'YOUR_APP_ID',
    messagingSenderId: 'YOUR_SENDER_ID',
    projectId: 'YOUR_PROJECT_ID',
    authDomain: 'YOUR_AUTH_DOMAIN',
    storageBucket: 'YOUR_STORAGE_BUCKET',
  );
}
```

#### For Arduino:

1. In **Project settings**, note your **Project ID**
2. In **Project settings → Service accounts**, click **Generate new private key**
3. Save the JSON file (don't commit to Git!)
4. For Arduino, you'll need:
   - Project ID
   - Web API Key (from Project settings → General)

### Step 6: Create Initial Data Structure

1. In Firestore Database, click **Start collection**
2. Create these collections:
   - `users`
   - `rooms`
   - `access_logs`
3. Add sample documents to test (see [[Database Structure](https://claude.ai/chat/link)](link))

---

## Run the Flutter Dashboard

### Step 1: Connect to Firebase

The project already has `firebase.json` configured. You need to:

1. Ensure you're in the project root:
   ```bash
   # Should be in Gestion-des-salles/
   ```

2. Install FlutterFire CLI (if not already installed):
   ```bash
   dart pub global activate flutterfire_cli
   ```

3. Configure FlutterFire:
   ```bash
   flutterfire configure
   ```

4. Select your Firebase project
5. Select platforms: Web, Windows, macOS, Linux, Android, iOS

### Step 2: Run on Web (Development)

```bash
flutter run -d chrome
```

**Expected Output**:
```
Launching lib/main.dart on Chrome in debug mode...
Waiting for connection from debug service on Chrome...
Debug service listening on ws://127.0.0.1:xxxxx
Application started at http://localhost:xxxxx
```

The dashboard will automatically open in Chrome.

### Step 3: Run on Desktop (Windows/macOS/Linux)

**Windows**:
```bash
flutter run -d windows
```

**macOS**:
```bash
flutter run -d macos
```

**Linux**:
```bash
flutter run -d linux
```

### Step 4: Build for Production

**Web**:
```bash
flutter build web --release
```

Output in: `build/web/`

**Desktop**:
```bash
flutter build windows --release  # Windows
flutter build macos --release    # macOS
flutter build linux --release    # Linux
```

### Step 5: First Login

1. Dashboard opens with login screen
2. Create admin account:
   - Go to Firebase Console → Authentication → Users
   - Click **Add user**
   - Enter email: `admin@example.com`
   - Enter password: Choose strong password
   - Click **Add user**
3. Return to dashboard and login with credentials

---

## Upload Arduino Sketch

### Step 1: Configure Arduino Settings

1. Open Arduino IDE
2. Open sketch: `arduino/fingerprint_access_control/fingerprint_access_control.ino`
3. Locate configuration section at top of file

### Step 2: Update WiFi Credentials

```cpp
// WiFi Configuration
const char* WIFI_SSID = "YourWiFiName";
const char* WIFI_PASSWORD = "YourWiFiPassword";
```

Replace with your actual WiFi credentials.

### Step 3: Update Firebase Configuration

```cpp
// Firebase Configuration
const char* FIREBASE_PROJECT_ID = "your-project-id";
const char* FIREBASE_API_KEY = "your-web-api-key";
const char* ARDUINO_EMAIL = "arduino-room-a@system.local";
const char* ARDUINO_PASSWORD = "SecurePassword123";
```

**Steps to get values**:
1. **FIREBASE_PROJECT_ID**: From Firebase Console → Project Settings
2. **FIREBASE_API_KEY**: From Firebase Console → Project Settings → Web API Key
3. **ARDUINO_EMAIL**: Create in Firebase Console → Authentication → Users
4. **ARDUINO_PASSWORD**: Set when creating Arduino user

### Step 4: Update Room Configuration

```cpp
// Room Configuration
const char* ROOM_ID = "room_A";
const char* ROOM_NAME = "Engineering Lab A";
```

Match these with room documents in Firestore.

### Step 5: Select Board and Port

1. Connect Arduino to computer via USB
2. In Arduino IDE, go to **Tools → Board**
3. Select your board:
   - **ESP32 Dev Module** (for ESP32)
   - **NodeMCU 1.0 (ESP-12E Module)** (for ESP8266)
   - **Arduino Nano** (for Nano)
4. Go to **Tools → Port**
5. Select the COM port (Windows) or /dev/tty port (macOS/Linux)

**Can't see port?**:
- Check USB connection
- Install USB drivers (CH340 or CP2102 drivers for ESP boards)
- Try different USB cable

### Step 6: Verify (Compile) Sketch

1. Click **Verify** button (✓ icon)
2. Wait for compilation
3. Check for errors in output window

**Common Errors**:
- **Missing library**: Install required libraries
- **Board not selected**: Select correct board
- **Syntax errors**: Check code modifications

### Step 7: Upload to Arduino

1. Click **Upload** button (→ icon)
2. Wait for upload process
3. Watch progress in output window

**Upload Process**:
```
Connecting........___....
Writing at 0x00001000... (8%)
Writing at 0x00002000... (16%)
...
Writing at 0x0000e000... (100%)
Leaving...
Hard resetting via RTS pin...
```

### Step 8: Monitor Serial Output

1. Click **Tools → Serial Monitor**
2. Set baud rate to **115200**
3. Watch system boot sequence

**Expected Output**:
```
[SYSTEM] Starting Fingerprint Access Control System...
[WIFI] Connecting to YourWiFiName...
[WIFI] Connected! IP: 192.168.1.100
[SENSOR] Initializing fingerprint sensor...
[SENSOR] Sensor initialized. Template count: 0
[FIREBASE] Authenticating...
[FIREBASE] Authentication successful!
[SYSTEM] System ready. Place finger to scan.
```

**Troubleshooting Boot Issues**:
- WiFi connection failed → Check SSID/password
- Sensor not found → Check wiring
- Firebase auth failed → Check credentials
- Continuous resets → Check power supply

---

## Initial System Configuration

### Step 1: Create Admin User (Already done in Flutter section)

Skip if already completed.

### Step 2: Create First Room

1. Login to Flutter Dashboard
2. Go to **Rooms** section
3. Click **Add Room**
4. Fill in details:
   - Room Name: `Engineering Lab A`
   - Room ID: `room_A` (must match Arduino config)
   - Building: `Engineering Block`
   - Floor: `2`
   - Capacity: `30`
   - Door Lock Type: `electromagnetic`
5. Click **Save**

### Step 3: Create First Professor

1. Go to **Users** section
2. Click **Add User**
3. Fill in details:
   - Name: `Dr. John Smith`
   - Email: `john.smith@example.com`
   - Department: `Computer Science`
   - Role: `Professor`
   - Status: `Active`
4. Add schedule:
   - Monday: `09:00-11:00`, `14:00-16:00`
   - Wednesday: `09:00-11:00`
   - Friday: `09:00-11:00`
5. Click **Save**

### Step 4: Enroll First Fingerprint

1. In user list, click **Enroll Fingerprint** for Dr. John Smith
2. Arduino LCD displays: "Place finger for enrollment"
3. Place finger on sensor
4. Remove finger when prompted
5. Place same finger again when prompted
6. System confirms: "Enrollment successful"
7. Dashboard shows fingerprint ID assigned (e.g., ID: 1)

### Step 5: Test First Access

1. Place enrolled finger on sensor
2. Watch Arduino LCD:
   - "Scanning..."
   - "Verifying..."
   - "Access Granted" with green backlight
   - "Welcome Dr. Smith"
3. Door should unlock for 10 seconds
4. Check dashboard:
   - Room status changes to "Occupied"
   - Access log appears with "Granted" status

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Flutter Build Fails

**Error**: `Unable to find suitable Flutter SDK`

**Solution**:
```bash
flutter doctor
flutter pub get
flutter clean
flutter pub get
```

---

#### Issue 2: Arduino Can't Connect to WiFi

**Error**: `[WIFI] Connection failed`

**Solutions**:
- Check SSID and password (case-sensitive)
- Ensure 2.4GHz network (ESP doesn't support 5GHz)
- Check WiFi signal strength
- Verify network allows IoT devices
- Try resetting router

---

#### Issue 3: Firebase Authentication Fails

**Error**: `[FIREBASE] Authentication failed: 400`

**Solutions**:
- Verify API key is correct
- Check Arduino user exists in Firebase Authentication
- Ensure Email/Password auth is enabled in Firebase
- Check internet connectivity
- Verify project ID matches

---

#### Issue 4: Fingerprint Sensor Not Detected

**Error**: `[SENSOR] Sensor not found`

**Solutions**:
- Check wiring connections (RX/TX, VCC, GND)
- Verify sensor is powered (LED should be on)
- Check baud rate in code (default: 57600)
- Try swapping RX/TX connections
- Test with different serial pins
- Check sensor with example sketches

---

#### Issue 5: Door Lock Not Working

**Problem**: Lock doesn't activate when access granted

**Solutions**:
- Check relay connections
- Verify relay module is powered
- Test relay manually (set pin HIGH in setup)
- Check lock power supply (12V)
- Measure voltage at relay output
- Verify relay can handle lock current

---

#### Issue 6: Dashboard Shows Old Data

**Problem**: Real-time updates not working

**Solutions**:
- Check internet connection
- Refresh browser/restart app
- Verify Firestore rules allow reads
- Check Firebase Console for errors
- Clear browser cache
- Check Firebase quota limits

---

### Getting Help

If you encounter issues not covered here:

1. **Check Serial Monitor**: Look for error messages
2. **Check Firebase Console**: Look for authentication/database errors
3. **Review Documentation**: Refer to specific component docs
4. **GitHub Issues**: Search existing issues or create new one
5. **Community Forum**: Post on project discussion board

---

### Useful Commands Reference

#### Flutter Commands
```bash
flutter doctor              # Check installation
flutter pub get            # Install dependencies
flutter clean              # Clean build files
flutter run -d chrome      # Run on web
flutter build web          # Build for production
flutter pub outdated       # Check for updates
```

#### Git Commands
```bash
git clone <url>            # Clone repository
git pull                   # Update repository
git status                 # Check changes
git add .                  # Stage changes
git commit -m "message"    # Commit changes
git push                   # Push to remote
```

#### Arduino IDE
- **Verify**: Ctrl+R (Cmd+R on Mac)
- **Upload**: Ctrl+U (Cmd+U on Mac)
- **Serial Monitor**: Ctrl+Shift+M (Cmd+Shift+M on Mac)

---

## Next Steps

Now that your system is running:

1. **Add More Users**: Enroll additional professors
2. **Add More Rooms**: Set up multiple access points
3. **Configure Schedules**: Customize access times
4. **Review Logs**: Monitor access attempts
5. **Customize Settings**: Adjust timeouts and behaviors
6. **Security Hardening**: Implement production security rules

Refer to the following documentation:
- [[Backend Architecture](https://claude.ai/chat/link)](link) - Firebase configuration
- [[Embedded Layer](https://claude.ai/chat/link)](link) - Hardware details
- [[Data Flow Diagrams](https://claude.ai/chat/link)](link) - System architecture
- [[User Manual](https://claude.ai/chat/link)](link) - Dashboard usage guide

---

## System Requirements Summary

### Minimum Requirements

**Hardware**:
- Computer: 4GB RAM, 10GB storage
- Arduino: ESP32 or ESP8266
- Internet: Stable WiFi connection

**Software**:
- Flutter 3.10+
- Arduino IDE 2.0+
- Modern web browser (Chrome, Firefox, Safari)

### Recommended Setup

**Hardware**:
- Computer: 8GB RAM, 20GB storage
- Arduino: ESP32 DevKit
- Internet: 10 Mbps+ connection

**Software**:
- Flutter 3.16+
- Arduino IDE 2.3+
- VS Code with Flutter extension

---

**Congratulations!** Your Fingerprint Access Control System is now set up and ready to use. 🎉