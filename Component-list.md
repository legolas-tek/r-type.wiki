# Component List

This page provides an overview of various components used within our system. Components are essential building blocks for defining the attributes and behaviors of entities within our application or game.

## Drawable

The `Drawable` component represents an entity's ability to be visually represented within the application. It stores information such as the path to the associated graphical resource.

- **Variables:**
  - `_path`: The path to the graphical resource.

## Animation

The `Animation` component is used to manage and store information related to animations. It can be associated with entities to control their animation states.

- **Variables:**
  - No specific variables.

## Velocity

The `Velocity` component represents the speed and direction of an entity's movement. It stores the velocity in both the horizontal (x) and vertical (y) axes.

- **Variables:**
  - `_vx`: The velocity in the horizontal (x) direction.
  - `_vy`: The velocity in the vertical (y) direction.

## Position

The `Position` component defines the spatial location of an entity within the application. It stores the x and y coordinates of the entity's position.

- **Variables:**
  - `_x`: The x-coordinate of the position.
  - `_y`: The y-coordinate of the position.

## Controllable

The `Controllable` component is used to mark entities as controllable, typically by a player or user. It may store an identifier for the controllable entity.

- **Variables:**
  - `_id`: The unique identifier of the controllable entity.

## Life

The `Life` component is responsible for managing the life or health of an entity. It stores information related to an entity's life, such as its current health points.

- **Variables:**
  - `_id`: The unique identifier of the entity.
  - `_life`: The current life or health points of the entity.

## Weapons / Attack Power

The `Weapons` or `Attack Power` component is used to manage the weaponry or attack capabilities of an entity. It may store information about the entity's weapons or its attack power.

- **Variables:**
  - `_weaponId`: The unique identifier of the weapon or attack power.

## HurtBox

The `HurtBox` component is utilized for collision detection purposes. It represents an entity's hurtbox, often used to determine if an entity has been damaged or affected by collisions.

- **Variables:**
  - `_width`: The width of the hurtbox.
  - `_height`: The height of the hurtbox.

## HitBox

The `HitBox` component is employed for collision detection. It defines an entity's hitbox, typically used to check for collisions with other entities or objects.

- **Variables:**
  - `_x`: The x-coordinate of the top-left corner of the hitbox.
  - `_y`: The y-coordinate of the top-left corner of the hitbox.
  - `_width`: The width of the hitbox.
  - `_height`: The height of the hitbox.

## Power

The `Power` component is used to represent a power value associated with an entity. It may be used to define the strength or energy level of an entity.

- **Variables:**
  - `_power`: The power value associated with the entity.

Each of these components plays a crucial role in defining the characteristics and behaviors of entities within our application or game. You can find more detailed information about each component in their respective documentation pages.
