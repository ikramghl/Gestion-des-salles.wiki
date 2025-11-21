class

<img width="700" height="454" alt="classDiagram" src="https://github.com/user-attachments/assets/72ae5536-0c78-49c6-a750-a1d470dbdcd8" />

Sequence 

<img width="700" height="800" alt="Untitled diagram-2025-11-21-192604" src="https://github.com/user-attachments/assets/0f88f21d-1f78-41af-8d80-f41e104e77d0" />

State

```mermaid
stateDiagram-v2
    [*] --> Idle

    state Idle {
        Idle: Waiting for finger
    }

    Idle --> WaitingForScan : Finger placed
    WaitingForScan --> Scanning : Capture fingerprint

    Scanning --> Matching : Send fingerprint data to server
    Matching --> Verified : Match found & Time allowed
    Matching --> Rejected : No match or not allowed

    Verified --> LoggingSuccess : Log access granted
    LoggingSuccess --> UnlockDoor : Trigger door mechanism
    UnlockDoor --> Idle : Door opens, return to idle

    Rejected --> LoggingFailure : Log access denied
    LoggingFailure --> Idle : Show error indicator
