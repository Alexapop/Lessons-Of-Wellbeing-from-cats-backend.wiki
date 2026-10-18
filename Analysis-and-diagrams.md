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
