class

<img width="700" height="454" alt="classDiagram" src="https://github.com/user-attachments/assets/72ae5536-0c78-49c6-a750-a1d470dbdcd8" />

Sequence 

<img width="700" height="800" alt="Untitled diagram-2025-11-21-192604" src="https://github.com/user-attachments/assets/0f88f21d-1f78-41af-8d80-f41e104e77d0" />

```mermaid
sequenceDiagram
    participant T as Teacher
    participant F as Fingerprint Scanner
    participant B as Backend Server
    participant DB as Database
    participant D as Door Lock

    T->>F: Places finger on scanner
    F->>F: Extract fingerprint template
    F->>B: Send template + device_id + timestamp

    B->>DB: Match fingerprint
    DB-->>B: Return identity + schedule

    alt Valid fingerprint AND allowed time
        B->>DB: Log CheckInLog(status=Granted)
        B-->>F: Access granted
        F->>D: Unlock door
        D-->>T: Door opens
    else No match OR unauthorized time
        B->>DB: Log CheckInLog(status=Denied)
        B-->>F: Access denied
        F-->>T: Show red LED / denial message
    end

State

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle : Waiting for finger

    Idle --> WaitingForScan : Finger placed
    WaitingForScan --> Scanning : Capture fingerprint

    Scanning --> Matching : Send fingerprint data to server
    Matching --> Verified : Match found & time allowed
    Matching --> Rejected : No match or time not allowed

    Verified --> LoggingSuccess : Log access granted
    LoggingSuccess --> UnlockDoor : Trigger door mechanism
    UnlockDoor --> Idle : Door opens, return to idle

    Rejected --> LoggingFailure : Log access denied
    LoggingFailure --> Idle : Show error indicator

