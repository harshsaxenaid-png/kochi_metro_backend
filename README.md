# 🚇 Metro Maintenance & Scheduling System

A hybrid system that combines **rule-based safety logic, machine learning, and constraint optimization** to prioritize metro trains for maintenance and generate **feasible, real-world schedules**.

---

# 🎯 Problem

Metro operations require two key decisions:

1. **Which trains need maintenance first?**
2. **How to assign trips without violating constraints?**

This system solves both together — ensuring decisions are **safe, data-driven, and executable**.

---

# 🧠 System Flow

```text
Excel Data → Priority Engine → Ranked Trains → Scheduling Engine → Final Schedule
```

---

# 🔴 1. Priority Engine (Safety + ML + Distance)

### 🛑 Step 1: Safety Override (Hard Rules)

If any of the following:

* Fitness invalid
* Critical severity + high critical jobs
* Near expiry

👉 Train is **automatically assigned highest priority**

> Safety is never left to ML.

---

### 🤖 Step 2: ML-Based Urgency Scoring

A proxy target (pseudo-label) is created:

```text
urgency =
0.35×critical_jobs +
0.25×breakdowns +
0.15×inverse(expiry) +
0.15×cleaning_delay +
0.10×km_run
```

Models used:

* Linear / Ridge / Lasso
* Random Forest / Gradient Boosting
* XGBoost / LightGBM

Model selection based on:

* R², Spearman, Pearson

👉 ML learns **relative urgency patterns** from operational data.

---

### 🚇 Step 3: Distance-Based Adjustment (**Key Insight**)

```text
final_score = urgency_score − 0.1 × distance_from_hub
```

👉 Trains closer to maintenance hubs are preferred
👉 Ensures decisions are **operationally feasible**, not just optimal on paper

> Distance is a secondary factor — it refines, not overrides urgency.

---

### 🔴 Step 4: Safety Boost

All safety-critical trains are pushed above others:

```text
priority_score = max_score + 1
```

---

### 🔢 Output

* Final priority ranking (Rank 1 = highest urgency)
* Multi-sheet Excel handled via weighted aggregation

---

# ⚙️ 2. Scheduling Engine (Constraint Optimization)

### 🎯 Goal

Assign trips to trains while satisfying real-world constraints.

---

## 🔹 Constraints Modeled

* 🚫 No overlapping trips
* 🔁 Route continuity (time + travel feasibility)
* 🔧 Maintenance trains end at hub stations
* 📦 Every trip assigned exactly once
* ⚖️ Load balancing across trains

---

## 🔹 Objective

```text
Minimize maximum trips assigned to any train
```

👉 Ensures balanced workload and efficient utilization

---

## 🔹 Solver

* Google OR-Tools (CP-SAT)

---

## 🔹 Key Behavior

* Uses priority output to identify **worst-ranked trains**
* Selects them for maintenance based on available slots
* Generates a **valid schedule under constraints**

---

# 🔗 3. Integration (Core Strength)

```text
Priority Engine → decides WHAT is urgent
Scheduler → decides HOW to execute it
```

* High-risk trains identified using safety + ML + distance
* Scheduler ensures these decisions are **feasible in real operations**

👉 This creates a **decision + execution system**, not just a model

---

# 📡 4. Core API Endpoints

### Priority

* `POST /api/priority/analyze` → run priority analysis
* `GET /api/priority/current` → fetch latest priorities

### Scheduling

* `POST /api/schedule/generate` → generate schedule
* `GET /api/schedule/current` → fetch schedule

### Trains

* `GET /api/trains` → list all trains with status
* `GET /api/trains/{train_id}` → detailed train info
* `GET /api/trains/running` → running trains at a given time

### Maintenance

* `GET /api/maintenance/hub` → hub-level maintenance status
* `GET /api/maintenance/recommendations` → suggested maintenance order

---

# 🏗️ 5. Architecture

```text
Client / API Calls
        ↓
Flask API Layer (app.py)
        ↓
Core Engines:
   - Priority Engine (ML + Rules)
   - Scheduling Engine (OR-Tools)
        ↓
Data Layer:
   - Excel (input)
   - JSON (outputs)
```

---

# 🔄 6. Execution Flow

1. Load Excel data
2. Run priority analysis
3. Rank trains (safety + ML + distance)
4. Select worst-ranked trains for maintenance
5. Generate schedule under constraints
6. Validate and return results via API

---

# 🚀 Tech Stack

* Python, Flask
* Pandas, NumPy
* Scikit-learn
* XGBoost / LightGBM
* Google OR-Tools

---

# ⚠️ Limitations

* Uses pseudo-labeling (no real maintenance ground truth)
* Does not model stochastic delays or unexpected failures

---

# 💡 One-Line Summary

> Hybrid system combining safety rules, ML-based prioritization, and constraint optimization to generate practical metro maintenance schedules.

