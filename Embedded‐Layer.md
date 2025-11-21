<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Embedded Layer - Hardware &amp; Arduino</h1>
<h2>Overview</h2>
<p>This document describes the embedded hardware layer of the <strong>Fingerprint-Based Room Access Control System</strong>. The embedded layer handles physical access control through fingerprint authentication, door lock management, and real-time communication with the Firebase backend.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#hardware-components-list">Hardware Components List</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#wiring-diagrams">Wiring Diagrams</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#code-overview">Code Overview</a></li>
<li><a href="https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#arduino-firebase-communication">Arduino-Firebase Communication</a></li>
</ol>
<hr>
<h2>Hardware Components List</h2>
<h3>Required Components</h3>

Component | Specification | Quantity | Purpose
-- | -- | -- | --
Arduino Board | Arduino Nano / ESP8266 / ESP32 | 1 | Main microcontroller
Fingerprint Sensor | R307, AS608, or GT-511C3 | 1 | Biometric authentication
Relay Module | 5V Single Channel Relay | 1 | Controls door lock
Electronic Door Lock | 12V Solenoid or Electromagnetic Lock | 1 | Physical locking mechanism
LCD Display | 16x2 or 20x4 I2C LCD with RGB Backlight | 1 | Status messages with color feedback
LED Indicators | 5mm LEDs (Green & Red) | 2 | Visual access status
Buzzer | Active 5V Buzzer | 1 | Audio feedback
Power Supply | 12V 2A DC Adapter | 1 | Powers lock and Arduino
Voltage Regulator | LM7805 (12V to 5V) | 1 | Steps down voltage for Arduino
Resistors | 220Ω for LEDs | 2 | Current limiting
Push Button | Momentary push button | 1 | Manual override (optional)
Breadboard/PCB | Full-size breadboard or custom PCB | 1 | Component mounting
Jumper Wires | Male-to-Male, Male-to-Female | 20+ | Connections
Project Enclosure | Weatherproof box | 1 | Housing for electronics


<hr>
<h4>Retry Strategy</h4>
<p><strong>Exponential Backoff</strong>:</p>
<pre><code>Attempt 1: Wait 1 second
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
Attempt 5: Wait 16 seconds
Max attempts: 5

If all fail: Enter offline mode or log locally
</code></pre>
<hr>
<h3>Offline Mode</h3>
<p><strong>Scenario</strong>: When Firebase is unreachable (network down, server error)</p>
<p><strong>Capabilities</strong>:</p>
<ul>
<li>Use cached user schedules for validation</li>
<li>Store access logs in local EEPROM memory</li>
<li>Continue fingerprint authentication</li>
<li>Sync logs to Firebase when connection restored</li>
</ul>
<p><strong>Limitations</strong>:</p>
<ul>
<li>Cannot validate real-time schedule changes</li>
<li>Limited log storage capacity</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Embedded Layer - Hardware & Arduino

## Overview

This document describes the embedded hardware layer of the **Fingerprint-Based Room Access Control System**. The embedded layer handles physical access control through fingerprint authentication, door lock management, and real-time communication with the Firebase backend.

---

## Table of Contents

