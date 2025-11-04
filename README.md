# Big Data Job Scheduling using PPO in Cloud Data Centers

This repository provides a **Deep Reinforcement Learning (DRL)** based job scheduling simulation framework for **cloud data centers**, implemented in Python.  
It leverages the **Proximal Policy Optimization (PPO)** algorithm to minimize job **makespan** and **slowdown** while optimizing **energy and cost efficiency**.

---

## 🧠 Overview

The project models the data center job scheduling problem using the **Bin-Packing** framework.  
It provides a flexible simulation environment to evaluate **machine learning** and **deep learning** based resource management strategies in heterogeneous cloud clusters.

---

## 🏗️ Framework Structure

The project is organized into two main packages:

### **1. Core Package**
Implements the base components of the data center simulation:
- **Config**: Classes defining resource requirements (`TaskInstanceConfig`, `TaskConfig`, `JobConfig`).
- **Job**: Models `TaskInstance`, `Task`, and `Job` hierarchies.
- **Machine**: Represents a physical or virtual compute node.
- **Cluster**: Maintains a collection of machines.
- **Algorithm**: Defines the scheduling algorithm interface (for custom extensions).
- **Scheduler**: Implements the Strategy Pattern to support pluggable algorithms.
- **Broker**: Submits jobs to the cluster.
- **Monitor**: Records and tracks simulation state.
- **Simulation**: Combines cluster, jobs, and scheduler for end-to-end execution.

### **2. Playground Package**
Provides an experimental setup for testing and comparing algorithms:
- **DAG**: Simulations with inter-task dependencies.
- **Non-DAG**: Simulations without dependencies (includes DeepJS PPO-based algorithm).
- Contains both **heuristic** and **deep learning-based** scheduling strategies.

---

## ⚙️ Simulation Details

- **Simulation Engine:** [SimPy](https://simpy.readthedocs.io)  
- **Machine Learning Framework:** TensorFlow 1.12 (PPO model)  
- **Language:** Python 3.6+

Task instances, scheduler, broker, and monitor are implemented as **SimPy processes**, enabling continuous and efficient simulation.  
The framework uses **lazy state evaluation** for efficient state tracking.

---

## 📦 Requirements

| Dependency | Version |
|-------------|----------|
| Python | ≥ 3.6 |
| SimPy | 3.0.11 |
| TensorFlow | 1.12.0 |
| NumPy | 1.15.3 |
| Pandas | 0.23.4 |

Install dependencies:
```bash
pip install -r requirements.txt
