# Rollout-Based Charging Strategy for Electric Trucks

This project develops an optimal charging strategy for electric freight trucks, addressing the challenges of long-haul transport, battery range anxiety, and mandatory Hours-of-Service (HoS) regulations.

## 🚀 Project Overview
The core of this work is an optimization framework designed to minimize the total travel and charging time while ensuring:
* **Mission Completion:** Respecting strict delivery deadlines.
* **Range Security:** Maintaining battery levels within safe operating limits (50-100%).
* **Regulatory Compliance:** Adhering to HoS constraints (mandatory rest periods for drivers).

## 🧠 Methodology & Control Logic
The project implements and compares different control policies:
* **Exact Solution:** A benchmark solution based on dynamic programming principles.
* **Rollout Strategies:** An approximate dynamic programming approach used to reduce computational costs while maintaining near-optimal performance.
* **Heuristic Policies:** Comparison between **Greedy** and **Relaxed** policies to evaluate optimality gaps.

## 📊 Key Results
* The **Relaxed-policy rollout** consistently achieves lower optimality gaps compared to simple greedy approaches.
* The strategy scales effectively with the number of available charging stations, demonstrating real-time applicability for logistics.

## 🛠 Tools Used
* **MATLAB:** Core development of the optimization algorithms and simulation environment.
* **Dynamic Programming & Rollout Algorithms.**

## 📄 Repository Contents
* `presentazione_ICO.pdf`: Detailed project slides covering the mathematical formulation and simulation results.
* `project_work`: Source code for the simulations (Route modeling, Battery constraints, and Rollout implementation).

---
*Developed for the "Identification and Optimal Control" course at the University of Naples Federico II.*
