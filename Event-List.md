# Event List

This page provides an overview of various events used within our system. Events are essential building blocks for defining the attributes and behaviors of entities within our application or game.

### IEvent

The `IEvent` interface provides a base structure for event handling within the system.

#### Methods

- `virtual ~IEvent() = default;`

  Destructor for the `IEvent` interface.

- `virtual void dump(std::ostream&) const;`

  Dumps the event to an output stream for debugging purposes.

  By default, it outputs the mangled name of the class to the provided output stream.

  **Parameters:**
  - `stream`: The output stream to which the event information is to be dumped.

  **Behavior:**
  - The `dump` method is designed for debugging purposes and allows an event to output information to a provided output stream. By default, it outputs the mangled name of the class. Implementations of this method in derived classes can provide specific details for debugging the events.
  
  **Note:**
  - The `dump` method should be overridden in derived classes to output specific event information for debugging purposes.

The `IEvent` interface acts as a base for events, defining a method for outputting event information for debugging purposes. This provides a uniform way to inspect events in a system. Classes implementing this interface should override the `dump` method to output specific event details for effective debugging.

---

### Close Event

**Description:**  
Represents the closure or termination of a process or action.

**Inherits:**  
- `IEvent`

**Methods:**  
- `void dump(std::ostream &) const override;`  
  Dumps the 'Close' event details for debugging.

---

### Collision Event

**Description:**  
Indicates a collision between two entities.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `engine::Entity entity`: The first entity involved.
- `engine::Entity secondEntity`: The second entity involved.

**Constructor:**  
- `Collision(engine::Entity, engine::Entity)`: Constructs a `Collision` event.

**Methods:**  
- `void dump(std::ostream &) const override;`  
  Dumps the 'Collision' event details for debugging.

---

### Damage Event

**Description:**  
Signifies the infliction of damage upon an entity.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `engine::Entity entity`: The affected entity.
- `int damages`: The inflicted damage.

**Constructor:**  
- `Damage(engine::Entity, int)`: Constructs a `Damage` event.

**Methods:**  
- `void dump(std::ostream &) const override;`  
  Dumps the 'Damage' event details for debugging.

---

### Death Event

**Description:**  
Indicateur de la mort ou de la destruction d'une entité.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `engine::Entity entity`

**Constructor:**  
- `Death(engine::Entity entity)`

**Method:**  
- `void dump(std::ostream&) const override`

---

### EndGame Event

**Description:**  
Représente la fin du jeu, que ce soit en victoire ou en défaite.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `bool win`

**Constructor:**  
- `EndGame(bool win)`

**Method:**  
- `void dump(std::ostream&) const override`

---

### FinalBoss Event

**Description:**  
Signale l'apparition ou l'interaction avec l'entité du boss final.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `engine::Entity entity`

**Constructor:**  
- `FinalBoss(engine::Entity entity)`

**Method:**  
- `void dump(std::ostream&) const override`

---

### Key Event

**Description:**  
Représente un événement de pression de touche.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `int key`

**Constructor:**  
- `Key(int key)`

---

### Mouse Event

**Description:**  
Indique un événement lié à la souris.

**Inherits:**  
- `IEvent`

**Attributes:**  
- `float x`, `float y`, `MouseEventType type`

**Constructor:**  
- `Mouse(float x, float y, MouseEventType type)`

**Method:**  
- `void dump(std::ostream&) const override`

