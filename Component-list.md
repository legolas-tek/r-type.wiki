# Component List

This page provides an overview of various components used within our system. Components are essential building blocks for defining the attributes and behaviors of entities within our application or game.

## Drawable

The `Drawable` component represents an entity's ability to be visually represented within the application. It stores information such as the path to the associated graphical resource.

- **Variables:**
  - `_index`: The index of the path to the graphical resource, in the assets path array

## Velocity

The `Velocity` component represents the speed and direction of an entity's movement. It stores the velocity in both the horizontal (x) and vertical (y) axes.

- **Variables:**
  - `_vx`: The velocity in the horizontal (x) direction.
  - `_vy`: The velocity in the vertical (y) direction.

## Position

The `Position` component defines the spatial location of an entity within the world. It stores the x and y coordinates of the entity's position.

- **Variables:**
  - `_x`: The x-coordinate of the position.
  - `_y`: The y-coordinate of the position.

## Controllable

The `Controllable` component is used to mark entities as controllable, typically by a player or user. It may store an identifier for the controllable entity.

- **Variables:**
  - `_id`: The identifier of the player controlling the entity.

## Life

The `Life` component is responsible for managing the life or health of an entity. It stores information related to an entity's life, such as its current health points.

- **Variables:**
  - `_life`: The current health points of the entity.

## Collision

The `Collision` component is utilized for collision detection purposes. It represents an entity's hitbox, often used to determine if an entity has been damaged or affected by collisions with another entity which has the `HitBox` component.

- **Variables:**
  - `_width`: The width of the collision box.
  - `_height`: The height of the collision box.

## HitBox

The `HitBox` component is employed for collision detection. It defines an entity's hitbox, typically used to affect the collision of other entities which have the `Collision` component.

- **Variables:**
  - `_width`: The width of the hitbox.
  - `_height`: The height of the hitbox.

Each of these components plays a crucial role in defining the characteristics and behaviors of entities within our ECS or game. You can find more detailed information about each component in their respective documentation pages.
