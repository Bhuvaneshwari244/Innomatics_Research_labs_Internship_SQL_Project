# Innomatics_Research_labs_Internship_SQL_Project


# 🏨 Hotel Reservation Operations Analytics (MySQL)

**Organization:** Innomatics Research Labs  
**Database Engine:** MySQL Server & MySQL Workbench  
**Author:** Bhuvaneshwari Rebba  
**LinkedIn:** [Bhuvaneshwari Rebba](https://www.linkedin.com/in/bhuvaneshwari-rebba-650800280)  
**GitHub:** [@Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)  

---

## 📌 Project Overview
The **Hotel Reservation Operations Analytics** project evaluates lodging operations, booking channel efficiency, customer segmentation, physical room utilization, and workforce performance across multiple hotel properties. 

By designing a normalized relational database in MySQL, this project tracks the full lifecycle from customer booking creation to stay checkout, diagnosing revenue leakage points such as cancellations and unannounced no-shows to provide data-backed operational solutions.

---

## 🏗️ Database Architecture & Schema
The relational database models the hospitality ecosystem across **6 interrelated tables** connected via Primary and Foreign Keys:

* **`guests`**: Master directory of guest profiles, customer types (`Individual`, `Corporate`), loyalty tiers, and account creation dates.
* **`hotels`**: Property master records detailing hotel names, city locations, star ratings, total room capacities, and opening dates.
* **`staff`**: Workforce directory tracking staff IDs, names, assigned departments (`Front Desk`, `Housekeeping`, `Guest Services`), employment status, and performance ratings.
* **`rooms`**: Physical lodging inventory mapping room numbers, room categories (`Standard`, `Deluxe`, `Suite`, `Executive`), floor levels, base nightly rates, and maximum occupancy.
* **`bookings`**: Transactional reservation logs recording booking channels (`Website`, `Mobile App`, `Travel Agent`, `Walk-in`, `Phone`), requested room categories, booked durations, and billed amounts.
* **`stays`**: Fulfillment execution table logging actual check-in/out timestamps, stay statuses (`checked-out`, `no-show`, `cancelled`, `in-progress`), actual nights stayed, and logged service requests.

---

## 🔄 Entity-Relationship (ER) Model
* **`hotels` $\to$ `rooms` & `bookings`** ($1 : N$): Each hotel property operates multiple rooms and accepts multiple bookings.
* **`guests` $\to$ `bookings`** ($1 : N$): A single guest can book multiple stays across different dates.
* **`bookings` $\to$ `stays`** ($1 : N$): Each booking corresponds to an operational stay fulfillment entry.
* **`rooms` $\to$ `stays`** ($1 : N$): Each room hosts various guest stays over time.
* **`staff` $\to$ `stays`** ($1 : N$): Staff members handle check-ins, room cleaning, and stay services.

---

## 🔍 Key SQL Analytics & Business Findings

### 1. High-Level Portfolio Overview
* **Customer Base:** 350 unique registered guest profiles cataloged across all operational properties.
* **Gross Revenue:** Over **₹4.58 Crores** (`₹45,823,178.73`) captured across 2,800 bookings.
* **Room Offerings:** 4 distinct tiers—`Standard`, `Deluxe`, `Suite`, and `Executive`.

### 2. Booking Demand & Channel Distribution
* **Demand Anchors:** **StayPoint Kolkata Residency** led property-level reservation volume with **129 bookings**.
* **Financial Anchor:** **StayPoint Mumbai Plaza** produced the highest revenue at **₹23.73 Lakhs** (`₹2,373,589.85`), driven by higher metropolitan room tariffs.
* **Direct Digital Share:** Direct avenues dominated distribution—**Website (984 bookings)** and **Mobile App (875 bookings)** captured **66.4%** of all reservations, minimizing third-party commission overheads.
* **Consumer Room Preference:** Over 75% of customer demand concentrated in **Standard (1,259 requests)** and **Deluxe (841 requests)** rooms.

### 3. Guest Behavior & Financial Segmentation
* **Repeat Loyalty:** High-frequency repeat patrons booked up to 11 times (e.g., Whitney Peters: 11 bookings, Amy Silva: 10 bookings).
* **Segment Contribution:** Individual leisure travelers drove **68.5% of total revenue** (`₹3.13 Crores`), while Corporate accounts provided a stable `₹1.44 Crore` weekday baseline.
* **Average Length of Stay (ALOS):** Realized stay duration averaged **2.22 nights**, indicating strong weekend leisure and short transit stays.

### 4. Operational Friction Points & Revenue Leakage
* **Stay Fulfillment Breakdown:** 
  * `checked-out`: 2,117 stays (66.1%)
  * `no-show`: 542 stays (16.9%)
  * `cancelled`: 480 stays (15.0%)
  * `in-progress`: 61 stays (1.9%)
* **Attrition Loss:** Over **31.9% of scheduled stays failed to materialize** (1,022 cancellations and no-shows), causing unrecovered room inventory.
* **Cancellation Hotspots:** Metropolitan transit hubs experienced elevated cancellation numbers, led by **StayPoint Mumbai Residency (45 cancellations)** and **StayPoint Mumbai Grand (30 cancellations)**.

### 5. Staff & Asset Performance
* **Turnover Pressure:** Standard (1,440 stays) and Deluxe (1,018 stays) units hosted 76.8% of stays, requiring fast housekeeping room turnover.
* **Workforce Excellence:** Top ratings averaged 4.6–4.9, led by Front Desk staff (Connie Lawrence: 4.94) and Housekeeping staff (Shane Henderson: 4.83).
* **Service Ceiling:** Completed stays averaged **1.08 service requests**, with a verified upper operational boundary of 5 requests per visit.

---

## 💡 Strategic Recommendations
1. **Enforce Advance Deposits:** Require partial credit card pre-authorizations and non-refundable deposit terms to reduce the 31.9% cancellation and no-show loss.
2. **Reallocate Slow Inventory:** Convert underutilized Executive room blocks into high-turnover Deluxe/Standard inventory during peak periods.
3. **Incentivize Direct Bookings:** Offer complimentary breakfast or loyalty credits on website and mobile app bookings to sustain low customer acquisition costs.
4. **Dynamic Staff Rostering:** Align housekeeping and front-desk rosters with the 2.2-night stay cycle and peak check-in days.
5. **Corporate Retention:** Package flexible check-in times and high-speed Wi-Fi perks to secure repeat corporate weekday bookings.

---

## 🛠️ Technical Stack & SQL Capabilities
* **Database:** MySQL Server 8.0+ / MySQL Workbench
* **SQL Operations:**
  * Multi-table `INNER JOIN` and `LEFT JOIN`
  * Aggregation functions (`COUNT`, `SUM`, `AVG`, `ROUND`)
  * Grouping and filtering (`GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`)
  * Data formatting and staging (`STR_TO_DATE`)

---

## 🚀 Setup & Execution
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Bhuvaneshwari244/Innomatics_Research_labs_Internship_SQL_Project.git](https://github.com/Bhuvaneshwari244/Innomatics_Research_labs_Internship_SQL_Project.git)
   cd Innomatics_Research_labs_Internship_SQL_Project


## Linkedin Post : https://www.linkedin.com/posts/bhuvaneshwari-rebba-650800280_sql-mysql-dataanalysis-activity-7503664966319751168-ES57?utm_source=share&utm_medium=member_desktop&rcm=ACoAAER2Y5wBFQn-3KxbyzrMce3aWEi7zP3K_os
