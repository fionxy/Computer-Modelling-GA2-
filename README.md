# Computer-Modelling-GA2-
# 🛒 Grocery Store Operations Simulation - Phase 2 (Optimization)

## 📌 Project Overview
This repository contains Phase 2 (Group Assignment 2) of our grocery store simulation, built using **Rockwell Arena**. This phase features a refined, highly accurate version of our baseline model and includes data-driven "What-If" scenario testing to resolve operational bottlenecks.

## ⚙️ The Refined Model (GA2)
Building upon our initial model, the GA2 version includes precise time-unit corrections, advanced entity tracking (separating data for Meat buyers vs. Veggie buyers), and fixed routing loops. 

**Baseline Performance (Pre-Optimization):**
* **Average Time in System:** ~43 minutes per customer.
* **System Throughput:** ~1,255 customers served over 3 days.
* **The Bottleneck:** The Checkout Cashier reached **92% utilization**, causing queue accumulation and pushing average wait times to nearly 30 minutes.

## 🧪 "What-If" Scenario Analysis
To solve the checkout bottleneck and maximize revenue, we modeled and compared two operational interventions:
1.  **Scenario A (Increased Staffing):** Added a second cashier to the schedule to alleviate the checkout queue and reduce customer wait times.
2.  **Scenario B (Increased Capacity):** Raised the maximum store capacity gatekeeper from 12 to 20 customers to observe the impact on internal aisle congestion and total throughput.

## 📁 Repository Contents
* `A251 GA2 Group 10 SET A final- Modelling.doe` - The refined Arena simulation model file containing the updated logic.
* `A251 GA2 Group 10 SET A - Modelling.3.txt` - The final statistical output report detailing tally variables and resource utilization.
