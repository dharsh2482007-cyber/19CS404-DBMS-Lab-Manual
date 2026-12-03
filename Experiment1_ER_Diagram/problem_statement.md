
# ER Diagram Workshop – Submission

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
To gain hands-on experience in designing ER diagrams that represent database structures, including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

### ER Diagram
Draw the ER diagram using the following entities and relationships:

MEMBER -- MEMBERSHIP_PLAN
MEMBER -- ENROLLMENT -- PROGRAM
PROGRAM -- PROGRAM_TRAINER -- TRAINER
PROGRAM -- FITNESS_SESSION
TRAINER -- FITNESS_SESSION
MEMBER -- FITNESS_SESSION
FITNESS_SESSION -- ATTENDANCE
MEMBER -- PAYMENT
FITNESS_SESSION -- PAYMENT

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| Member | member_id (PK), name, email, phone, start_date, plan_id (FK) | Stores member details. |
| MembershipPlan | plan_id (PK), plan_name, fee, duration | Stores membership types. |
| Program | program_id (PK), program_name, description, level | Stores fitness programs. |
| Trainer | trainer_id (PK), name, phone, specialty | Stores trainer details. |
| ProgramTrainer | program_id (PK, FK), trainer_id (PK, FK) | Connects programs and trainers. |
| Enrollment | enrollment_id (PK), member_id (FK), program_id (FK), enrolled_on | Records member enrolments. |
| FitnessSession | session_id (PK), trainer_id (FK), member_id (FK), program_id (FK), date_time, session_type | Stores training sessions. |
| Attendance | attendance_id (PK), session_id (FK), member_id (FK), status | Records attendance. |
| Payment | payment_id (PK), member_id (FK), session_id (FK), amount, paid_on, method | Tracks payments. |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| MembershipPlan – Member | 1:N | Member total | One plan can have many members. |
| Member – Program | M:N | Partial | Members can join multiple programs. |
| Program – Trainer | M:N | Partial | Programs can have multiple trainers. |
| Member – FitnessSession | 1:N | Partial | Members can book personal sessions. |
| Trainer – FitnessSession | 1:N | Total | Each session has one trainer. |
| FitnessSession – Attendance | 1:N | Total | Attendance is recorded for sessions. |
| Member – Payment | 1:N | Total | Members can make multiple payments. |

### Assumptions
- Each member has one active membership plan at a time.
- A program can have multiple trainers.
- Members can attend multiple fitness sessions.
- Payments can be made for memberships or personal training sessions.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**
The Central Library wants to manage book lending and cultural events.

### ER Diagram
Draw the ER diagram using the following entities and relationships:

MEMBER -- LOAN -- BOOK_COPY -- BOOK
LOAN -- FINE
MEMBER -- EVENT_REGISTRATION -- EVENT
EVENT -- EVENT_SPEAKER -- SPEAKER
ROOM -- ROOM_BOOKING -- EVENT
MEMBER -- ROOM_BOOKING

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| Member | member_id (PK), name, email, phone, joined_on | Stores library member details. |
| Book | book_id (PK), title, author, category, ISBN | Stores book information. |
| BookCopy | copy_id (PK), book_id (FK), barcode, shelf_location, status | Stores physical book copies. |
| Loan | loan_id (PK), member_id (FK), copy_id (FK), loan_date, due_date, return_date | Tracks borrowing and returning. |
| Fine | fine_id (PK), loan_id (FK), amount, assessed_on, paid_status | Stores overdue fines. |
| LibraryEvent | event_id (PK), title, event_date, description | Stores library events. |
| EventRegistration | registration_id (PK), member_id (FK), event_id (FK), registered_on | Records event registrations. |
| Speaker | speaker_id (PK), name, biography, contact | Stores speaker details. |
| EventSpeaker | event_id (PK, FK), speaker_id (PK, FK) | Connects events and speakers. |
| Room | room_id (PK), room_name, capacity | Stores room details. |
| RoomBooking | booking_id (PK), room_id (FK), event_id (FK), member_id (FK), start_at, end_at, purpose | Tracks room bookings. |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| Book – BookCopy | 1:N | Total | One book can have multiple copies. |
| Member – Loan | 1:N | Loan total | Members can borrow multiple books. |
| BookCopy – Loan | 1:N | Loan total | A copy can be borrowed multiple times over time. |
| Loan – Fine | 1:0..1 | Fine total | A loan may generate a fine. |
| Member – Event | M:N | Partial | Members can register for multiple events. |
| Event – Speaker | M:N | Event total | Each event has one or more speakers. |
| Room – RoomBooking | 1:N | Booking total | Rooms can have multiple bookings over time. |

### Assumptions
- Each book can have multiple physical copies.
- A physical copy can only be borrowed by one member at a time.
- Overdue fines are calculated based on the due date and return date.
- Each event must have at least one speaker.
- Rooms can be booked for events or individual study purposes.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**
A popular restaurant wants to manage reservations, orders, and billing.

### ER Diagram
Draw the ER diagram using the following entities and relationships:

CUSTOMER -- RESERVATION
RESERVATION -- RESERVATION_TABLE -- RESTAURANT_TABLE
RESERVATION -- RESERVATION_WAITER -- WAITER
RESERVATION -- FOOD_ORDER -- ORDER_ITEM -- DISH
CATEGORY -- DISH
RESERVATION -- BILL

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|---|---|---|
| Customer | customer_id (PK), name, phone, email | Stores customer details. |
| Reservation | reservation_id (PK), customer_id (FK), reservation_at, guest_count, source, status | Stores reservations and walk-ins. |
| RestaurantTable | table_id (PK), table_number, capacity, status | Stores restaurant table details. |
| ReservationTable | reservation_id (PK, FK), table_id (PK, FK) | Connects reservations and tables. |
| Waiter | waiter_id (PK), name, phone, shift | Stores waiter details. |
| ReservationWaiter | reservation_id (PK, FK), waiter_id (PK, FK) | Assigns waiters to reservations. |
| FoodOrder | order_id (PK), reservation_id (FK), ordered_at, order_status | Stores customer food orders. |
| Dish | dish_id (PK), category_id (FK), dish_name, description, price | Stores menu items. |
| Category | category_id (PK), category_name | Stores food categories. |
| OrderItem | order_item_id (PK), order_id (FK), dish_id (FK), quantity, unit_price | Stores ordered dishes. |
| Bill | bill_id (PK), reservation_id (FK), food_total, service_charge, tax, grand_total, payment_status | Stores billing details. |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|---|---|---|---|
| Customer – Reservation | 1:N | Reservation total | A customer can make multiple reservations. |
| Reservation – RestaurantTable | M:N | Partial | A reservation may use multiple tables. |
| Reservation – Waiter | M:N | Total | Multiple waiters can serve reservations. |
| Reservation – FoodOrder | 1:N | Order total | A reservation can have multiple orders. |
| FoodOrder – Dish | M:N | OrderItem total | An order contains multiple dishes. |
| Category – Dish | 1:N | Dish total | Each dish belongs to one category. |
| Reservation – Bill | 1:0..1 | Bill total | Each reservation can have one bill. |

### Assumptions
- Walk-in customers are also recorded in the customer database.
- A reservation can be assigned one or more tables depending on the number of guests.
- Multiple waiters can serve one reservation.
- Each food order can contain multiple dishes.
- A single bill is generated for each reservation, including food and service charges.

---

## Final Submission Checklist

1. Complete all three scenarios.
2. Identify entities, relationships, and attributes.
3. Draw ER diagrams using draw.io / diagrams.net.
4. Fill in all tables and assumptions.
5. Submit the completed assignment.
