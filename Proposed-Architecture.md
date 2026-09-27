# Proposed Architecture

## Status

Conceptual — under development.

## Design Objective

Develop an architecture that can explicitly represent reliability information within the robotic perception, estimation, monitoring, and behavior pipeline.

## Current Concept

```text
                 ┌──────────────────┐
                 │      Sensors     │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │    Perception    │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ State Estimator  │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Reliability      │
                 │ Assessment       │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Behavior Policy  │
                 └────────┬─────────┘
                          ↓
                 ┌──────────────────┐
                 │ Robot Behavior   │
                 └──────────────────┘