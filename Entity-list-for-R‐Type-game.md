# Entity list for R‐Type game

## Background
The purpose of this entity is to represent the scenery of the game, it can be animated and rendered.

- Components:
    - [Drawable](https://github.com/legolas-tek/r-type/wiki/Component-list#drawable)
    - [Animation](https://github.com/legolas-tek/r-type/wiki/Component-list#animation) ? [Velocity](https://github.com/legolas-tek/r-type/wiki/Component-list#velocity)
    - [Position](https://github.com/legolas-tek/r-type/wiki/Component-list#position)
- Systems:
    - Draw
    - Animate Sprite ? Velocity ?

## Player
This entity represent the player in the game. It will react to the user inputs to move in the scene and attack enemies. This entity will be able to receive damage from enemies, dropping it's life by x (attack power).
It will also be rendered and animated.

- Components:
    - [Drawable](https://github.com/legolas-tek/r-type/wiki/Component-list#drawable)
    - [Animation](https://github.com/legolas-tek/r-type/wiki/Component-list#animation)
    - [Velocity](https://github.com/legolas-tek/r-type/wiki/Component-list#velocity)
    - [Position](https://github.com/legolas-tek/r-type/wiki/Component-list#position)
    - [Controllable](https://github.com/legolas-tek/r-type/wiki/Component-list#controllable)
    - [Life](https://github.com/legolas-tek/r-type/wiki/Component-list#life)
    - Weapons / Attack Power
    - [HurtBox](https://github.com/legolas-tek/r-type/wiki/Component-list#hurtbox)
- Systems:
    - Draw
    - Animate
    - Control
    - Move
    - Collisions
    - Attack

## Enemy
This entity represent an enemy for the player in the game, it will be able to move toward the player and deal damage in case of collision. It has health points and is vulnerable to player shots. It is also rendered and animated.

- Components:
    - [Drawable](https://github.com/legolas-tek/r-type/wiki/Component-list#drawable)
    - [Animation](https://github.com/legolas-tek/r-type/wiki/Component-list#animation)
    - [Velocity](https://github.com/legolas-tek/r-type/wiki/Component-list#velocity)
    - [Position](https://github.com/legolas-tek/r-type/wiki/Component-list#position)
    - [Life](https://github.com/legolas-tek/r-type/wiki/Component-list#life)
    - [HurtBox](https://github.com/legolas-tek/r-type/wiki/Component-list#hurtbox)
    - [HitBox](https://github.com/legolas-tek/r-type/wiki/Component-list#hitbox)
    - Weapons ?
- Systems:
    - Draw
    - Animate
    - Move
    - Collisions
    - Attack ?

## Projectiles
This entity represent the projectiles which can be shot or thrown by the player or by an enemy (not implemented yet for the enemies). It can move on the scene and deal damage to targets it hits depending on it's fire power. It is rendered and animated.

- Components:
    - [HitBox](https://github.com/legolas-tek/r-type/wiki/Component-list#hitbox)
    - [Position](https://github.com/legolas-tek/r-type/wiki/Component-list#position)
    - [Velocity](https://github.com/legolas-tek/r-type/wiki/Component-list#velocity)
    - [Power](https://github.com/legolas-tek/r-type/wiki/Component-list#power)
    - [Drawable](https://github.com/legolas-tek/r-type/wiki/Component-list#drawable)
    - Animate
    - [Life](https://github.com/legolas-tek/r-type/wiki/Component-list#life) ? [HurtBox](https://github.com/legolas-tek/r-type/wiki/Component-list#hurtbox) ?
- Systems:
    - Draw
    - Animate
    - Move
    - Collisions

