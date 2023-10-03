# Entity list for R‐Type game

## Background Entity
Cette entité a pour but de représenter le décor du jeux avec des parallax, et pourra donc être animé et dessiné.

- Components:
    - Drawable
    - Animation ? Velocity
    - Position
- Systems:
    - Draw
    - Animate Sprite ? Velocity ?

## Player Entity
Cette entité a pour but de représenter le joueur dans le jeu. Il réagira aux inputs et sera par conséquent déplacé, dessiné, animé en fonction de cela.
Il pourra donc recevoir des dégats et attaquer ces ennemis en utilisant des entités projectiles.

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
Cette entité a pour but de représenter un ennemi du joueur dans le jeu, il pourra se déplacer vers le joueur et lui infliger des dégâts en cas de collision.
Il a des points de vie et est sensible aux attaques du joueur.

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
Cette entité a pour but d'être une attaque donnée par un joueur ou un ennemi. Il peut se déplacer, être déssiné ou être animé. Il a aussi une puissance pour le nombre de dégats donnés.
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

