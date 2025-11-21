<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Backend</h1>
<h2>Contents</h2>
<p>This page describes the backend architecture of the system, focusing on Firebase usage, security rules, and how it communicates with both Arduino and Flutter components.</p>
<hr>
<h2>1. Firebase Services Used</h2>
<p>The backend is built entirely on <strong>Firebase</strong>, providing a scalable and real-time infrastructure without the need for a dedicated physical server.</p>
<h3>1.1 Firebase Authentication</h3>
<p>Firebase Authentication is used to manage user access securely.</p>
<p><strong>Key features:</strong></p>
<ul>
<li>
<p>Email &amp; Password authentication for Room Managers / Admins.</p>
</li>
<li>
<p>Unique user IDs (UID) for each authenticated user.</p>
</li>
<li>
<p>Session management handled automatically by Firebase SDK.</p>
</li>
</ul>
<p><strong>Usage examples:</strong></p>
<ul>
<li>
<p>Room Manager logs into the dashboard via Flutter.</p>
</li>
<li>
<p>Firebase validates credentials and returns an authentication token.</p>
</li>
</ul>
<hr>
<h3>1.2 Firestore / Realtime Database</h3>
<p>Firebase Firestore (or Realtime Database) is used for storing and synchronizing system data.</p>
<p><strong>Stored data includes:</strong></p>
<ul>
<li>
<p>Professors information</p>
</li>
<li>
<p>Fingerprint ID references</p>
</li>
<li>
<p>Rooms status and schedules</p>
</li>
<li>
<p>Access logs</p>
</li>
<li>
<p>Door state (locked/unlocked)</p>
</li>
</ul>
<p><strong>Why Firebase Database?</strong></p>
<ul>
<li>
<p>Real-time synchronization</p>
</li>
<li>
<p>High availability</p>
</li>
<li>
<p>Easy integration with Flutter and IoT devices</p>
</li>
</ul>
<hr>
<h2>2. Security Rules Overview</h2>
<p>Firebase security rules control who can read or write data.</p>
<h3>Example Firestore Security Rules:</h3>
<pre><code class="language-js">rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Only authenticated users can read data
    match /{document=**} {
      allow read: if request.auth != null;
    }

    // Only admins can write
    match /users/{userId} {
      allow write: if request.auth != null &amp;&amp; request.auth.token.admin == true;
    }
  }
}
</code></pre>
<h3>Security Concepts:</h3>
<ul>
<li>
<p>✅ Authenticated users can view data</p>
</li>
<li>
<p>🔒 Only authorized admins can modify data</p>
</li>
<li>
<p>🔐 IoT devices use predefined secure keys or tokens</p>
</li>
</ul>
<hr>
<h2>3. Interaction Between Backend, Arduino &amp; Flutter</h2>
<h3>3.1 Arduino Communication</h3>
<p>The Arduino (connected to fingerprint sensor and door lock) interacts with Firebase via:</p>
<ul>
<li>
<p>WiFi module (ESP8266 / ESP32)</p>
</li>
<li>
<p>HTTP requests or Firebase REST API</p>
</li>
</ul>
<p><strong>Data flow example:</strong></p>
<ol>
<li>
<p>Arduino reads fingerprint</p>
</li>
<li>
<p>Sends Fingerprint ID to Firebase</p>
</li>
<li>
<p>Firebase checks access permission</p>
</li>
<li>
<p>Returns "ALLOW" or "DENY"</p>
</li>
<li>
<p>Arduino opens or keeps the door locked</p>
</li>
</ol>
<hr>
<h3>3.2 Flutter Communication</h3>
<p>Flutter acts as the frontend mobile/web dashboard.</p>
<p><strong>Functions:</strong></p>
<ul>
<li>
<p>User authentication</p>
</li>
<li>
<p>Real-time visualization of room status</p>
</li>
<li>
<p>Viewing access logs</p>
</li>
<li>
<p>Managing users and schedules</p>
</li>
</ul>
<p><strong>Workflow:</strong></p>
<ol>
<li>
<p>Flutter requests data from Firebase</p>
</li>
<li>
<p>Firebase sends real-time updates</p>
</li>
<li>
<p>UI updates automatically</p>
</li>
</ol>
<hr>
<h2>4. Example Structure of Collections &amp; Documents</h2>
<h3>Firestore Structure Example:</h3>
<pre><code>/users
   /userId_001
      name: "Dr. Ahmed"
      role: "Professor"
      fingerprintId: "FP1234"

/rooms
   /roomA
      status: "locked"
      schedule: "08:00 - 10:00"

/access_logs
   /log_001
      userId: "userId_001"
      roomId: "roomA"
      timestamp: "2025-06-10 09:23"
      result: "Granted"

/fingerprints
   /FP1234
      linkedUser: "userId_001"
</code></pre>
<hr>
<h2>5. Backend Responsibilities Summary</h2>

Component | Responsibility
-- | --
Firebase Auth | User identity verification
Firestore / Realtime DB | Data storage & synchronization
Security Rules | Access control
Arduino | Physical control & sensor input
Flutter | User interface & monitoring


<hr>
<p>✅ This backend setup ensures:</p>
<ul>
<li>
<p>High security</p>
</li>
<li>
<p>Real-time performance</p>
</li>
<li>
<p>Easy scalability</p>
</li>
<li>
<p>Seamless integration with IoT and mobile apps</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>