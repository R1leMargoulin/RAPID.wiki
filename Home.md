# RAPID Simulation Framework Wiki

Welcome to the **RAPID Simulation Framework Wiki**!
This framework is designed to prototype and simulate the behavior of robot agents in various environments.
Below is a brief overview of the core components and their roles in the simulation.

---

## Table of Contents
- [Overview](#overview)
- [Core Components](#core-components)
  - [Environment](#environment)
  - [Agents](#agents)
  - [Artifacts](#artifacts)
- [Examples](#examples)

---

## Overview

RAPID is a Python-based simulation framework for prototyping robot behaviors in customizable environments.
It includes modules for defining environments, robot agents, artifacts, and utility functions for pathfinding, clustering, and more.

---

## Core Components

### [Environment](Environments)
The `Environment` module defines the simulation environment where robot agents operate.
It supports different types of environments (e.g., exploration, target-point, mine-clearing) and handles rendering, agent interactions, and communication modes.

**Key Features:**
- Customizable grid-based environments.
- Support for rendering and visualization.
- Communication modes: "blackboard" (centralized) and "limited" (decentralized).
- Environment types: `TargetPointEnvironment`, `ExplorationEnvironment`, `MineClearingEnvironment`, and `WasteCleaningEnvironment`.

📄 **[View Environment Documentation](Environments)**

---

### [Agents](Agents)
The `Agents` module defines the robot agents that operate within the environment.
It includes base classes for robots and specialized subclasses for ground, aerial, and base station robots.

**Key Features:**
- Base `Robot` class with core functionalities like sensing, movement, and communication.
- Specialized robot types: `Ground`, `Aerial`, and `BaseStation`.
- Behavior strategies: random movement, frontier exploration, MinPos algorithm, and action selection.
- Support for energy management and logging.

📄 **[View Agents Documentation](Agents(Robots))**

---

### [Artifacts](Artifacts)
The `Artifacts` module defines objects that robot agents can interact with in the environment.
Artifacts can represent targets, mines, waste, or other objects of interest.

**Key Features:**
- Base `Artifact` class for defining interactive objects.
- Customizable artifact types and behaviors.
- Support for artifact importance and interaction logic.

📄 **[View Artifacts Documentation](Artifacts)**

---

## Examples

3. **Run a 1 robot Simulation:**
   Create a Python script to initialize your environment, add agent, and run the simulation:
   ```python
   from Environment import Environment
   from Agents import Ground

   # Initialize the environment
   env = Environment(render=True, width=100, height=100)

   # Add a ground robot
   robot = Ground(env, robot_id=1, init_transform=(10, 10, 0), behavior_to_use="random")
   env.add_agent(robot)

   # Run the simulation
   env.run()
   ```
4. **Run a multi robot Simulation:**
Create a Python script to initialize your environment, add agents, and run the simulation:
   ```python
   from Environment import Environment
   from Agents import Ground
   import random

   NB_GROUND_AGENTS = 3 #nb of agents

   # Initialize the environment
   env = Environment(render=True, width=100, height=100)

   # Add a ground robot
   for i in range(NB_GROUND_AGENTS):
        #random init position
        init_pos = (random.randrange(0,env.width), random.randrange(0,env.height), random.uniform(0, 2*3.14)) 



        env.add_agent(Agents.Ground(
                                    env, 
                                    robot_id=len(env.agents)+1, 
                                    init_transform=init_pos,
                                    behavior_to_use="minpos",
                                ))

   # Run the simulation
   env.run()
   ```
