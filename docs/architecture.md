# NIRGAMA – System Architecture

**Tagline:** Every Second Matters. Every Exit Counts.

## 1. Project Overview

NIRGAMA is an intelligent 3D digital twin designed for fire evacuation planning, crowd simulation, dynamic route evaluation, and emergency scenario analysis.

The initial demonstration environment is a multi-floor shopping mall.

## 2. System Objectives

- Represent a multi-floor building in a 3D environment.
- Allow users to configure a fire-start location.
- Model evacuation routes and building connectivity.
- Simulate crowd movement during evacuation.
- Identify congestion points and bottlenecks.
- Evaluate alternative routes when exits or staircases become unavailable.
- Compare different emergency scenarios.
- Display estimated evacuation results through an analytics dashboard.

## 3. Main System Components

### 3.1 User Interface
Allows users to interact with the digital twin, configure scenarios, and view simulation results.

### 3.2 Scenario Configuration
Accepts inputs such as fire location, blocked exits, building conditions, and simulation parameters.

### 3.3 3D Building Digital Twin
Provides a virtual representation of the multi-floor shopping mall, including rooms, corridors, stairs, and exits.

### 3.4 Building Connectivity Model
Represents the connections between different building areas and identifies accessible or unavailable paths.

### 3.5 Evacuation Routing Engine
Evaluates possible evacuation routes and supports rerouting when selected paths become unavailable.

### 3.6 Crowd Simulation Engine
Models crowd movement through the building during an evacuation scenario.

### 3.7 Congestion Analysis
Identifies potential bottlenecks and crowded areas along evacuation routes.

### 3.8 What-If Scenario Manager
Supports comparisons between different emergency conditions, such as alternative fire locations or blocked exits.

### 3.9 Results and Analytics Dashboard
Presents estimated evacuation time, route information, congestion indicators, and scenario comparisons.

## 4. Conceptual Architecture Diagram

```mermaid
flowchart TD
    A["User Interface"] --> B["Scenario Configuration"]
    B --> C["3D Building Digital Twin"]
    C --> D["Building Connectivity Model"]
    D --> E["Evacuation Routing Engine"]
    E --> F["Crowd Simulation Engine"]
    F --> G["Congestion Analysis"]
    G --> H["What-If Scenario Manager"]
    H --> I["Results and Analytics Dashboard"]
```

## 5. General Workflow

1. The user opens the NIRGAMA application.
2. The user selects or configures an emergency scenario.
3. The system represents the selected conditions in the 3D building.
4. The building connectivity model evaluates accessible paths.
5. The routing engine evaluates evacuation routes.
6. The crowd simulation models evacuation movement.
7. The system identifies possible congestion points.
8. The user reviews estimated results and compares scenarios.

## 6. Initial Demonstration Environment

The first demonstration is planned around a multi-floor shopping mall. It will be used to explore fire scenarios, evacuation movement, blocked exits, alternative routes, and congestion analysis.

## 7. Implementation Status

This document describes the proposed conceptual architecture. Components and capabilities will be updated as the actual implementation is developed and tested.

NIRGAMA is intended as a simulation and decision-support prototype, not a certified life-safety or emergency control system.