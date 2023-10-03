# Entity list for R‐Type game

## Background Entity
The purpose of this entity is to represent the scenery of the game, it can be animated and rendered.

- Components:
    - Drawable
    - Animation ? Velocity
    - Position
- Systems:
    - Draw
    - Animate Sprite ? Velocity ?

## Player Entity
This entity represent the player in the game. It will react to the user inputs to move in the scene and attack enemies. This entity will be able to receive damage from enemies, dropping it's life by x (attack power).
It will also be rendered and animated.

- Components:
    - Drawable
    - Animation
    - Velocity
    - Position
    - Controllable
    - Life
    - Weapons / Attack Power
    - HurtBox
- Systems:
    - Draw
    - Animate
    - Control
    - Move
    - Collisions
    - Attack

## Enemy Entity
This entity represent an enemy for the player in the game, it will be able to move toward the player and deal damage in case of collision. It has health points and is vulnerable to player shots. It is also rendered and animated.

- Components:
    - Drawable
    - Animation
    - Velocity
    - Position
    - Life
    - HurtBox
    - HitBox
    - Weapons ?
- Systems:
    - Draw
    - Animate
    - Move
    - Collisions
    - Attack ?

## Projectiles Entity
This entity represent the projectiles which can be shot or thrown by the player or by an enemy (not implemented yet for the enemies). It can move on the scene and deal damage to targets it hits depending on it's fire power. It is rendered and animated.

- Components:
    - HitBox
    - Position
    - Velocity
    - Power
    - Drawable
    - Animate
    - Life ? HurtBox ?
- Systems:
    - Draw
    - Animate
    - Move
    - Collisions

