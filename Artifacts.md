# Documentation: Artifacts.py

---

## Table of Contents
- [Artifact](#artifact)
  - [Constructor](#constructor)
  - [Main Methods](#main-methods)

---

## Artifact

Base class representing an artifact in the simulation environment.
Artifacts can be detected and interacted with by robots.

### Constructor

```python
def __init__(
    self,
    env,
    id: int,
    name: str,
    type: str,
    coordinates: tuple,
    size: int = 1,
    color: tuple = (255, 0, 0)
)
```

**Parameters:**
- `env`: The environment where the artifact is placed.
- `id`: Unique identifier for the artifact.
- `name`: Name of the artifact.
- `type`: Type of the artifact (must match the competence type of the robot interacting with it).
- `coordinates`: `(x, y)` coordinates of the artifact in the environment.
- `size`: Size of the artifact for simulation rendering.
- `color`: RGB color of the artifact for simulation rendering.

### Main Methods

- **`update(screen)`**:
  Updates the artifact's display on the screen at each simulation step.
  **Parameters:**
  - `screen`: The Pygame screen surface to render the artifact.

- **`check_importance(agent)`**:
  Abstract method to determine the importance of the artifact for a specific agent.
  This method should be overridden in subclasses if the importance is dynamic.
  **Parameters:**
  - `agent`: The robot agent for which the importance is being checked.

- **`destroy()`**:
  Destroys the artifact and updates its status to `"destroyed"`.

- **`interact(competence)`**:
  Abstract method for handling interactions with the artifact.
  This method should be overridden in subclasses to define specific interaction logic.
  **Parameters:**
  - `competence`: The competence level of the agent interacting with the artifact.
