# Optimal Production Schedule for Die Casting Operations

Supply Chain Engineering course project, Northeastern University. An optimization model
(regular time, overtime and machine-assignment decisions, including binary variables)
that schedules production on a five-machine die casting line at a case-study automotive parts maker
(Falcon Die Casting, Ohio).

**Group 9:** Aditya Aravind, Aditya Singh, Nikhil Variar, Shreyas Srikanth, Vipul Suresh.

## Problem

Meet 12 weeks of projected demand for 5 parts on 5 die casting machines while minimizing
overtime cost and balancing machine utilization.

**Inputs:** weekly demand per part, production rates per machine (units/hour), yields (55–75%),
setup times (8–24 hours), 120 regular hours and up to 48 overtime hours per machine per week.

## Model

- **Objective:** minimize regular hours + 1.5 × overtime hours across all machine–part pairs.
- **Demand:** production rate × yield × (regular + overtime hours) meets each part's demand.
- **Capacity:** regular hours plus setup time ≤ 120 per machine; overtime ≤ 48 per machine.
- **Solver:** Excel Solver (GRG Nonlinear).

## Result

For week 1, meeting demand with zero inventory needed overtime on every machine,
at about $783 per unit. Next steps: add inventory holding as a decision variable,
plan weekend maintenance, and test adding vendors or machines.

## Files

- [`Supply chain project.pdf`](Supply%20chain%20project.pdf): the report (7 pages)
