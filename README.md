# Uber Ride-Hailing Analytics Dashboard

An interactive ride-hailing analytics dashboard analyzing **148,767 bookings** across booking status, trip distance tiers, revenue performance, payment methods, vehicle types, ratings, and cancellation drivers.

> **Data & File Notice:** Raw source datasets and working workbook/report files are excluded from this repository to keep the repository lightweight and protect underlying source files. This repository documents the analytical findings, KPIs, modeling/DAX workflow, and dashboard views through curated screenshots.

---

## Dashboard Views & Key Insights

### 1. Landing Page (`Home`)
A clean entry screen featuring navigation buttons into **Executive Overview**, **Financial**, and **Operations & Quality**[cite: 8].

![Landing Page](images/uber_landing_page.png)

### 2. Executive Overview
High-level operational and commercial summary tracking **148,767 Total Bookings**, **$51,549,851.00 Total Revenue**, **38.19% Cancellation Rate**, **4.40 Avg Customer Rating**, and **4.23 Avg Driver Rating**, alongside **Overall Booking Status** breakdown and **Trip Volume By Distance** (`Long > 15 km`, `Medium < 5 km`, `Short < 5 km`, and `Unfulfilled`)[cite: 6].

![Executive Overview](images/uber_executive_overview.png)

### 3. Financial Performance
Revenue and pricing analytics highlighting **$246.56 Average Fare / Ticket Size**, **$19.59 AVG Revenue per KM**, and **$14M Lost Revenue Estimation**, paired with **Monthly Revenue Trend**, **Fare per KM by Vehicle** (`Auto`, `Bike`, `eBike`, `Go Mini`, `Go Sedan`, `Premier Sedan`, `Uber XL`), **Payment Method Distribution**, and **Revenue by Day of Week**[cite: 7].

![Financial](images/uber_financial.png)

### 4. Operations & Quality
Service quality and cancellation diagnostics tracking **24.63 AVG Trip Distance**, **8,997 Total of Incomplete Rides**, **7.06 Customer Cancellation Rate**, and **18.10% Driver Cancellation Rate**, alongside **AVG Rating by Vehicle Type** and top **Customer Cancellations** reasons (`Wrong Address`, `Change of plans`, `Driver is not moving towards pickup location`, `Driver asked to cancel`, `AC is not working`)[cite: 9].

![Operations & Quality](images/uber_operations_quality.png)

---

## Interactive Filters & Capabilities
- **Multi-Dimensional Filtering:** Filter across **Days of the Week**, **Vehicle Types** (`Auto`, `Bike`, `eBike`, `Go Mini`, `Go Sedan`, `Premier Sedan`, etc.), and **Distance / Fulfilment Categories** with quick navigation back to `Home`.
- **Data Cleaning, Modeling & DAX:** Prepared and structured the ride-hailing dataset, modeled relationships, and built DAX measures for booking counts, cancellation rates, revenue per KM, average ticket size, lost revenue estimation, and average ratings.

---

## Tools & Stack
- **Data Cleaning, Modeling & DAX** (ETL, Relational Modeling, Calculated Measures)
- **Interactive Dashboarding & Visual Design**
- **Git & GitHub** (Version Control & Project Documentation)
