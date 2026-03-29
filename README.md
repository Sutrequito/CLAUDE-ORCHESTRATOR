# CLAUDE-ORCHESTRATOR
Here’s a clean, professional **README.md** in English based on what you described—structured, sharp, and aligned with how serious dev tools present themselves:

---

# Dynamic Multi-Agent Orchestrator for Claude Code

A self-adaptive orchestration layer that analyzes your task, understands your codebase, and generates specialized agents on the fly to solve it — efficiently, safely, and autonomously.

No frameworks. No configuration. Just native Claude Code.

---

## Overview

This project introduces a dynamic multi-agent system that plans, executes, and learns from development tasks without requiring predefined workflows.

Instead of static pipelines, it **creates purpose-built agents at runtime**, each with:

* A custom prompt tailored to the task
* Clear, non-overlapping file ownership
* Project conventions and context injected automatically

The system decides how to approach each task — whether to decompose it into agents or solve it directly — optimizing for speed and reliability.

---

## Key Features

### 🧠 Intelligent Task Analysis

* Understands the task and explores the codebase before acting
* Determines whether orchestration is needed or if a direct solution is better

### 🤖 Dynamic Agent Generation

* Spawns specialized agents on demand
* Each agent operates with:

  * A focused objective
  * Custom instructions
  * Exclusive file ownership (no overlap, no conflicts)

### ⚡ Parallel & Sequential Execution

* Runs agents in **parallel** when tasks are independent
* Falls back to **sequential execution** when dependencies exist

### 🔗 Direct Agent Communication

* Agents communicate with each other directly
* No bottleneck through a central coordinator during execution

### 📚 Persistent Learning System

* Stores execution history across runs
* Tracks:

  * What worked
  * What failed
  * Why it failed
* Extracts lessons and applies them to future planning

### 🔁 Failure Recovery

* Retries failed agents with error context included
* If retries fail:

  * The orchestrator takes over and resolves the task itself

### ✅ Safe Code Guarantees

* Never commits code that does not compile
* Ensures output integrity before completion

### 🧹 Automatic Cleanup

* Removes all temporary agents after execution
* Updates memory with new learnings

---

## How It Works

1. **Task Intake**

   * Receives a high-level task description

2. **Codebase Analysis**

   * Scans the repository
   * Identifies relevant files and patterns

3. **Planning**

   * Decides:

     * Direct execution vs. multi-agent orchestration
     * Task decomposition strategy
     * Dependency graph

4. **Agent Generation**

   * Creates agents dynamically
   * Assigns:

     * Prompts
     * File ownership
     * Responsibilities

5. **Execution**

   * Runs agents:

     * In parallel (if independent)
     * Sequentially (if dependent)

6. **Coordination**

   * Agents exchange information directly as needed

7. **Validation**

   * Ensures the solution compiles and meets requirements

8. **Learning Update**

   * Stores outcomes and extracts reusable insights

9. **Cleanup**

   * Deletes temporary agents
   * Leaves only the final result and updated memory

---

## Design Principles

* **Zero Configuration** — Works out of the box
* **Autonomy First** — Minimal human intervention required
* **Deterministic Safety** — No broken commits
* **Scalable Intelligence** — Improves with every run
* **Separation of Concerns** — Strict file ownership per agent

---

## When to Use

This system is ideal for:

* Complex feature development
* Large-scale refactoring
* Multi-file changes with dependencies
* Iterative problem-solving workflows
* Projects where learning from past executions adds value

---

## Limitations

* Performance depends on task decomposition quality
* Learning system effectiveness grows over time (cold start is simpler)
* Highly ambiguous tasks may require multiple iterations

---

## Philosophy

> Instead of designing workflows, design systems that create workflows.

This orchestrator doesn’t follow predefined rules — it **builds the right structure for each problem**, learns from experience, and continuously improves its own decision-making process.

---

If you want, I can also:

* Make it more **startup/pitch style**
* Add **diagrams (architecture / flow)**
* Or tailor it for **GitHub virality (short + punchy)**