1. [[Hardware Components List](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#hardware-components-list)](#hardware-components-list)
2. [[Wiring Diagrams](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#wiring-diagrams)](#wiring-diagrams)
3. [[Code Overview](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#code-overview)](#code-overview)
4. [[Arduino-Firebase Communication](https://claude.ai/chat/4ac8b002-27fd-4501-b519-91be66bea61f#arduino-firebase-communication)](#arduino-firebase-communication)

---

## Hardware Components List

### Required Components

| Component | Specification | Quantity | Purpose |
|-----------|--------------|----------|---------|
| **Arduino Board** | Arduino Nano / ESP8266 / ESP32 | 1 | Main microcontroller |
| **Fingerprint Sensor** | R307, AS608, or GT-511C3 | 1 | Biometric authentication |
| **Relay Module** | 5V Single Channel Relay | 1 | Controls door lock |
| **Electronic Door Lock** | 12V Solenoid or Electromagnetic Lock | 1 | Physical locking mechanism |
| **LCD Display** | 16x2 or 20x4 I2C LCD with RGB Backlight | 1 | Status messages with color feedback |
| **LED Indicators** | 5mm LEDs (Green & Red) | 2 | Visual access status |
| **Buzzer** | Active 5V Buzzer | 1 | Audio feedback |
| **Power Supply** | 12V 2A DC Adapter | 1 | Powers lock and Arduino |
| **Voltage Regulator** | LM7805 (12V to 5V) | 1 | Steps down voltage for Arduino |
| **Resistors** | 220Ω for LEDs | 2 | Current limiting |
| **Push Button** | Momentary push button | 1 | Manual override (optional) |
| **Breadboard/PCB** | Full-size breadboard or custom PCB | 1 | Component mounting |
| **Jumper Wires** | Male-to-Male, Male-to-Female | 20+ | Connections |
| **Project Enclosure** | Weatherproof box | 1 | Housing for electronics |

---

### Component Details

#### 1. Arduino Board Options

**Option A: Arduino Nano**
- **Pros**: Compact, affordable, easy to program
- **Cons**: No built-in WiFi (requires ESP8266 module)
- **Use Case**: Simple systems with external WiFi module

**Option B: ESP8266 (NodeMCU)**
- **Pros**: Built-in WiFi, Arduino-compatible, affordable
- **Cons**: Limited GPIO pins, 3.3V logic
- **Use Case**: WiFi-enabled systems, direct Firebase connection

**Option C: ESP32**  **Recommended**
- **Pros**: Built-in WiFi + Bluetooth, more GPIO pins, faster processor, 3.3V and 5V tolerant
- **Cons**: Slightly more expensive
- **Use Case**: Professional deployments, multiple sensors

---

#### 2. Fingerprint Sensor Options

**R307 Module**
- Capacity: 1000 fingerprints
- Interface: UART (Serial)
- Voltage: 3.3V - 5V
- Response Time: < 500ms
- False Acceptance Rate: < 0.001%

**AS608 Module**
- Capacity: 162 fingerprints (upgradable to 3000)
- Interface: UART (Serial)
- Voltage: 3.6V - 6V
- Response Time: < 300ms
- Reliable and affordable

**GT-511C3 Module**
- Capacity: 200 fingerprints
- Interface: UART (Serial)
- Voltage: 3.3V - 6V
- Response Time: < 1 second
- Good for small deployments

---

#### 3. Electronic Door Lock Types

**Solenoid Lock (12V DC)**
- Mechanical bolt mechanism
- Fail-secure (locked when power off)
- Suitable for lightweight doors
- Current draw: 500mA - 1A

**Electromagnetic Lock (12V DC)**
- Magnetic holding force
- Fail-safe (unlocked when power off)
- Suitable for heavy doors
- Holding force: 60kg - 280kg
- Current draw: 400mA - 500mA

---

#### 4. LCD Display with RGB Backlight

**16x2 I2C LCD Module**
- Interface: I2C (2 wires: SDA, SCL)
- Backlight: RGB controllable
- Colors: Green (access granted), Red (access denied)
- Voltage: 5V

---

## Wiring Diagrams

### System Block Diagram

<img width="578" height="281" alt="System Block Diagram" src="https://github.com/user-attachments/assets/932f92e6-cdc9-40b0-8a5c-b045ca963669" />

```mermaid
graph TB
    subgraph Power["Power Supply System"]
        PS["12V DC Adapter"]
        VR["Voltage Regulator<br/>LM7805"]
        PS -->|12V| VR
        VR -->|5V| Arduino
        PS -->|12V| Relay
    end
    
    subgraph Controller["Arduino ESP32"]
        Arduino["ESP32 Board"]
    end
    
    subgraph Input["Input Devices"]
        FP["Fingerprint Sensor<br/>R307/AS608"]
    end
    
    subgraph Output["Output Devices"]
        Relay["Relay Module"]
        Lock["Electronic Door Lock"]
        LCD["LCD Display<br/>RGB Backlight"]
        LEDG["Green LED"]
        LEDR["Red LED"]
        Buzzer["Buzzer"]
    end
    
    FP -->|"UART (RX/TX)"| Arduino
    Arduino -->|"Digital Pin"| Relay
    Relay -->|"12V Control"| Lock
    Arduino -->|"I2C (SDA/SCL)"| LCD
    Arduino -->|"Digital Pin"| LEDG
    Arduino -->|"Digital Pin"| LEDR
    Arduino -->|"Digital Pin"| Buzzer
    
    style Arduino fill:#c8e6c9
    style FP fill:#bbdefb
    style Lock fill:#ffcdd2
    style LCD fill:#fff9c4
```

---

### Detailed Wiring Diagram

#### ESP32 Pinout

```mermaid
graph LR
    subgraph ESP32["ESP32 Pins"]
        RX2["GPIO16 (RX2)"]
        TX2["GPIO17 (TX2)"]
        SDA["GPIO21 (SDA)"]
        SCL["GPIO22 (SCL)"]
        D25["GPIO25"]
        D26["GPIO26"]
        D27["GPIO27"]
        D14["GPIO14"]
        GND["GND"]
        VIN["VIN (5V)"]
    end
    
    subgraph Fingerprint["Fingerprint Sensor"]
        FP_RX["RX"]
        FP_TX["TX"]
        FP_VCC["VCC"]
        FP_GND["GND"]
    end
    
    subgraph LCD_Module["LCD Display"]
        LCD_SDA["SDA"]
        LCD_SCL["SCL"]
        LCD_VCC["VCC"]
        LCD_GND["GND"]
    end
    
    subgraph Relay_Module["Relay Module"]
        R_IN["IN"]
        R_VCC["VCC"]
        R_GND["GND"]
    end
    
    TX2 -->|"Serial Data"| FP_RX
    RX2 -->|"Serial Data"| FP_TX
    VIN -->|"5V"| FP_VCC
    GND -->|"Ground"| FP_GND
    
    SDA -->|"I2C Data"| LCD_SDA
    SCL -->|"I2C Clock"| LCD_SCL
    VIN -->|"5V"| LCD_VCC
    GND -->|"Ground"| LCD_GND
    
    D25 -->|"Control Signal"| R_IN
    VIN -->|"5V"| R_VCC
    GND -->|"Ground"| R_GND
    
    D26 -->|"Green LED"| LEDG["Green LED + 220Ω"]
    D27 -->|"Red LED"| LEDR["Red LED + 220Ω"]
    D14 -->|"Buzzer Signal"| BUZ["Buzzer"]
    
    GND -->|"Ground"| LEDG
    GND -->|"Ground"| LEDR
    GND -->|"Ground"| BUZ
```

---

### Pin Connection Table

#### Fingerprint Sensor to ESP32

| Fingerprint Sensor Pin | ESP32 Pin | Description |
|------------------------|-----------|-------------|
| VCC | VIN (5V) | Power supply |
| GND | GND | Ground |
| TX | GPIO16 (RX2) | Transmit data to ESP32 |
| RX | GPIO17 (TX2) | Receive data from ESP32 |

#### LCD Display to ESP32 (I2C)

| LCD Pin | ESP32 Pin | Description |
|---------|-----------|-------------|
| VCC | VIN (5V) | Power supply |
| GND | GND | Ground |
| SDA | GPIO21 | I2C Data line |
| SCL | GPIO22 | I2C Clock line |

#### Relay Module to ESP32

| Relay Pin | ESP32 Pin | Description |
|-----------|-----------|-------------|
| VCC | VIN (5V) | Power supply |
| GND | GND | Ground |
| IN | GPIO25 | Control signal |

#### Door Lock to Relay

| Lock Wire | Relay Terminal | Description |
|-----------|---------------|-------------|
| Positive (+) | Relay NO (Normally Open) | Connects to 12V when activated |
| Negative (-) | 12V Power Supply GND | Ground connection |

#### LED Indicators to ESP32

| Component | ESP32 Pin | Additional Component |
|-----------|-----------|---------------------|
| Green LED Anode (+) | GPIO26 | 220Ω Resistor in series |
| Green LED Cathode (-) | GND | - |
| Red LED Anode (+) | GPIO27 | 220Ω Resistor in series |
| Red LED Cathode (-) | GND | - |

#### Buzzer to ESP32

| Buzzer Pin | ESP32 Pin | Description |
|------------|-----------|-------------|
| Positive (+) | GPIO14 | Control signal |
| Negative (-) | GND | Ground |

---

### Complete Circuit Diagram

```
                    ┌─────────────────────────────┐
                    │   12V DC Power Supply       │
                    └──────────┬──────────────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
                │                        ┌────┴────┐
                │                        │ Voltage │
                │                        │Regulator│
                │                        │ LM7805  │
                │                        └────┬────┘
                │                             │ 5V
    ┌───────────┴───────────┐                │
    │    Relay Module       │                │
    │  ┌──────────────┐     │         ┌──────┴──────┐
    │  │   IN  VCC GND │    │         │   ESP32     │
    │  └───┬───┬───┬──┘     │         │             │
    │      │   │   │        │         │  GPIO Pins: │
    │   ┌──┘   │   └────────┼─────────┤  25,26,27   │
    │   │      └────────────┼─────────┤  14,16,17   │
    │   │                   │         │  21,22      │
    │ ┌─┴─┐                 │         └──┬───┬──┬──┬┘
    │ │IN │                 │            │   │  │  │
    │ └─┬─┘                 │            │   │  │  │
    │   │                   │            │   │  │  │
    │ ┌─┴──┐ ┌───┐         │            │   │  │  │
    │ │ NO ├─┤12V│         │            │   │  │  │
    │ └────┘ │Lock        │            │   │  │  │
    │        └───┘         │            │   │  │  │
    └──────────────────────┘            │   │  │  │
                                        │   │  │  │
    ┌──────────────────────────────────┴┐  │  │  │
    │ Fingerprint Sensor (RX/TX)        │  │  │  │
    │ VCC, GND, RX(16), TX(17)         │  │  │  │
    └───────────────────────────────────┘  │  │  │
                                           │  │  │
    ┌──────────────────────────────────────┴──┘  │  │
    │ LCD Display (I2C)                          │  │
    │ VCC, GND, SDA(21), SCL(22)                │  │
    └────────────────────────────────────────────┘  │
                                                    │
    ┌───────────────────────────────────────────────┴─┐
    │ LEDs & Buzzer                                    │
    │ Green LED (26), Red LED (27), Buzzer (14)       │
    └──────────────────────────────────────────────────┘
```

---

### Power Supply Design

#### Option 1: Single 12V Power Supply (Recommended)

**Components:**
- 12V 2A DC adapter
- LM7805 voltage regulator (12V → 5V)
- 2× 100µF capacitors (input/output filtering)
- 1× 10µF capacitor (additional filtering)

**Connections:**
```
12V Adapter → [LM7805 Input] → 5V Output → ESP32/Sensors
          ↓
     12V Direct → Relay → Door Lock
```

**Advantages:**
- Single power source
- Clean 5V for electronics
- Sufficient current for door lock

---

#### Option 2: Dual Power Supply

**Components:**
- 5V 2A USB adapter for ESP32 and sensors
- 12V 2A adapter for door lock

**Advantages:**
- Isolated power domains
- Easier troubleshooting
- No voltage regulator needed

---

## Code Overview

### System Architecture

The Arduino code is organized into several functional modules:
<img width="427" height="293" alt="System Architecture" src="https://github.com/user-attachments/assets/3400a740-c0a5-417d-81bd-9c29fe9f7a0d" />

```mermaid
graph TB
    Main["Main Loop"]
    
    subgraph Initialization["Setup Phase"]
        Init1["WiFi Connection"]
        Init2["Fingerprint Sensor Init"]
        Init3["LCD Initialization"]
        Init4["Firebase Authentication"]
    end
    
    subgraph Core["Core Functions"]
        FP["Fingerprint<br/>Capture & Match"]
        Auth["User<br/>Validation"]
        Schedule["Schedule<br/>Verification"]
        Access["Access<br/>Decision"]
    end
    
    subgraph Output["Output Control"]
        Door["Door Lock<br/>Control"]
        Display["LCD & LED<br/>Display"]
        Sound["Buzzer<br/>Feedback"]
        Log["Firebase<br/>Logging"]
    end
    
    Main --> Init1 --> Init2 --> Init3 --> Init4
    Init4 --> Main
    
    Main --> FP
    FP --> Auth
    Auth --> Schedule
    Schedule --> Access
    
    Access -->|Granted| Door
    Access -->|Granted| Display
    Access -->|Granted| Sound
    Access --> Log
    
    Access -->|Denied| Display
    Access -->|Denied| Sound
    
    style Main fill:#c8e6c9
    style Core fill:#bbdefb
    style Output fill:#fff9c4
```

---

### Code Structure Overview

#### 1. Setup Phase

**Purpose**: Initializes all hardware components and establishes connections.

**Key Operations**:
- Connect to WiFi network
- Initialize fingerprint sensor and verify communication
- Initialize LCD display and show startup message
- Authenticate Arduino with Firebase (get ID token)
- Initialize relay, LEDs, and buzzer pins
- Display "System Ready" message

**Error Handling**:
- If WiFi fails: Retry connection with exponential backoff
- If sensor fails: Display error on LCD, log to serial monitor
- If Firebase fails: Enter offline mode (use cached data)

---

#### 2. Main Loop

**Purpose**: Continuously monitors for fingerprint scans and processes access requests.

**Flow**:
1. Check if finger is placed on sensor
2. If finger detected → Capture fingerprint image
3. Match fingerprint against stored templates
4. If match found → Retrieve fingerprint ID
5. Validate user schedule and room availability
6. Make access decision (grant/deny)
7. Control door lock accordingly
8. Update LCD display with synchronized LED colors
9. Trigger buzzer for audio feedback
10. Log access attempt to Firebase
11. Return to monitoring state

---

#### 3. Fingerprint Processing

**Capture Process**:
- Wait for finger placement
- Capture fingerprint image from sensor
- Extract unique features (minutiae points)
- Convert to template for matching

**Matching Process**:
- Compare captured template against all stored templates
- Calculate confidence score (0-255)
- If score > threshold (typically 50) → Match found
- Retrieve associated fingerprint ID

**Performance**:
- Capture time: 200-300ms
- Matching time: 100-200ms
- Total authentication: < 500ms

---

#### 4. User Validation & Schedule Check

**User Validation**:
- Query Firebase for user document using fingerprint ID
- Retrieve user information (name, department, schedule)
- Check user status (active/suspended)

**Schedule Verification**:
- Get current day of week
- Get current time (hours and minutes)
- Check if current time falls within user's scheduled time slots
- Format: "09:00-11:00" compared against system time

**Decision Logic**:
```
IF fingerprint matched AND user is active AND current time in schedule:
    GRANT ACCESS
ELSE:
    DENY ACCESS with reason
```

---

#### 5. Door Lock Control

**Access Granted Flow**:
1. Set relay pin HIGH (activate relay)
2. Door lock opens (solenoid retracts or electromagnet releases)
3. Display "Access Granted" on LCD
4. Set LCD backlight to GREEN
5. Turn on GREEN LED
6. Buzzer beeps once (200ms)
7. Wait for configured timeout (default: 10 seconds)
8. Set relay pin LOW (deactivate relay)
9. Door lock closes
10. Reset display to "Ready"

**Access Denied Flow**:
1. Keep relay pin LOW (no activation)
2. Display "Access Denied" on LCD with reason
3. Set LCD backlight to RED
4. Turn on RED LED
5. Buzzer beeps twice (100ms each)
6. Wait 3 seconds
7. Reset display to "Ready"

---

#### 6. Visual & Audio Feedback

**LCD Display Messages**:
- Idle: "Place Finger" / "System Ready"
- Scanning: "Scanning..."
- Processing: "Verifying..."
- Success: "Access Granted" + "Welcome [Name]"
- Failure: "Access Denied" + "[Reason]"

**LED Indicators**:
- Green LED ON → Access granted, door unlocked
- Red LED ON → Access denied
- Both OFF → Idle state

**LCD Backlight Colors** (synchronized with LEDs):
- Green backlight → Access granted
- Red backlight → Access denied
- White/Blue backlight → Idle state

**Buzzer Patterns**:
- 1 short beep (200ms) → Access granted
- 2 short beeps (100ms each) → Access denied
- 3 rapid beeps → Error/system warning

---

#### 7. Firebase Communication

**Authentication**:
- Authenticate on startup using service account credentials
- Receive ID token (valid for 1 hour)
- Store token and expiry time
- Auto-refresh token before expiration

**Logging Access Attempts**:
- Construct JSON payload with access details
- Send POST request to Firestore REST API
- Include Authorization header with Bearer token
- Wait for response (200 OK = success)
- Retry on failure with exponential backoff

**Updating Room Status**:
- Send PATCH request to room document
- Update fields: status, current_user, last_access
- Use server timestamp for accuracy

**Error Handling**:
- Network errors: Queue logs locally, sync when connected
- Authentication errors: Re-authenticate and retry
- Rate limiting: Implement exponential backoff

---

### Code Flow Diagram

```mermaid
flowchart TD
    Start([System Start]) --> Setup[Setup Phase]
    Setup --> WiFi{WiFi<br/>Connected?}
    WiFi -->|No| WiFi
    WiFi -->|Yes| InitSensor[Initialize Sensor]
    InitSensor --> InitFirebase[Authenticate with Firebase]
    InitFirebase --> Ready[Display: System Ready]
    
    Ready --> Loop[Main Loop]
    Loop --> WaitFinger{Finger<br/>Detected?}
    WaitFinger -->|No| Loop
    WaitFinger -->|Yes| Capture[Capture Fingerprint]
    
    Capture --> Match{Fingerprint<br/>Matched?}
    Match -->|No| DenyUnknown[Deny: Unknown Fingerprint]
    Match -->|Yes| GetUser[Get User from Firebase]
    
    GetUser --> CheckActive{User<br/>Active?}
    CheckActive -->|No| DenySuspended[Deny: User Suspended]
    CheckActive -->|Yes| CheckSchedule{Time in<br/>Schedule?}
    
    CheckSchedule -->|No| DenyTime[Deny: Outside Schedule]
    CheckSchedule -->|Yes| Grant[Grant Access]
    
    Grant --> UnlockDoor[Activate Relay - Unlock Door]
    UnlockDoor --> GreenDisplay[LCD Green + Green LED]
    GreenDisplay --> BeepOnce[Buzzer: 1 Beep]
    BeepOnce --> LogGranted[Log to Firebase: Granted]
    LogGranted --> Wait[Wait 10 seconds]
    Wait --> LockDoor[Deactivate Relay - Lock Door]
    
    DenyUnknown --> RedDisplay[LCD Red + Red LED]
    DenyTime --> RedDisplay
    DenySuspended --> RedDisplay
    RedDisplay --> BeepTwice[Buzzer: 2 Beeps]
    BeepTwice --> LogDenied[Log to Firebase: Denied]
    
    LogGranted --> Reset[Reset Display]
    LogDenied --> Reset
    LockDoor --> Reset
    Reset --> Loop
    
    style Start fill:#c8e6c9
    style Grant fill:#a5d6a7
    style DenyUnknown fill:#ef9a9a
    style DenyTime fill:#ef9a9a
    style DenySuspended fill:#ef9a9a
    style Loop fill:#bbdefb
```

---

## Arduino-Firebase Communication

### Communication Architecture

```mermaid
sequenceDiagram
    participant Arduino
    participant WiFi
    participant Firebase Auth
    participant Firestore DB
    
    Note over Arduino: System Startup
    Arduino->>WiFi: Connect to Network
    WiFi-->>Arduino: Connected
    
    Arduino->>Firebase Auth: POST /signInWithPassword
    Note right of Firebase Auth: {email, password}
    Firebase Auth-->>Arduino: {idToken, expiresIn}
    Note over Arduino: Store token & expiry
    
    Note over Arduino: Main Loop Running
    Note over Arduino: Fingerprint Matched
    
    Arduino->>Firestore DB: GET /users/{user_id}
    Note right of Firestore DB: Authorization: Bearer {token}
    Firestore DB-->>Arduino: {user data, schedule}
    
    Note over Arduino: Validate Schedule
    Note over Arduino: Decision: GRANT
    
    Arduino->>Firestore DB: POST /access_logs
    Note right of Firestore DB: {user_id, status: "granted"}
    Firestore DB-->>Arduino: 200 OK
    
    Arduino->>Firestore DB: PATCH /rooms/{room_id}
    Note right of Firestore DB: {status: "occupied"}
    Firestore DB-->>Arduino: 200 OK
    
    Note over Arduino: Door Unlocked
```

---

### Communication Protocol Details

#### 1. WiFi Connection

**Process**:
- Arduino connects to WiFi network using SSID and password
- Uses DHCP to obtain IP address
- Establishes secure connection (WPA2)
- Verifies internet connectivity by pinging Firebase server

**Configuration**:
```
SSID: "UniversityWiFi"
Password: "SecurePassword123"
Security: WPA2-PSK
IP Assignment: DHCP
DNS: Automatic (Google DNS 8.8.8.8 as fallback)
```

**Retry Logic**:
- Maximum retry attempts: 5
- Retry interval: 5 seconds (exponential backoff)
- If all retries fail: Enter offline mode

---

#### 2. Firebase Authentication

**Endpoint**: `https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword`

**Method**: POST

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```json
{
  "email": "arduino-room-a@system.local",
  "password": "SECURE_GENERATED_PASSWORD",
  "returnSecureToken": true
}
```

**Response** (Success - 200 OK):
```json
{
  "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6Ij...",
  "email": "arduino-room-a@system.local",
  "refreshToken": "AGEhc0Dwaz7...",
  "expiresIn": "3600",
  "localId": "abc123xyz"
}
```

**Token Management**:
- ID Token valid for: 1 hour (3600 seconds)
- Arduino stores token in memory
- Auto-refresh 5 minutes before expiration
- Refresh token used to obtain new ID token

---

#### 3. Reading User Data (GET Request)

**Endpoint**: `https://firestore.googleapis.com/v1/projects/{PROJECT_ID}/databases/(default)/documents/users/{user_id}`

**Method**: GET

**Request Headers**:
```
Authorization: Bearer {idToken}
Content-Type: application/json
```

**Response** (Success - 200 OK):
```json
{
  "name": "projects/{PROJECT_ID}/databases/(default)/documents/users/user_abc123",
  "fields": {
    "name": {
      "stringValue": "Dr. John Smith"
    },
    "fingerprint_id": {
      "integerValue": "42"
    },
    "status": {
      "stringValue": "active"
    },
    "schedule": {
      "mapValue": {
        "fields": {
          "monday": {
            "arrayValue": {
              "values": [
                {"stringValue": "09:00-11:00"},
                {"stringValue": "14:00-16:00"}
              ]
            }
          }
        }
      }
    }
  },
  "createTime": "2025-01-15T10:30:00Z",
  "updateTime": "2025-01-15T10:30:00Z"
}
```

**Data Extraction**:
- Parse JSON response
- Extract required fields: name, status, schedule
- Convert schedule to local time format
- Cache user data locally for offline fallback

---

#### 4. Writing Access Logs (POST Request)

**Endpoint**: `https://firestore.googleapis.com/v1/projects/{PROJECT_ID}/databases/(default)/documents/access_logs`

**Method**: POST

**Request Headers**:
```
Authorization: Bearer {idToken}
Content-Type: application/json
```

**Request Body**:
```json
{
  "fields": {
    "user_id": {
      "stringValue": "user_abc123"
    },
    "user_name": {
      "stringValue": "Dr. John Smith"
    },
    "fingerprint_id": {
      "integerValue": 42
    },
    "room_id": {
      "stringValue": "room_A"
    },
    "timestamp": {
      "timestampValue": "2025-11-16T14:05:30Z"
    },
    "status": {
      "stringValue": "granted"
    },
    "reason": {
      "stringValue": "Valid schedule"
    },
    "authentication_time": {
      "integerValue": 420
    }
  }
}
```

**Response** (Success - 200 OK):
```json
{
  "name": "projects/{PROJECT_ID}/databases/(default)/documents/access_logs/log_xyz789",
  "fields": { ... },
  "createTime": "2025-11-16T14:05:30.123456Z",
  "updateTime": "2025-11-16T14:05:30.123456Z"
}
```

---

#### 5. Updating Room Status (PATCH Request)

**Endpoint**: `https://firestore.googleapis.com/v1/projects/{PROJECT_ID}/databases/(default)/documents/rooms/{room_id}`

**Method**: PATCH

**Request Headers**:
```
Authorization: Bearer {idToken}
Content-Type: application/json
```

**Request Body**:
```json
{
  "fields": {
    "status": {
      "stringValue": "occupied"
    },
    "current_user": {
      "stringValue": "user_abc123"
    },
    "last_access": {
      "timestampValue": "2025-11-16T14:05:30Z"
    }
  }
}
```

**Update Mask** (optional, for partial updates):
```
?updateMask.fieldPaths=status&updateMask.fieldPaths=current_user&updateMask.fieldPaths=last_access
```

**Response** (Success - 200 OK):
```json
{
  "name": "projects/{PROJECT_ID}/databases/(default)/documents/rooms/room_A",
  "fields": { ... },
  "createTime": "2025-01-10T08:00:00Z",
  "updateTime": "2025-11-16T14:05:30.456789Z"
}
```

---

### Error Handling

#### HTTP Status Codes

| Status Code | Meaning | Arduino Action |
|-------------|---------|----------------|
| 200 OK | Success | Continue operation |
| 400 Bad Request | Invalid data format | Log error, check request structure |
| 401 Unauthorized | Token expired/invalid | Re-authenticate with Firebase |
| 403 Forbidden | Permission denied | Log error, check security rules |
| 404 Not Found | Document doesn't exist | Handle missing data gracefully |
| 429 Too Many Requests | Rate limit exceeded | Implement exponential backoff |
| 500 Internal Server Error | Firebase server error | Retry with backoff |
| 503 Service Unavailable | Firebase temporarily down | Enter offline mode |

---

#### Retry Strategy

**Exponential Backoff**:
```
Attempt 1: Wait 1 second
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
Attempt 5: Wait 16 seconds
Max attempts: 5

If all fail: Enter offline mode or log locally
```

---

### Offline Mode

**Scenario**: When Firebase is unreachable (network down, server error)

**Capabilities**:
- Use cached user schedules for validation
- Store access logs in local EEPROM memory
- Continue fingerprint authentication
- Sync logs to Firebase when connection restored

**Limitations**:
- Cannot validate real-time schedule changes
- Limited log storage capacity