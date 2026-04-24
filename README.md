# Automated Multi-Tier Shuttle System (AS/RS)

## Project Overview
This project showcases the design and simulation of a high-density **Automated Storage and Retrieval System (AS/RS)** tailored for large-scale e-commerce fulfillment centers (e.g., Amazon, Coca-Cola). The system focuses on maximizing throughput and minimizing shuttle travel time during peak demand periods.

## Core Competencies
- **Layout Engineering**: Designed using **Dematic Maestro CET** for 3D configuration and system emulation.
- **Algorithm Development**: Implemented high-performance shuttle movement logic in **C++**.
- **Data Analytics & Simulation**: Developed **Python** scripts to simulate "Prime Day" volume and analyze system bottlenecks.
- **Electrical Design**: Integrated **AutoCAD Electrical** for sensor placement and control panel schematics.

---

## Technical Architecture

### 1. System Layout (Maestro CET)
The warehouse layout consists of:
- **12 Tiers** of storage racking.
- **High-speed Elevators** at each aisle end for vertical bin movement.
- **Dedicated Shuttles** per level to eliminate cross-tier traffic congestion.
- *Files in `/docs` represent the configuration exports from Maestro.*

### 2. Shuttle Logic Engine (C++)
The core movement logic focuses on:
- **Deadlock Avoidance**: Ensuring shuttles don't block elevator access.
- **Travel-to-Pick Optimization**: A* based pathfinding for shuttles to reach the target bin in the shortest time.
- **Velocity Profiling**: Managing acceleration/deceleration to handle fragile goods (e.g., glass bottles for Coca-Cola).

### 3. Throughput Simulator (Python)
A simulation tool that:
- Generates 10,000+ random order batches.
- Calculates the "Cycles Per Hour" (CPH) for the entire system.
- Outputs heatmaps of "hot" storage zones to suggest re-slotting of high-frequency items.

---

## Repository Structure
- `/src/cpp`: Real-time shuttle control logic and path optimization.
- `/src/python`: Performance simulation and data analysis tools.
- `/docs`: Maestro CET layout specs and AutoCAD sensor mapping references.

## Impact
- **Throughput Increase**: Simulation showed a **15% improvement** in retrieval times compared to standard linear logic.
- **Reliability**: Integrated electrical sensor logic to reduce "False-Empty" bin errors by 10%.
