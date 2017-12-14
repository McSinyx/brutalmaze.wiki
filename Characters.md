## Hero

The hero is a [trigon](https://www.pygame.org/docs/ref/gfxdraw.html#pygame.gfxdraw.aatrigon)
in Aluminium color from the [Tango palette](http://tango.freedesktop.org/Tango_Icon_Theme_Guidelines#Color_Palette).
He's multitasking, which means he has the abilities attacking and moving (both
horizontally and vertically) simultaneously. However, close- and long-range
attacks can't be striked at the same time. When swinging his blade, our hero
may also avoid getting damages caused by enemies' bullets.

Like heroes in other hack and slash games, the trigon can heal too, but irony,
his HP recovery rate decreases as he gets wounded. Been warned you have,
bravery will only give you regrets.

## Enemies

Enemies are not independent beings, but rather integrated parts of the maze
released to wound and block the hero. These squares are put into hibernation
and blend into the maze at the time of their creation. When the hero comes
across, they become awake and show their (physical) colors. Enemy of each color
has an unique power as described below:

|    Color    |     Nickname      |             Special ability             |
| ----------- | ----------------- | --------------------------------------- |
| Butter      | Butter the Better | May strike critical hits                |
| Orange      | Agent Orange      | May make the hero unable to heal        |
| Chocolate   | Vanilla Wannabe   | None                                    |
| Chameleon   | Chameleon         | Invisible except when being attacked    |
| Sky Blue    | Lightning Sky     | May immobilize the hero                 |
| Plum        | Plum Wine         | May replicate                           |
| Scarlet Red | Vampire Eye       | Move faster and can drain the hero's HP |

Due to their unitasking nature, enemies have to stop moving to perform attacks.
This slows them down a bit, but the ones which fall off the display will get
respawn elsewhere in the maze.
