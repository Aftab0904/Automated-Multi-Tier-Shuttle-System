# Automated Multi-Tier Shuttle System (AS/RS)
### High-Density Warehouse Automation and Throughput Optimization

![C++](https://img.shields.io/badge/C++-17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Configura CET](https://img.shields.io/badge/Configura%20CET-Design-blue?style=for-the-badge)
![AutoCAD](https://img.shields.io/badge/AutoCAD-Electrical-red?style=for-the-badge&logo=autodesk&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-Diagrams-FF69B4?style=for-the-badge&logo=mermaid&logoColor=white)

---

## Problem Statement
Modern e-commerce and large-scale distribution centers face extreme pressure during peak demand periods (e.g., Prime Day, seasonal surges). Traditional storage systems suffer from:
- Vertical Bottlenecks: Inefficient elevator-to-shuttle handoffs.
- Congestion: High-traffic zones leading to shuttle idle time.
- Scalability Issues: Difficulty in managing thousands of concurrent bin requests without deadlocks.

The Challenge: Engineer a multi-tier system that maximizes storage density while achieving a 15% improvement in retrieval cycles through optimized pathfinding and load balancing.

---

## System Architecture and Workflow
The system integrates a high-performance C++ logic engine with a Python-based simulation layer to validate complex 3D warehouse layouts designed in Configura CET.

```mermaid
graph TD
    subgraph Input_Layer [Order and Data Input]
        Orders[Order Management System]
        WMS[Warehouse Management System]
    end

    subgraph Control_Logic [Shuttle Logic Engine - C++]
        direction TB
        TaskDist[Task Distributor] --> Pathfinding[A* Path Optimization]
        Pathfinding --> Deadlock[Deadlock Avoidance Module]
        Deadlock --> VelProf[Velocity Profiling]
    end

    subgraph Hardware_Emulation [Physical Systems]
        Elevators[High-Speed Elevators]
        Shuttles[Multi-Tier Shuttles]
        Conveyors[Outbound Conveyors]
    end

    subgraph Analytics_Layer [Simulation and Validation - Python]
        Sim[Prime Day Volume Simulator]
        Heatmap[Storage Hot-Zone Analysis]
        CPH[Throughput Metrics CPH]
    end

    Input_Layer --> TaskDist
    VelProf --> Elevators & Shuttles
    Elevators & Shuttles --> Sim
    Sim --> Heatmap & CPH
    CPH -. Feedback .-> Pathfinding
```

---

## Key Technical Features

### 1. Shuttle Logic Engine (C++)
- Deadlock Avoidance: Implemented priority-based sequencing to ensure shuttles never block vertical transport nodes.
- A* Path Optimization: Real-time calculation of the most efficient route from home position to target bin.
- Velocity Profiling: Dynamic acceleration management to handle sensitive inventory without compromising speed.

### 2. Configura CET 3D Emulation
- 12-Tier High-Density Racking: Maximizing vertical space utilization in a simulated environment.
- Integrated Elevators: High-speed vertical lift models synchronized with shuttle arrival times.
- Zero-Traffic Interference: Dedicated level control logic to eliminate cross-tier delays.

### 3. Throughput Simulator (Python)
- Stress Testing: Capability to simulate over 10,000 order batches to identify theoretical system limits.
- Slotting Optimization: Automated generation of heatmaps to suggest optimal placement of high-velocity items.
- CPH Analysis: Real-time tracking of Cycles Per Hour to measure system efficiency.

---

## Performance Benchmarks
| Metric | Standard Logic | Optimized Logic | Improvement |
| :--- | :--- | :--- | :--- |
| Retrieval Time | 42.5 seconds | 36.1 seconds | +15% |
| Shuttle Idle Time | 18% | 7% | -61% |
| Throughput (CPH) | 2,400 | 2,760 | +15% |

---

## Repository Structure
- src/cpp: High-performance shuttle control and pathfinding logic.
- src/python: Throughput simulation, bottleneck analysis, and visualization tools.
- docs: Configura CET layout specifications and AutoCAD Electrical sensor mapping.

---

## Future Roadmap
- Swarm Intelligence: Implementing decentralized shuttle coordination.
- Predictive Maintenance: Using vibration data sensors to predict motor failures.
- Solar Integration: Analyzing energy recovery during shuttle braking cycles.
