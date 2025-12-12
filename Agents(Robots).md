# Documentation: Agents.py

---

## Table of Contents
- [Robot](#robot)
  - [Constructor](#constructor)
  - [Main Methods](#main-methods)
- [Ground](#ground)
  - [Constructor](#constructor-1)
  - [Specific Methods](#specific-methods)
- [Aerial](#aerial)
  - [Constructor](#constructor-2)
  - [Specific Methods](#specific-methods-1)
- [BaseStation](#basestation)
  - [Constructor](#constructor-3)
  - [Specific Methods](#specific-methods-2)

---

## Robot

Base class representing a robot agent in the simulation.

### Constructor

```python
def __init__(
    self,
    env: Environment,
    robot_id: int,
    size: int,
    color: tuple,
    init_transform: tuple = (0, 0, 0),
    max_speed: tuple = (2, 2, 2),
    vision_range: int = 20,
    communication_range: int = 40,
    communication_period: int = 10,
    energy_amount: int = 1000,
    energy_cost_per_cell: int = 1,
    delta_replan: int = 20,
    write_logs: bool = False
)
```

**Parameters:**
- `env`: The environment the robot is in.
- `robot_id`: Unique identifier for the robot.
- `size`: Size of the robot.
- `color`: RGB color of the robot.
- `init_transform`: Initial position and orientation (x, y, rotation).
- `max_speed`: Maximum speed for movement (x, y, rotation).
- `vision_range`: Distance the robot can sense.
- `communication_range`: Range for communication with other robots.
- `communication_period`: Number of steps between communications.
- `energy_amount`: Initial energy units.
- `energy_cost_per_cell`: Energy cost per cell moved.
- `delta_replan`: Time between replanning.
- `write_logs`: If `True`, logs simulation stats.

### Main Methods

- **`update()`**: Updates the robot's state at each simulation step.
- **`render(screen)`**: Renders the robot on the screen.
- **`behave()`**: Defines the robot's behavior (to be overridden by subclasses).
- **`finish()`**: Marks the robot as done.
- **`translate(speed_x, speed_y)`**: Moves the robot based on speed.
- **`sense()`**: Updates the robot's local knowledge of the environment.
- **`get_neighbors_pixels(distance, stop_at_wall, self_inclusion)`**: Gets neighboring cells.
- **`belief_transfer()`**: Shares beliefs with other robots.
- **`recieve_belief(sender_belief_space)`**: Receives beliefs from another robot.
- **`move(vector_x, vector_y)`**: Moves the robot (to be overridden by subclasses).
- **`shape_competence(type, capability, importance, distance_treshold, dispersion)`**: Shapes the robot's competence.
- **`perform_target_action()`**: Performs an action on an artifact.
- **`behavior_diff_move_random()`**: Random movement behavior.
- **`behavior_stay()`**: Stays in place.
- **`nearest_frontier_search_behavior()`**: Searches for the nearest frontier.
- **`minpos_behavior()`**: Implements the MinPos algorithm.
- **`local_frontier_behavior()`**: Implements the Local Frontier algorithm.
- **`navigate_through_target_path()`**: Navigates through a target path.
- **`behavior_action_selection()`**: Selects an action based on utility.
- **`write_logs()`**: Writes logs for simulation stats.

---

## Ground

Subclass of `Robot` representing a ground robot.

### Constructor

```python
def __init__(
    self,
    env,
    robot_id,
    size=1,
    color=(0, 255, 0),
    init_transform=(0, 0, 0),
    max_speed=(1.0, 0.0, 1.5),
    vision_range=20,
    communication_range=40,
    communication_period=10,
    behavior_to_use="random",
    energy_amount=1000,
    energy_cost_per_cell=1,
    delta_replan=20,
    write_logs=False
)
```

**Parameters:**
- `behavior_to_use`: The behavior the robot will use.

### Specific Methods

- **`behave()`**: Implements the robot's behavior based on `behavior_to_use`.
- **`move(vector_x, vector_y)`**: Moves the ground robot.

---

## Aerial

Subclass of `Robot` representing an aerial robot.

### Constructor

```python
def __init__(
    self,
    env,
    robot_id,
    size=1,
    color=(255, 0, 0),
    init_transform=(0, 0, 0),
    max_speed=(1.0, 1.0, 1.5),
    vision_range=20,
    communication_range=40,
    communication_period=10,
    behavior_to_use="random",
    energy_amount=1000,
    energy_cost_per_cell=1,
    delta_replan=20,
    write_logs=False
)
```

**Parameters:**
- `behavior_to_use`: The behavior the robot will use.

### Specific Methods

- **`behave()`**: Implements the robot's behavior based on `behavior_to_use`.
- **`move(vector_x, vector_y)`**: Moves the aerial robot.

---

## BaseStation

Subclass of `Robot` representing a base station.

### Constructor

```python
def __init__(
    self,
    env,
    robot_id,
    size=1,
    color=(0, 0, 255),
    init_transform=(0, 0, 0),
    max_speed=(0.0, 0.0, 0.0),
    vision_range=20,
    communication_range=40,
    communication_period=1,
    behavior_to_use="stay",
    energy_amount=1000,
    energy_cost_per_cell=1,
    delta_replan=20,
    write_logs=False,
    return_priority=1
)
```

**Parameters:**
- `behavior_to_use`: The behavior the robot will use.
- `return_priority`: Priority for robots to return to the base station.

### Specific Methods

- **`behave()`**: Implements the base station's behavior.
- **`create_artifact()`**: Creates a base station artifact.

### BaseStationArtifact

Inner class representing the artifact associated with the base station.

#### Constructor

```python
def __init__(
    self,
    env,
    id,
    name,
    coordinates,
    associated_agent: Robot,
    size=1,
    color=(255, 0, 0)
)
```

**Parameters:**
- `associated_agent`: The robot associated with the artifact.

#### Methods

- **`check_importance(robot)`**: Checks the importance of the artifact for a robot.
- **`interact(competence)`**: Interacts with the artifact.
