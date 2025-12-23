# Vehicle Rental System — SQL Queries Explained

This project contains SQL queries for a simplified Vehicle Rental System with three core tables: `Users`, `Vehicles`, and `Bookings`. Below are clear explanations of the queries included in `queries.sql` so you can understand what each query does and why.

---

## Query 1: JOIN — Booking info with customer and vehicle name

Purpose: Retrieve booking details together with the customer name and the vehicle name by joining `Bookings`, `Users`, and `Vehicles`.

```sql
SELECT
    b.booking_id,
    u.name AS customer_name,
    v.vehicle_name,
    b.start_date,
    b.end_date,
    b.booking_status AS status
FROM
    Bookings b
    INNER JOIN Users u ON b.user_id = u.user_id
    INNER JOIN Vehicles v ON b.vehicle_id = v.vehicle_id
ORDER BY
    b.booking_id;
```

Explanation:

- INNER JOIN ensures only bookings linked to valid users and vehicles are returned.
- Aliases (`b`, `u`, `v`) make the query concise.
- Useful for reports that need human-readable booking info.

---

## Query 2: EXISTS — Vehicles that have never been booked

Purpose: List all vehicles for which no booking exists.

```sql
SELECT
    vehicle_id,
    vehicle_name AS name,
    vehicle_type AS type,
    model,
    registration_number,
    rental_price_per_day AS rental_price,
    availability_status AS status
FROM
    Vehicles v
WHERE
    NOT EXISTS (
        SELECT 1
        FROM Bookings b
        WHERE b.vehicle_id = v.vehicle_id
    )
ORDER BY
    vehicle_id;
```

Explanation:

- `NOT EXISTS` is an efficient anti-join to find items without related rows.
- Helps identify underutilized assets or candidates for promotions.

---

## Query 3: WHERE — Available vehicles of a specific type (e.g., cars)

Purpose: Retrieve all vehicles of a given type that are currently available.

```sql
SELECT
    vehicle_id,
    vehicle_name AS name,
    vehicle_type AS type,
    model,
    registration_number,
    rental_price_per_day AS rental_price,
    availability_status AS status
FROM
    Vehicles
WHERE
    vehicle_type = 'car'
    AND availability_status = 'available'
ORDER BY
    rental_price_per_day;
```

Explanation:

- Uses `WHERE` to filter individual rows before any grouping.
- Sorts by daily rental price to quickly compare options by cost.

---

## Query 4: GROUP BY + HAVING — Vehicles with more than 2 bookings

Purpose: Count bookings per vehicle and show only vehicles that exceed a threshold (here, > 2 bookings).

```sql
SELECT
    v.vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM
    Vehicles v
    INNER JOIN Bookings b ON v.vehicle_id = b.vehicle_id
GROUP BY
    v.vehicle_id, v.vehicle_name, v.vehicle_type
HAVING
    COUNT(b.booking_id) > 2
ORDER BY
    total_bookings DESC;
```

Explanation:

- `GROUP BY` aggregates bookings per vehicle; `HAVING` filters the aggregated results.
- Useful for identifying popular vehicles and demand trends.

---




# Vehicle Rental System - Theory Questions (Viva Practice)

## Question 1: What is a foreign key and why is it important in relational databases?

### Answer :

A foreign key is a column or set of columns in one table that references the primary key of another table. It creates a link between two tables and enforces referential integrity.

**In our Vehicle Rental System:**

- In the Bookings table, `user_id` is a foreign key that references `user_id` in the Users table
- Similarly, `vehicle_id` in Bookings references `vehicle_id` in the Vehicles table

**Why it's important:**

1. **Data Integrity**: Foreign keys ensure that relationships between tables remain consistent. You cannot create a booking for a user or vehicle that doesn't exist.

2. **Referential Integrity**: It prevents orphaned records. For example, if we try to add a booking with `user_id = 999` but that user doesn't exist, the database will reject it.

3. **Maintains Relationships**: In our system, foreign keys ensure every booking is always connected to a valid user and a valid vehicle.

4. **Cascade Operations**: We can define what happens when a parent record is deleted. In our design, if a user is deleted, all their bookings are automatically deleted too (CASCADE).

**Real-world example:**
Imagine a customer named "John" with `user_id = 1` makes several bookings. The foreign key ensures all his bookings are linked to him. If John's account is deleted, we can automatically clean up all his bookings, maintaining database consistency.

---

## Question 2: What is the difference between WHERE and HAVING clauses in SQL?

