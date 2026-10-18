### Database Design

**Class** 
* id (PK): Long
* title: String(255)
* description: String(500)
* level: ENUM
* location: String(100)
* startDateTime: LocalDateTime
* durationMinutes: int
* category_id(FK): Long
* guide_id(FK): Long

**Category**
* id (PK): Long
* name: ENUM (Yoga, Ayurveda, Kombucha & Tea Lounge)

**Guide**  (the person who teaches the class)
* id (PK): Long
* name: String(50)

**Host**  (the sanctuary cats)
* id (PK): Long
* name: String(50)

**Class_Host** (intermediary table between Class and Host)
* class_id (PK, FK): Long
* host_id (PK, FK): Long

**User** 
* id (PK): Long
* firstName: String(255)
* lastName: String(255)
* email: String(255) 
* phoneNumber: String(20)
* address: String(255)
* password: String(255) — hashed (BCrypt)
* role: ENUM

**Reservation** (intermediary table between User and Class)
* id (PK): Long
* class_id: Long
* user_id: Long
* status: ENUM (CONFIRMED, CANCELLED)
* notes: String(500) (required only for Kombucha Tea reservation)
* createdAt: LocalDateTime
* unique (user_id, class_id) — a user cannot book the same class twice


***
# Relationships (Cardinality)

* **Class (N) — (1) Category:** each class belongs to one category; a category can include many classes.
* **Class (N) — (1) Guide:** each class is taught by one guide; a guide can teach many classes.
* **Class (N) — (M) Host:** a class can be hosted by one or both cats; each cat can host many classes.
  → resolved by the intermediary table `Class_Host`.
* **Class (N) — (M) User:** a user can book many classes; a class can be booked by many users.
  → resolved by the intermediary table `Reservation`, which also stores the status, notes and creation date.

### Chen diagram

```mermaid
flowchart TB
    CL["CLASS"]:::entity
    CA["CATEGORY"]:::entity
    GU["GUIDE"]:::entity
    HO["HOST"]:::entity
    US["USER"]:::entity

    R1{"BELONGS TO"}:::rel
    R2{"TEACHES"}:::rel
    R3{"HOSTS"}:::rel
    R4{"BOOKS"}:::rel

    CL ===|"N"| R1
    R1 ---|"1"| CA
    GU ---|"1"| R2
    R2 ===|"N"| CL
    HO ---|"M"| R3
    R3 ===|"N"| CL
    US ---|"M"| R4
    R4 ---|"N"| CL

    CL_id(["id (PK)"]):::pk
    CL_title(["title"]):::attr
    CL_desc(["description"]):::attr
    CL_level(["level"]):::attr
    CL_loc(["location"]):::attr
    CL_start(["startDateTime"]):::attr
    CL_dur(["durationMinutes"]):::attr
    CL --- CL_id
    CL --- CL_title
    CL --- CL_desc
    CL --- CL_level
    CL --- CL_loc
    CL --- CL_start
    CL --- CL_dur

    CA_id(["id (PK)"]):::pk
    CA_name(["name: Yoga / Ayurveda / Kombucha and Tea Lounge"]):::attr
    CA --- CA_id
    CA --- CA_name

    GU_id(["id (PK)"]):::pk
    GU_name(["name"]):::attr
    GU --- GU_id
    GU --- GU_name

    HO_id(["id (PK)"]):::pk
    HO_name(["name"]):::attr
    HO --- HO_id
    HO --- HO_name

    US_id(["id (PK)"]):::pk
    US_first(["firstName"]):::attr
    US_last(["lastName"]):::attr
    US_email(["email"]):::attr
    US_phone(["phoneNumber"]):::attr
    US_addr(["address"]):::attr
    US_pwd(["password - BCrypt"]):::attr
    US_role(["role"]):::attr
    US --- US_id
    US --- US_first
    US --- US_last
    US --- US_email
    US --- US_phone
    US --- US_addr
    US --- US_pwd
    US --- US_role

    R4_id(["id (PK)"]):::pk
    R4_status(["status: CONFIRMED / CANCELLED"]):::attr
    R4_notes(["notes"]):::attr
    R4_created(["createdAt"]):::attr
    R4 --- R4_id
    R4 --- R4_status
    R4 --- R4_notes
    R4 --- R4_created

    classDef entity fill:#dbeafe,stroke:#1e40af,stroke-width:2px,color:#0f172a
    classDef rel fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#0f172a
    classDef attr fill:#f8fafc,stroke:#64748b,color:#0f172a
    classDef pk fill:#f8fafc,stroke:#64748b,color:#0f172a,font-weight:bold
```

```mermaid
erDiagram
    CATEGORY ||--o{ CLASS : "categorizes"
    GUIDE ||--o{ CLASS : "teaches"
    CLASS ||--|{ CLASS_HOST : "is hosted by"
    HOST ||--o{ CLASS_HOST : "hosts"
    USER ||--o{ RESERVATION : "makes"
    CLASS ||--o{ RESERVATION : "is booked in"

    CLASS {
        long id PK
        string title "max 255"
        string description "max 500"
        enum level
        string location "max 100"
        datetime startDateTime
        int durationMinutes
        long category_id FK
        long guide_id FK
    }

    CATEGORY {
        long id PK
        enum name "Yoga, Ayurveda, Kombucha and Tea Lounge"
    }

    GUIDE {
        long id PK
        string name "max 50"
    }

    HOST {
        long id PK
        string name "max 50"
    }

    CLASS_HOST {
        long class_id PK "FK"
        long host_id PK "FK"
    }

    USER {
        long id PK
        string firstName "max 255"
        string lastName "max 255"
        string email "max 255"
        string phoneNumber "max 20"
        string address "max 255"
        string password "BCrypt hash"
        enum role
    }

    RESERVATION {
        long id PK
        long class_id FK "unique with user_id"
        long user_id FK "unique with class_id"
        enum status "CONFIRMED, CANCELLED"
        string notes "max 500"
        datetime createdAt
    }
```
