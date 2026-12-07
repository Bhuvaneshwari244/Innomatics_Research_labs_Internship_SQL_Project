# 🏨 Hotel Reservation Operations Analytics | MySQL

![MySQL](https://img.shields.io/badge/Database-MySQL-blue?logo=mysql)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Data Analytics](https://img.shields.io/badge/Domain-Data%20Analytics-purple)
![Internship](https://img.shields.io/badge/Program-Innomatics%20Research%20Labs-green)

## 📌 Project Overview

**Hotel Reservation Operations Analytics** is a SQL-based data analytics project developed as part of my internship at **Innomatics Research Labs**.

The project focuses on analyzing hotel reservation and operational data across multiple hotel properties. It uses a relational database designed in MySQL to understand booking trends, revenue generation, customer behavior, room utilization, booking channel performance, cancellations, no-shows, and staff performance.

The objective is to transform structured hotel data into meaningful business insights that can help hospitality businesses improve operational efficiency, optimize room inventory, strengthen customer retention, and make data-driven decisions.

### 🎯 Project Objectives

- Design a relational database for hotel reservation management.
- Establish relationships between guests, hotels, rooms, bookings, stays, and staff.
- Analyze booking patterns across different properties and booking channels.
- Identify high-revenue hotels and customer segments.
- Evaluate room category preferences and room utilization.
- Analyze cancellations and no-show patterns.
- Understand staff performance and service efficiency.
- Develop actionable business recommendations using SQL.

---

## 🧠 Understanding SQL and Relational Databases

### What is SQL?

**Structured Query Language (SQL)** is a standard language used to communicate with relational database management systems.

SQL allows users to:
- Create and manage databases and tables.
- Insert, update, and delete records.
- Retrieve information using queries.
- Filter, sort, and group data.
- Combine information from multiple tables.
- Perform calculations and aggregations.
- Generate reports for business analysis.

### What is a Relational Database?

A relational database stores information in structured tables consisting of rows and columns.

Tables can be connected through relationships using keys.

For example, a hotel reservation database can maintain separate tables for guests, hotels, rooms, bookings, and stays rather than storing everything in one large table.

### Primary Key and Foreign Key

| Concept | Explanation |
|---|---|
| Primary Key | Uniquely identifies each record in a table |
| Foreign Key | References a primary key in another table |
| One-to-Many | One record in a table can relate to multiple records in another table |
| Referential Integrity | Ensures relationships between related records remain valid |

These concepts help maintain data consistency and reduce unnecessary duplication.

---

## 🏗️ Database Architecture and Schema

The project uses six interconnected relational tables to represent the hotel reservation ecosystem.

### Database Tables

| Table | Description |
|---|---|
| `guests` | Stores guest profiles, customer types, loyalty tiers, and account creation dates |
| `hotels` | Stores hotel properties, city locations, star ratings, room capacities, and opening dates |
| `staff` | Stores staff details, departments, employment status, and performance ratings |
| `rooms` | Stores room numbers, categories, floor levels, nightly rates, and maximum occupancy |
| `bookings` | Stores reservation details, booking channels, requested room categories, durations, and billed amounts |
| `stays` | Stores actual check-in/check-out information, stay statuses, nights stayed, and service requests |

### Database Relationship Model

The project uses relationships between the six tables:

| Relationship | Type | Explanation |
|---|---|---|
| Hotels → Rooms | One-to-Many | One hotel contains multiple rooms |
| Hotels → Bookings | One-to-Many | One hotel receives multiple bookings |
| Guests → Bookings | One-to-Many | One guest can make multiple reservations |
| Bookings → Stays | One-to-Many | A booking can have related stay records |
| Rooms → Stays | One-to-Many | A room can accommodate different stays over time |
| Staff → Stays | One-to-Many | Staff members can handle multiple stays |

### Why Database Normalization Matters

Database normalization organizes data into related tables to reduce duplication and improve consistency.

In this project, guest details, hotel details, room details, booking information, and stay information are maintained separately.

**Benefits:**
- Reduces redundant data.
- Improves data consistency.
- Makes database maintenance easier.
- Supports structured relationships.
- Helps perform multi-table analysis efficiently.

---

## 🔍 SQL Concepts and Techniques Used

### 1. Data Retrieval – SELECT

The `SELECT` statement retrieves data from database tables.

```sql
SELECT *
FROM guests;
```

To retrieve only selected columns:

```sql
SELECT guest_id, guest_name, customer_type
FROM guests;
```

### 2. Filtering – WHERE

The `WHERE` clause filters records based on specified conditions.

```sql
SELECT *
FROM bookings
WHERE booking_channel = 'Website';
```

Common filtering operators:

| Operator | Purpose |
|---|---|
| `=` | Equal to |
| `!=` or `<>` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `BETWEEN` | Within a range |
| `IN` | Matches a list of values |
| `LIKE` | Pattern matching |
| `IS NULL` | Checks missing values |

### 3. Sorting – ORDER BY

The `ORDER BY` clause sorts query results in ascending or descending order.

```sql
SELECT *
FROM bookings
ORDER BY billed_amount DESC;
```

- `ASC`: Ascending order.
- `DESC`: Descending order.

### 4. Aggregate Functions

Aggregate functions calculate summary values from multiple records.

| Function | Purpose |
|---|---|
| `COUNT()` | Counts records |
| `SUM()` | Calculates total |
| `AVG()` | Calculates average |
| `MIN()` | Finds minimum |
| `MAX()` | Finds maximum |
| `ROUND()` | Rounds numeric values |

Example:

```sql
SELECT
    COUNT(*) AS total_bookings,
    SUM(billed_amount) AS total_revenue,
    AVG(billed_amount) AS average_booking_value
FROM bookings;
```

### 5. Grouping – GROUP BY

`GROUP BY` groups records based on common values and is commonly used with aggregate functions.

Example: Analyze bookings by channel.

```sql
SELECT
    booking_channel,
    COUNT(*) AS total_bookings
FROM bookings
GROUP BY booking_channel;
```

### 6. Group Filtering – HAVING

`HAVING` filters grouped results after aggregation.

```sql
SELECT
    booking_channel,
    COUNT(*) AS total_bookings
FROM bookings
GROUP BY booking_channel
HAVING COUNT(*) > 100;
```

**Difference between WHERE and HAVING:**

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters grouped results |
| Applied before grouping | Applied after grouping |
| Commonly used with regular conditions | Commonly used with aggregate conditions |

### 7. Combining Tables – SQL JOINS

Joins combine records from multiple related tables using matching columns.

| Join | Explanation |
|---|---|
| INNER JOIN | Returns matching records from both tables |
| LEFT JOIN | Returns all records from the left table and matching records from the right |
| RIGHT JOIN | Returns all records from the right table and matching records from the left |
| CROSS JOIN | Returns combinations of rows from both tables |

Illustrative example:

```sql
SELECT
    g.guest_id,
    g.guest_name,
    b.booking_id,
    b.billed_amount
FROM guests AS g
INNER JOIN bookings AS b
    ON g.guest_id = b.guest_id;
```

This query combines guest information with their booking records.

### 8. Data Formatting – STR_TO_DATE()

`STR_TO_DATE()` converts a string into a date value using a specified format.

```sql
SELECT STR_TO_DATE('25-02-2026', '%d-%m-%Y');
```

This is useful when importing date information stored as text.

### 9. Limiting Results – LIMIT

`LIMIT` restricts the number of records returned.

```sql
SELECT *
FROM bookings
ORDER BY billed_amount DESC
LIMIT 5;
```

This can be used to identify the top five highest-value bookings.

---

## 📊 Business Analysis and Key Findings

The project analyzes the hotel business from multiple perspectives.

### 1. Overall Business Performance

| Metric | Finding |
|---|---:|
| Unique registered guests | 350 |
| Total bookings | 2,800 |
| Gross revenue | ₹4,58,23,178.73 |
| Room categories | 4 |

The analysis covers Standard, Deluxe, Suite, and Executive room categories.

### 2. Hotel Performance and Booking Channels

Key findings:

- StayPoint Kolkata Residency recorded the highest property-level reservation volume, with 129 bookings.
- StayPoint Mumbai Plaza generated the highest property revenue of ₹23,73,589.85.
- Website bookings accounted for 984 reservations.
- Mobile App bookings accounted for 875 reservations.
- Website and Mobile App together contributed approximately 66.4% of all reservations.
- Standard and Deluxe room categories represented more than 75% of room-category demand.

**Business interpretation:** Direct digital booking channels are important sources of reservations. Hotels can continue improving their websites and mobile booking experience to encourage direct customer engagement.

### 3. Customer Behavior and Revenue Segmentation

Key findings:

- Repeat customers made as many as 11 bookings.
- Individual customers contributed approximately 68.5% of total revenue.
- Corporate customers contributed approximately ₹1.44 crore.
- Average Length of Stay (ALOS) was approximately 2.22 nights.

**Business interpretation:** Individual customers are a major revenue segment, while corporate customers provide an opportunity for recurring business. Loyalty programs and corporate packages can help improve customer retention.

### 4. Booking Fulfillment and Revenue Leakage

The project analyzes the following stay statuses:

| Stay Status | Records | Percentage |
|---|---:|---:|
| Checked-out | 2,117 | 66.1% |
| No-show | 542 | 16.9% |
| Cancelled | 480 | 15.0% |
| In-progress | 61 | 1.9% |

The documented analysis identifies approximately 31.9% of scheduled stay records as cancellations or no-shows.

**Business interpretation:** Cancellations and no-shows can result in lost revenue opportunities and unused room inventory. Hotels should investigate cancellation patterns and introduce suitable booking confirmation policies.

### 5. Room and Staff Performance

Key findings:

- Standard rooms accounted for 1,440 stays.
- Deluxe rooms accounted for 1,018 stays.
- Together, these room categories represented approximately 76.8% of stays.
- Top staff performance ratings ranged from approximately 4.6 to 4.9.
- Completed stays averaged approximately 1.08 service requests.
- The documented upper operational boundary was five service requests per visit.

**Business interpretation:** Standard and Deluxe rooms require effective housekeeping coordination because of their high usage. Staff performance and service-request data can also help management identify operational strengths and areas for improvement.

---

## 💡 Strategic Business Recommendations

Based on the analysis, the following recommendations can support better hotel operations:

| Business Challenge | Recommendation |
|---|---|
| High cancellations and no-shows | Introduce advance deposits and booking confirmation policies |
| Room inventory imbalance | Review room-category demand before allocating inventory |
| Dependence on booking channels | Encourage direct website and mobile app reservations |
| Housekeeping workload | Align staff schedules with room occupancy and stay patterns |
| Corporate customer retention | Introduce corporate packages and flexible business-stay benefits |

These recommendations connect SQL analysis with practical business decisions.

---

## 🔄 Project Workflow

The project follows a structured data analytics workflow:

1. **Understand the Business Problem** – Identify the hotel reservation and operational questions.
2. **Understand the Dataset** – Review the available hotel, guest, room, booking, stay, and staff information.
3. **Design the Database** – Organize data into six related tables.
4. **Establish Relationships** – Use primary keys and foreign keys to connect tables.
5. **Query the Database** – Retrieve and filter records using SQL.
6. **Perform Data Analysis** – Apply joins, aggregations, grouping, and sorting.
7. **Identify Business Patterns** – Examine booking trends, revenue, customer behavior, and stay outcomes.
8. **Generate Insights** – Interpret findings and develop recommendations.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| MySQL Server | Relational database management |
| MySQL Workbench | SQL development and database interaction |
| SQL | Data retrieval, transformation, and analysis |
| Git | Version control |
| GitHub | Project documentation and source-code hosting |

### Skills Demonstrated

- Relational database design
- Database relationships
- Primary and foreign keys
- SQL query writing
- Data filtering and sorting
- Aggregate functions
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Business data analysis
- Customer segmentation
- Revenue analysis
- Operational performance analysis
- Data-driven decision-making

---

## 📁 Repository Structure

```text
Innomatics_Research_labs_Internship_SQL_Project/
│
├── hotel/
│   └── SQL project files
│
├── sprint1.docx
│
├── SQLPPT (1).mp4
│
└── README.md
```

- `hotel/` – Project folder containing the hotel SQL project materials.
- `sprint1.docx` – Project-related sprint documentation.
- `SQLPPT (1).mp4` – Project presentation video.
- `README.md` – Project overview, database documentation, SQL concepts, findings, and recommendations.

---

## 🚀 How to Run the Project

### Prerequisites

- MySQL Server
- MySQL Workbench
- Basic understanding of SQL

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/Innomatics_Research_labs_Internship_SQL_Project.git
```

### Step 2: Open the Project

```bash
cd Innomatics_Research_labs_Internship_SQL_Project
```

### Step 3: Explore the SQL Files

Open the `hotel` folder and locate the SQL project scripts.

### Step 4: Configure MySQL

- Start MySQL Server.
- Open MySQL Workbench.
- Connect to your MySQL instance.
- Review the database creation and table scripts.

### Step 5: Execute the Queries

Run the SQL scripts in the appropriate order, beginning with database and table creation, followed by data loading and analysis queries.

*Note: The exact execution order depends on the SQL files included in the project folder.*

---

## 🎓 Learning Outcomes

Through this project, I strengthened my understanding of:

- Designing relational databases for real-world business scenarios.
- Connecting multiple tables through primary and foreign keys.
- Writing SQL queries to retrieve meaningful information.
- Using joins to combine data from multiple sources.
- Applying aggregate functions to calculate business metrics.
- Analyzing booking channels, revenue, and customer behavior.
- Identifying operational challenges through data analysis.
- Translating SQL query results into actionable business recommendations.

---

## 🔮 Future Enhancements

Potential improvements to this project include:

- Developing an interactive hotel analytics dashboard using Power BI.
- Adding more detailed monthly and seasonal booking analysis.
- Building customer retention and repeat-booking reports.
- Creating automated SQL reports for hotel management.
- Introducing additional performance indicators for room occupancy and revenue management.

---

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

- GitHub: [@Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)
- LinkedIn: [Connect on LinkedIn](https://www.linkedin.com/in/bhuvaneshwari-rebba-650800280/)

**Organization:** Innomatics Research Labs  
**Project:** Hotel Reservation Operations Analytics  
**Database:** MySQL

---

## ⭐ Acknowledgement

I sincerely thank **Innomatics Research Labs** for providing the opportunity to work on this SQL project and strengthen my practical understanding of relational databases, SQL querying, and data analytics.

This project helped me connect database concepts with real-world hospitality business problems and develop a stronger foundation in data-driven analysis.

---

*If you find this project useful, feel free to explore the repository and share your feedback!*
