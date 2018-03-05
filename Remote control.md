Brutal Maze provides a INET (i.e. IPv4), STREAM (i.e. TCP) socket server which
can be enabled in the config file or by adding the `--server` CLI flag. After
binding to the given host and port, it will wait for a client to connect. Then,
in each cycle of the loop, the server will send current details of each object
(hero, walls, enemies and bullets), wait for the client to process the data and
return instruction for the hero to follow. Since there is no EOT (End of
Transfer) on a socket, messages sent and received between server and client
must must be strictly formated as explained below.

## Server output

First, the game will export its data to a byte sequence (which in this case, is
simply a ASCII string without null-termination) of the length *n*. Before
sending the data to the client, the server would send the number *n* padded to
8 digits.

Below is the meta structure of the data:

```
<Map height (nh)> <Number of enemies (ne)> <Number of bullets (nb)> <Score>
<nh lines describing visible part of the maze>
<One line describing the hero>
<ne lines describing ne enemies>
<nb lines describing nb bullets>
```

### The maze

Visible part of the maze with the width *nw* and the height *nh* will be
exported as a bit (`0` and `1`) map of *nh* lines and *nw* columns. For
example, the bit map and the picture below show the same part of a maze:

    000000000000000011111000000
    000000000000000011111000000
    000000000000000011111000000
    100000111111111111111111111
    100000111111111111111111111
    100000111111111111111111111
    100000111111111111111111111
    100000111111111111111111111
    100000000000000000000000001
    100000000000000000000000001
    100000000000000000000000001
    100000000000000000000000001
    100000000000000000000000001
    100000111110000011111000001
    100000111110000011111000001
    100000111110000011111000001
    100000111110000011111000001
    100000111110000011111000001
    100000111110000011111000001
    100000111110000011111000001
    100000111110000011111000001

![Blank map exmple](pics/blank.png)

To avoid floating point number in later description of other objects, each
*cell* represent by a number `0` or `1` will have the width (and height) of
100, which means the top left corner of the top left cell will have the
coordinates of (0, 0), and the bottom right vertex of the bottom right cell
will have the coordinates of (*nw*\*100 - 1, *nh*\*100 - 1).

### The hero

6 properties of the hero are exported in one line, separated by 1 space, in the
following order:

* **Hero's color** indicating the current HP of the hero, as shown in in the
  later section.
* **X-coordinate**, which will be in the range \[0, *nw* \* 100\], casted to an
  integer.
* **Y-coordinate**, which will be in the range \[0, *nh* \* 100\], casted to an
  integer. Note that the y-axis points up-side-down instead of pointing upward.
* **Angle** of the direction the hero is pointing to in degrees, casted to a
  nonnegative integer (from 0 to 360). Same note as above (the unit circle
  figure might help you understand this easier). 
* **Flag showing if the hero can strike an attack**, `0` for *no* and `1` for
  *yes*.
* **Flag showing if the hero can heal**, `0` for *no* and `1` for *yes*.

![Unit circle](http://btk.tillnagel.com/tutorials/img/rotate/unitCircleDegrees.png)

### The enemies

Each enemy exports these properties:

* **Color** indicating the current HP of the enemy, as shown in the table
  below.
* **X-coordinate**, which will be in the range \[0, *nw* \* 100\], casted to an
  integer.
* **Y-coordinate**, which will be in the range \[0, *nh* \* 100\], casted to an
  integer.
* **Angle of the direction the hero is pointing to** in degrees, casted to a
  nonnegative integer (from 0 to 360).

To shorten the data, each color (in the Tango palette) is encoded to a
lowercase letter or number `0`. Different shades of a same color indicating
different HP of the characters.

|     HP      |                            5                            |                            4                            |                            3                            |                            2                            |                            1                            |                             0                             |
| ----------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------- |
| Butter      |                                                         |                                                         | ![](http://via.placeholder.com/64/fce94f/2e3436?text=a) | ![](http://via.placeholder.com/64/edd400/2e3436?text=b) | ![](http://via.placeholder.com/64/c4a000/eeeeec?text=c) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Orange      |                                                         |                                                         | ![](http://via.placeholder.com/64/fcaf3e/2e3436?text=d) | ![](http://via.placeholder.com/64/f57900/eeeeec?text=e) | ![](http://via.placeholder.com/64/ce5c00/eeeeec?text=f) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Chocolate   |                                                         |                                                         | ![](http://via.placeholder.com/64/e9b96e/2e3436?text=g) | ![](http://via.placeholder.com/64/c17d11/eeeeec?text=h) | ![](http://via.placeholder.com/64/8f5902/eeeeec?text=i) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Chameleon   |                                                         |                                                         | ![](http://via.placeholder.com/64/8ae234/2e3436?text=j) | ![](http://via.placeholder.com/64/73d216/2e3436?text=k) | ![](http://via.placeholder.com/64/4e9a06/eeeeec?text=l) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Sky Blue    |                                                         |                                                         | ![](http://via.placeholder.com/64/729fcf/2e3436?text=m) | ![](http://via.placeholder.com/64/3465a4/eeeeec?text=n) | ![](http://via.placeholder.com/64/204a87/eeeeec?text=o) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Plum        |                                                         |                                                         | ![](http://via.placeholder.com/64/ad7f8a/eeeeec?text=p) | ![](http://via.placeholder.com/64/75507b/eeeeec?text=q) | ![](http://via.placeholder.com/64/5c3566/eeeeec?text=r) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Scarlet Red |                                                         |                                                         | ![](http://via.placeholder.com/64/ef2929/eeeeec?text=s) | ![](http://via.placeholder.com/64/cc0000/eeeeec?text=t) | ![](http://via.placeholder.com/64/a40000/eeeeec?text=u) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |
| Aluminium   | ![](http://via.placeholder.com/64/eeeeec/2e3436?text=v) | ![](http://via.placeholder.com/64/d3d7cf/2e3436?text=w) | ![](http://via.placeholder.com/64/babdb6/2e3436?text=x) | ![](http://via.placeholder.com/64/888a85/eeeeec?text=y) | ![](http://via.placeholder.com/64/555753/eeeeec?text=z) | ![](http://via.placeholder.com/64/2e3436/eeeeec?text=%30) |

### Flying bullets

* **Color** indicating the potential damage of the bullet, encoded similarly to
  characters', except hero's bullets only have 4 colors `vwx0`.
* **X-coordinate**, which will be in the range \[0, *nw* \* 100\], casted to an
  integer.
* **Y-coordinate**, which will be in the range \[0, *nh* \* 100\], casted to an
  integer.
* **Angle of the bullet's flying direction** in degrees, casted to a
  nonnegative integer (from 0 to 360).
