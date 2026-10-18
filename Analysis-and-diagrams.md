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
    E_Class["Class"]:::entity
    E_Category["Category"]:::entity
    E_Guide["Guide"]:::entity
    E_Host["Host"]:::entity
    E_User["User"]:::entity

    R_Belongs{"belongs to"}:::rel
    R_Teaches{"teaches"}:::rel
    R_ClassHost{"Class_Host"}:::rel
    R_Reservation{"Reservation"}:::rel

    E_Class ===|"N"| R_Belongs
    R_Belongs ---|"1"| E_Category
    E_Guide ---|"1"| R_Teaches
    R_Teaches ===|"N"| E_Class
    E_Host ---|"M"| R_ClassHost
    R_ClassHost ===|"N"| E_Class
    E_User ---|"M"| R_Reservation
    R_Reservation ---|"N"| E_Class

    A_Class_id(["id"]):::pk
    A_Class_title(["title"]):::attr
    A_Class_description(["description"]):::attr
    A_Class_level(["level"]):::attr
    A_Class_location(["location"]):::attr
    A_Class_start(["startDateTime"]):::attr
    A_Class_duration(["durationMinutes"]):::attr
    A_Class_category(["category_id"]):::attr
    A_Class_guide(["guide_id"]):::attr
    E_Class --- A_Class_id
    E_Class --- A_Class_title
    E_Class --- A_Class_description
    E_Class --- A_Class_level
    E_Class --- A_Class_location
    E_Class --- A_Class_start
    E_Class --- A_Class_duration
    E_Class --- A_Class_category
    E_Class --- A_Class_guide

    A_Category_id(["id"]):::pk
    A_Category_name(["name"]):::attr
    E_Category --- A_Category_id
    E_Category --- A_Category_name

    A_Guide_id(["id"]):::pk
    A_Guide_name(["name"]):::attr
    E_Guide --- A_Guide_id
    E_Guide --- A_Guide_name

    A_Host_id(["id"]):::pk
    A_Host_name(["name"]):::attr
    E_Host --- A_Host_id
    E_Host --- A_Host_name

    A_CH_class(["class_id"]):::pk
    A_CH_host(["host_id"]):::pk
    R_ClassHost --- A_CH_class
    R_ClassHost --- A_CH_host

    A_User_id(["id"]):::pk
    A_User_first(["firstName"]):::attr
    A_User_last(["lastName"]):::attr
    A_User_email(["email"]):::attr
    A_User_phone(["phoneNumber"]):::attr
    A_User_address(["address"]):::attr
    A_User_password(["password"]):::attr
    A_User_role(["role"]):::attr
    E_User --- A_User_id
    E_User --- A_User_first
    E_User --- A_User_last
    E_User --- A_User_email
    E_User --- A_User_phone
    E_User --- A_User_address
    E_User --- A_User_password
    E_User --- A_User_role

    A_Res_id(["id"]):::pk
    A_Res_class(["class_id"]):::attr
    A_Res_user(["user_id"]):::attr
    A_Res_status(["status"]):::attr
    A_Res_notes(["notes"]):::attr
    A_Res_created(["createdAt"]):::attr
    R_Reservation --- A_Res_id
    R_Reservation --- A_Res_class
    R_Reservation --- A_Res_user
    R_Reservation --- A_Res_status
    R_Reservation --- A_Res_notes
    R_Reservation --- A_Res_created

    classDef entity fill:#dbeafe,stroke:#1e40af,stroke-width:2px,color:#0f172a
    classDef rel fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#0f172a
    classDef attr fill:#f8fafc,stroke:#64748b,color:#0f172a
    classDef pk fill:#f8fafc,stroke:#64748b,color:#0f172a,font-weight:bold
```



### Crow’s Foot diagram

```mermaid
erDiagram
    Category ||--o{ "Class" : "belongs to"
    Guide ||--o{ "Class" : "teaches"
    "Class" ||--|{ "Class_Host" : ""
    Host ||--o{ "Class_Host" : ""
    User ||--o{ Reservation : ""
    "Class" ||--o{ Reservation : ""

    "Class" {
        Long id PK
        String title
        String description
        ENUM level
        String location
        LocalDateTime startDateTime
        int durationMinutes
        Long category_id FK
        Long guide_id FK
    }

    Category {
        Long id PK
        ENUM name
    }

    Guide {
        Long id PK
        String name
    }

    Host {
        Long id PK
        String name
    }

    "Class_Host" {
        Long class_id PK, FK
        Long host_id PK, FK
    }

    User {
        Long id PK
        String firstName
        String lastName
        String email
        String phoneNumber
        String address
        String password
        ENUM role
    }

    Reservation {
        Long id PK
        Long class_id
        Long user_id
        ENUM status
        String notes
        LocalDateTime createdAt
    }
```

