# Documentation: Environment.py

---

## Table of Contents
- [Environment](#environment)
  - [Constructor](#constructor)
  - [Main Methods](#main-methods)
- [TargetPointEnvironment](#targetpointenvironment)
  - [Constructor](#constructor-1)
  - [Specific Methods](#specific-methods)
- [ExplorationEnvironment](#explorationenvironment)
  - [Constructor](#constructor-2)
  - [Specific Methods](#specific-methods-1)
- [MineClearingEnvironment](#mineclearingenvironment)
  - [Constructor](#constructor-3)
  - [Specific Methods](#specific-methods-2)
- [WasteCleaningEnvironment](#wastecleaningenvironment)
  - [Constructor](#constructor-4)
  - [Specific Methods](#specific-methods-3)

---

## Environment

Base class representing the simulation environment for robot agents.

### Constructor

```python
def __init__(
    self,
    render=True,
    width=100,
    height=100,
    background_color=(200, 200, 200),
    caption="RAPID",
    env_image=None,
    full_knowledge=True,
    limit_of_steps=None,
    scaling_factor=1,
    communication_mode="blackboard",
    communication_reliability=1,
    save_img_steps=None
)
```

**Parameters:**
- `render`: If `True`, displays the environment.
- `width`, `height`: Dimensions of the environment.
- `background_color`: Background color (RGB).
- `caption`: Window title.
- `env_image`: PIL image to initialize the environment (overrides `width` and `height`).
- `full_knowledge`: If `True`, agents have full knowledge of the environment.
- `limit_of_steps`: Maximum number of simulation steps.
- `scaling_factor`: Display scaling factor.
- `communication_mode`: Communication mode (`"blackboard"` or `"limited"`).
- `communication_reliability`: Communication reliability (0 to 1).
- `save_img_steps`: Path to save simulation images.

### Main Methods

- **`run()`**: Starts the simulation.
- **`update()`**: Updates the environment and agents' state.
- **`add_agent(agent)`**: Adds an agent to the environment.
- **`create_env_from_image(img)`**: Creates the environment from a PIL image.
- **`create_cell(coord_x, coord_y, type, group_name, color, visibility=1)`**: Creates a cell in the environment.
- **`goal_condition()`**: Returns `True` if the goal condition is met.
- **`end_condition()`**: Returns `True` if the simulation should stop.
- **`limited_communication_update()`**: Updates communication links in `"limited"` mode.

---

## TargetPointEnvironment

Environment where agents must reach a target point.

### Constructor

```python
def __init__(
    self,
    render=True,
    width=100,
    height=100,
    background_color=(200, 200, 200),
    caption="simulation_target_point",
    env_image=None,
    limit_of_steps=None,
    scaling_factor=1,
    communication_mode="blackboard",
    target_point=None,
    amount_of_agents_goal=1,
    save_img_steps=None
)
```

**Additional Parameters:**
- `target_point`: Coordinates of the target point.
- `amount_of_agents_goal`: Number of agents required to reach the target to complete the simulation.

### Specific Methods

- **`update()`**: Updates the display of the target point.
- **`init_target_point(x, y)`**: Initializes the target point.
- **`goal_condition()`**: Returns `True` if the required number of agents have reached the target point.

---

## ExplorationEnvironment

Environment where agents must explore a given proportion of the space.

### Constructor

```python
def __init__(
    self,
    render=True,
    width=100,
    height=100,
    background_color=(200, 200, 200),
    caption="simulation",
    env_image=None,
    full_knowledge=False,
    limit_of_steps=None,
    scaling_factor=1,
    communication_mode="blackboard",
    communication_reliability=1,
    exploration_proportion_goal=0.995,
    end_at_full_exploation=True,
    save_img_steps=None
)
```

**Additional Parameters:**
- `exploration_proportion_goal`: Proportion of the environment to explore to meet the goal.
- `end_at_full_exploation`: If `True`, the simulation stops as soon as the exploration goal is reached.

### Specific Methods

- **`run()`**: Starts the simulation after removing fog around agents.
- **`update()`**: Updates the environment state and draws fog.
- **`draw_fog()`**: Draws fog on unexplored areas.
- **`goal_condition()`**: Returns `True` if the exploration proportion is reached.
- **`mark_explored_cells(cells)`**: Marks cells as explored.

---

## MineClearingEnvironment

Environment where agents must clear mines.

### Constructor

```python
def __init__(
    self,
    render=True,
    width=100,
    height=100,
    background_color=(200, 200, 200),
    caption="simulation",
    env_image=None,
    full_knowledge=False,
    limit_of_steps=None,
    scaling_factor=1,
    communication_mode="blackboard",
    communication_reliability=1,
    end_at_full_clear=True,
    fog=True,
    save_img_steps=None
)
```

**Additional Parameters:**
- `end_at_full_clear`: If `True`, the simulation stops as soon as all mines are cleared.

### Specific Methods

- **`add_mine(coords)`**: Adds a mine to the environment.
- **`add_agent(agent)`**: Adds an agent with default mine-clearing competence.
- **`goal_condition()`**: Returns `True` if all mines are cleared.

---

## WasteCleaningEnvironment

Environment where agents must clean waste.

### Constructor

```python
def __init__(
    self,
    render=True,
    width=100,
    height=100,
    background_color=(200, 200, 200),
    caption="simulation",
    env_image=None,
    full_knowledge=False,
    limit_of_steps=None,
    scaling_factor=1,
    communication_mode="blackboard",
    communication_reliability=1,
    end_at_full_clear=True,
    fog=True,
    save_img_steps=None
)
```

**Additional Parameters:**
- `end_at_full_clear`: If `True`, the simulation stops as soon as all waste is cleaned.

### Specific Methods

- **`add_waste(coords)`**: Adds waste to the environment.
- **`add_agent(agent)`**: Adds an agent with default waste-cleaning competence.
- **`goal_condition()`**: Returns `True` if all waste is cleaned.
