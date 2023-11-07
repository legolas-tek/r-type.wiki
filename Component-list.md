# Component List

This page provides an overview of various components used within our system. Components are essential building blocks for defining the attributes and behaviors of entities within our application or game.

## Animation

The `Animation` component represents

- **Variables:**
  - `_textureWidth`:
  - `_textureHeight`:
  - `_entityWidth`:
  - `_entityHeight`:
  - `_offset`:
  - `_duration`:

## Bonus

The `Bonus` component represents

- **Variables:**
  - `bonusType`:

## Collision

The `Collision` component is utilized for collision detection purposes. It represents an entity's hitbox, often used to determine if an entity has been damaged or affected by collisions with another entity which has the `HitBox` component.

- **Variables:**
  - `_width`: The width of the collision box.
  - `_height`: The height of the collision box.

## Controllable

The `Controllable` component is used to mark entities as controllable, typically by a player or user. It may store an identifier for the controllable entity.

- **Variables:**
  - `_id`: The identifier of the player controlling the entity.

## Damage

The `Damage` component allows our entity to deal damages on collision and will be used by the damage system.

- **Variables:**
  - `damages`: The damages the entity is dealing.

## Dependent

The `Dependant` component allows our entity to die whenever the entity it is linked to dies.

- **Variables:**
  - `targetEntity`: The entity the owner will depend on.

## Drawable

The `Drawable` component represents an entity's ability to be visually represented within the application. It stores information such as the path to the associated graphical resource.

- **Variables:**
  - `_index`: The index to the associated resource in Registry::_assets_paths.
  - `_height`: The height of the drawable entity in pixels.
  - `_scale`: The scale factor applied to the drawable entity.
  - `_yOrigin`: The y origin of the drawable entity.

## Editable

The `Editable` component is used to determine whether the entity is editable, and is used by the text system, for example.

- **Variables:**
  - No variables.

## FireRate

The `FireRate` component is used to allows our entity to have a firerate and specifies when they attack to shoot.

- **Variables:**
  - `reload_ticks`: The ticks required for the entity to shoot again

## Floating

The `Floating` component is used to allows our entity to float up and down on the screen.

- **Variables:**
  - `maxY`: The maximum value the entity will reach on the Y axis
  - `maxX`: The maximum value the entity will reach on the X axis
  - `minY`: The minimum value the entity will reach on the Y axis
  - `minX`: The minimum value the entity will reach on the X axis
  - `speed`: The speed at which the entity will move

## Focusable

The `Focusable` component is used to allows our entity to be focusable

- **Variables:**
  - `isFocused`: The focusable state of the entity.

## Follow

The `Follow` component is used to allows an entity to follow another entity

- **Variables:**
  - `targetEntity`: The entity the owner follow
  - `offsetX`: The X offset between the followed entity and the owner
  - `offsetY`: The Y offset between the followed entity and the owner

## Gravity

The `Gravity` component is used to determine whether the entity is offset

- **Variables:**
  - `isOffset`: if the entity is offset

## Health

The `Health` component is responsible for managing the health of an entity. It stores information related to an entity's health, such as its current health points.

- **Variables:**
  - `_health`: The current health points of the entity.
  - `_maxHealth`: The maximum health points that entity can have.

## HitBox

The `HitBox` component is employed for collision detection. It defines an entity's hitbox, typically used to affect the collision of other entities which have the `Collision` component.

- **Variables:**
  - `_width`: The width of the hitbox.
  - `_height`: The height of the hitbox.

## KillOnCollision

The `KillOnCollision` component is employed to allow our entity to die whenever it collides to another entity with a health or a solid component.

- **Variables:**
  - No variables.

## Life

The `Life` component is used to distinguish the number of lives remaining to an entity.

- **Variables:**
  - `lifes`: The number of lifes the entity has

## LifeTime

The `LifeTime` component is used to allows our entity to have a life time and will be use by the lifeTime system to kill our entity whenever it has too

- **Variables:**
  - `deathTick`: The tick at wich the entity should die

## Loot

This component allows our entity to have a percentage of chances to drop a bonus when killed

- **Variables:**
  - No variables.

## Position

The `Position` component defines the spatial location of an entity within the world. It stores the x, y and z coordinates of the entity's position.

- **Variables:**
  - `_x`: The x-coordinate of the position.
  - `_y`: The y-coordinate of the position.
  - `_z`: The z-coordinate of the position.

## RestartOnClick

This component lets us know if the game is restarted when we click on it.

- **Variables:**
  - No variables.

## ScoreOnDeath

This component lets us know the score at death.

- **Variables:**
  - `score`: the score.

## Solid

The `Solid` component enables an entity to be solid and reject other entities.

- **Variables:**
  - No variables

## Text

The `Text` component manages text data for various purposes within a component-based system.

- **Variables:**
  - `_text`: The stored text data.
  - `_font`: The font used for rendering the text.
  - `_size`: The size of the text.
  - `_spacing`: The spacing of the text.
  - `_color`: The color of the text in AABBGGRR format.

## Velocity

The `Velocity` component represents the speed and direction of an entity's movement. It stores the velocity in both the horizontal (x) and vertical (y) axes.

- **Variables:**
  - `_vx`: The velocity in the horizontal (x) direction.
  - `_vy`: The velocity in the vertical (y) direction.

Each of these components plays a crucial role in defining the characteristics and behaviors of entities within our ECS or game. You can find more detailed information about each component in their respective documentation pages.
