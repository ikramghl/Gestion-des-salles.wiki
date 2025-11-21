class

<img width="700" height="454" alt="classDiagram" src="https://github.com/user-attachments/assets/72ae5536-0c78-49c6-a750-a1d470dbdcd8" />

Sequence 

<img width="700" height="800" alt="Untitled diagram-2025-11-21-192604" src="https://github.com/user-attachments/assets/0f88f21d-1f78-41af-8d80-f41e104e77d0" />
Level 2 - Dashboard Management (Process 5.0)
Data Flow Diagrams - Fingerprint Room Access Control System
Level 0 - Context Diagram
<img width="508" height="239" alt="Level 0 - Context Diagram" src="https://github.com/user-attachments/assets/ff68501c-0103-43d3-bc95-4c9376462c62" />

Level 1 - Data Flow Diagram
<img width="1817" height="1070" alt="Level 1 - Data Flow Diagram" src="https://github.com/user-attachments/assets/1e3ffb4f-e4fc-4e93-a394-44d05e416d56" />

Level 2 - Fingerprint Authentication Process (Process 1.0)
<img width="815" height="513" alt="Level 2 - Fingerprint Authentication Process (Process 1 0)" src="https://github.com/user-attachments/assets/c8bc3390-6727-430f-9982-1f4dba764f3e" />


Level 2 - Access Verification Process (Process 2.0)
<img width="231" height="281" alt="Level 2 - Access Verification Process (Process 2 0)" src="https://github.com/user-attachments/assets/cb7dd890-d7e5-45d2-97d5-ec3f196353a5" />

Level 2 - Door Control Management (Process 3.0)
<img width="836" height="308" alt="Level 2 - Door Control Management (Process 3 0)" src="https://github.com/user-attachments/assets/e4d24cf5-b71c-49e1-9f7c-9f2f931a1c9e" />

Level 2 - Fingerprint Enrollment Process (Process 6.0)
<img width="1920" height="1080" alt="Level 2 - Fingerprint Enrollment Process (Process 6 0)" src="https://github.com/user-attachments/assets/2aba8aad-621d-4644-beee-ac16aefe1c28" />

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


graph TB
    %% Input
    Manager["Room Manager"]
    
    %% Sub-processes
    P51["Process 5.1<br/>Authenticate<br/>Manager"]
    P52["Process 5.2<br/>Display Room<br/>Status"]
    P53["Process 5.3<br/>Generate<br/>Access Reports"]
    P54["Process 5.4<br/>Manage<br/>Users & Rooms"]
    P55["Process 5.5<br/>Real-time<br/>Updates Handler"]
    P56["Process 5.6<br/>Fingerprint<br/>Management"]
    
    %% Data Stores
    DS1[("D1: Users Database")]
    DS2[("D2: Rooms Database")]
    DS3[("D3: Access Logs")]
    DS4[("D4: Fingerprint Templates")]
    
    %% Data Flows
    Manager -->|"Login Credentials"| P51
    P51 <-->|"Auth Verification"| DS1
    P51 -->|"Session Token"| P52
    P51 -->|"Session Token"| P53
    P51 -->|"Session Token"| P54
    P51 -->|"Session Token"| P56
    
    P52 <-->|"Room Data"| DS2
    P52 -->|"Room Status Display"| Manager
    
    P53 <-->|"Access History"| DS3
    P53 <-->|"User Info"| DS1
    P53 -->|"Reports & Analytics"| Manager
    
    P54 <-->|"CRUD Operations"| DS1
    P54 <-->|"Room Management"| DS2
    P54 -->|"Management Feedback"| Manager
    
    P55 <-->|"Listen to Changes"| DS2
    P55 <-->|"Listen to Changes"| DS3
    P55 -->|"Live Updates"| Manager
    
    P56 <-->|"Fingerprint Data"| DS4
    P56 <-->|"User-Fingerprint Link"| DS1
    P56 -->|"Enrollment Interface"| Manager
    
    style Manager fill:#fff4e1
    style P51 fill:#b2dfdb
    style P52 fill:#b2dfdb
    style P53 fill:#b2dfdb
    style P54 fill:#b2dfdb
    style P55 fill:#b2dfdb
    style P56 fill:#b2dfdb
    style DS1 fill:#ffccbc
    style DS2 fill:#ffccbc
    style DS3 fill:#ffccbc
    style DS4 fill:#fce4ec