### Answer:

**WHERE Clause:**

- Filters rows **before** grouping happens
- Works with individual rows
- Cannot use aggregate functions like COUNT, SUM, AVG
- Used with SELECT, UPDATE, DELETE statements

**HAVING Clause:**

- Filters groups **after** grouping happens
- Works with grouped data
- Can use aggregate functions
- Used only with GROUP BY

**In our Vehicle Rental System - Examples:**

**WHERE Example (Query 3):**

```sql
SELECT * FROM Vehicles
WHERE vehicle_type = 'car' AND availability_status = 'available';
```

This filters individual vehicle rows before any grouping. We're checking each vehicle one by one.

**HAVING Example (Query 4):**

```sql
SELECT vehicle_id, COUNT(*) as total_bookings
FROM Bookings
GROUP BY vehicle_id
HAVING COUNT(*) > 2;
```

This groups bookings by vehicle first, then filters to show only vehicles with more than 2 bookings. We're filtering the grouped results.

---

## Question 3: What is a primary key and what are its characteristics?

### Answer:

A primary key is a column or combination of columns that uniquely identifies each row in a table. It's like a national ID number for database records.

**Characteristics:**

1. **Uniqueness**: Every value must be unique. No two rows can have the same primary key value.

   - In Users table: Each `user_id` is unique (1, 2, 3...)

2. **NOT NULL**: A primary key cannot be NULL or empty. Every row must have a value.

   - We cannot have a user without a `user_id`

3. **Immutable**: Once set, primary key values should not change. If John has `user_id = 1`, it should stay 1 forever.

4. **One per table**: Each table can have only one primary key (but it can be composite - made of multiple columns).

**In our Vehicle Rental System:**

- **Users table**: `user_id` (PRIMARY KEY)
- **Vehicles table**: `vehicle_id` (PRIMARY KEY)
- **Bookings table**: `booking_id` (PRIMARY KEY)

**Why AUTO_INCREMENT?**
We use AUTO_INCREMENT with primary keys so the database automatically generates unique values (1, 2, 3, 4...). This prevents duplicate key errors and makes insertion easier.

**Real-world analogy:**
Think of a primary key like a passport number. Every person has a unique passport number, it's never empty, and it doesn't change throughout your life. This is exactly how primary keys work in databases.

**Without Primary Keys:**
If we didn't have primary keys, we couldn't reliably identify which user made which booking or which vehicle was rented. The database would become chaotic and unreliable.

---

## Question 4: What is the difference between INNER JOIN and LEFT JOIN in SQL?

### Answer :

**INNER JOIN:**

- Returns only matching rows from both tables
- If there's no match, the row is excluded from results
- Shows the intersection of two tables

**LEFT JOIN:**

- Returns all rows from the left table
- Includes matching rows from the right table
- If there's no match, shows NULL for right table columns
- Shows everything from the left + matches from the right

**In our Vehicle Rental System - Examples:**

**INNER JOIN Example (Query 1):**

```sql
SELECT b.booking_id, u.name, v.vehicle_name
FROM Bookings b
INNER JOIN Users u ON b.user_id = u.user_id
INNER JOIN Vehicles v ON b.vehicle_id = v.vehicle_id;
```

This returns only bookings that have both a valid user and a valid vehicle. If a booking somehow had an invalid user_id, it wouldn't appear in results.

**LEFT JOIN Example:**

```sql
SELECT v.vehicle_name, COUNT(b.booking_id) as bookings
FROM Vehicles v
LEFT JOIN Bookings b ON v.vehicle_id = b.vehicle_id
GROUP BY v.vehicle_id;
```

This returns ALL vehicles, even those that have never been booked. Vehicles without bookings will show 0 bookings.

**Visual Difference:**

**INNER JOIN:**

- Users: [1: John, 2: Jane, 3: Bob]
- Bookings: [booking_1: user_id=1, booking_2: user_id=1]
- Result: Only shows John (user_id=1) because only he has bookings

**LEFT JOIN:**

- Users: [1: John, 2: Jane, 3: Bob]
- Bookings: [booking_1: user_id=1, booking_2: user_id=1]
- Result: Shows John with bookings, Jane with NULL, Bob with NULL

**When to use which:**

- **INNER JOIN**: When you only want records that exist in both tables (e.g., show bookings with customer names)
- **LEFT JOIN**: When you want all records from one table regardless of matches (e.g., show all vehicles including those never booked)


---

