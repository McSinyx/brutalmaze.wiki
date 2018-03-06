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
simply a ASCII string without null-termination) of the length *l*. Before
sending the data to the client, the server would send the number *l* padded to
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

To avoid floating point number in later description of other objects, each
*cell* represent by a number `0` or `1` will have the width (and height) of
100, which means the top left corner of the top left cell will have the
coordinates of (0, 0), and the bottom right vertex of the bottom right cell
will have the coordinates of (*nw*\*100, *nh*\*100).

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

![Unit circle](pics/unitCircleDegrees.png)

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

|     HP      |      5       |      4       |      3       |      2       |      1       |      0       |
| ----------- | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ |
| Butter      |              |              | ![a][fce94f] | ![b][edd400] | ![c][c4a000] | ![0][2e3436] |
| Orange      |              |              | ![d][fcaf3e] | ![e][f57900] | ![f][ce5c00] | ![0][2e3436] |
| Chocolate   |              |              | ![h][e9b96e] | ![i][c17d11] | ![j][8f5902] | ![0][2e3436] |
| Chameleon   |              |              | ![j][8ae234] | ![k][73d216] | ![l][4e9a06] | ![0][2e3436] |
| Sky Blue    |              |              | ![m][729fcf] | ![n][3465a4] | ![o][204a87] | ![0][2e3436] |
| Plum        |              |              | ![p][ad7f8a] | ![q][75507b] | ![r][5c3566] | ![0][2e3436] |
| Scarlet Red |              |              | ![s][ef2929] | ![t][cc0000] | ![u][a40000] | ![0][2e3436] |
| Aluminium   | ![v][eeeeec] | ![w][d3d7cf] | ![x][babdb6] | ![y][888a85] | ![z][555753] | ![0][2e3436] |

[fce94f]: http://via.placeholder.com/64/fce94f/2e3436?text=a
[edd400]: http://via.placeholder.com/64/edd400/2e3436?text=b
[c4a000]: http://via.placeholder.com/64/c4a000/eeeeec?text=c
[fcaf3e]: http://via.placeholder.com/64/fcaf3e/2e3436?text=d
[f57900]: http://via.placeholder.com/64/f57900/eeeeec?text=e
[ce5c00]: http://via.placeholder.com/64/ce5c00/eeeeec?text=f
[e9b96e]: http://via.placeholder.com/64/e9b96e/2e3436?text=g
[c17d11]: http://via.placeholder.com/64/c17d11/eeeeec?text=h
[8f5902]: http://via.placeholder.com/64/8f5902/eeeeec?text=i
[8ae234]: http://via.placeholder.com/64/8ae234/2e3436?text=j
[73d216]: http://via.placeholder.com/64/73d216/2e3436?text=k
[4e9a06]: http://via.placeholder.com/64/4e9a06/eeeeec?text=l
[729fcf]: http://via.placeholder.com/64/729fcf/2e3436?text=m
[3465a4]: http://via.placeholder.com/64/3465a4/eeeeec?text=n
[204a87]: http://via.placeholder.com/64/204a87/eeeeec?text=o
[ad7f8a]: http://via.placeholder.com/64/ad7f8a/eeeeec?text=p
[75507b]: http://via.placeholder.com/64/75507b/eeeeec?text=q
[5c3566]: http://via.placeholder.com/64/5c3566/eeeeec?text=r
[ef2929]: http://via.placeholder.com/64/ef2929/eeeeec?text=s
[cc0000]: http://via.placeholder.com/64/cc0000/eeeeec?text=t
[a40000]: http://via.placeholder.com/64/a40000/eeeeec?text=u
[eeeeec]: http://via.placeholder.com/64/eeeeec/2e3436?text=v
[d3d7cf]: http://via.placeholder.com/64/d3d7cf/2e3436?text=w
[babdb6]: http://via.placeholder.com/64/babdb6/2e3436?text=x
[888a85]: http://via.placeholder.com/64/888a85/eeeeec?text=y
[555753]: http://via.placeholder.com/64/555753/eeeeec?text=z
[2e3436]: http://via.placeholder.com/64/2e3436/eeeeec?text=0%0a

### Flying bullets

Bullets also export 4 properties like enemies:

* **Color** indicating the potential damage of the bullet (from 0.0 to 1.0),
  encoded similarly to characters', except that Aluminium bullets only have 4
  colors `v`, `w`, `x` and `0`.
* **X-coordinate**, which will be in the range \[0, *nw* \* 100\], casted to an
  integer.
* **Y-coordinate**, which will be in the range \[0, *nh* \* 100\], casted to an
  integer.
* **Angle of the bullet's flying direction** in degrees, casted to a
  nonnegative integer (from 0 to 360).

### Example

![Screenshot](pics/screenshot.png)

Above snapshot of the game is exported as:

    19 9 3 998
    0000000000000000000000011
    0001111100000111111111111
    0001111100000111111111111
    0001111100000111111111111
    0001111100000111111111111
    0001111100000111111111111
    0001111100000000000000000
    0001111100000000000000000
    0001111100000000000000000
    0001111100000000000000000
    0001111100000000000000000
    0001111100000111110000011
    0001111100000111110000011
    0001111100000111110000001
    0001111100000111100000011
    0001111100000111110000011
    0001111100000111110000000
    0001111100000111110000000
    0001111100000111110000000
    v 1208 837 87 1 1
    g 1878 1033 45
    d 1778 1283 122
    d 1678 1383 203
    s 1478 693 45
    g 1778 1083 18
    s 1378 783 45
    g 1778 983 104
    g 1898 783 45
    d 1778 883 45
    f 1201 507 209
    i 1275 605 194
    h 1470 817 208

## Client output format

Every loop, the server receives no more than 8 characters in this format:
`<Movement> <Angle> <Attack>`. Again, these values need to be specially
encoded.

### Movement

This is the most awkward one. As we can all imagine, there are 9 different
directions for the hero to move. If we represent them as two-dimensional
vector, at least 3 characters will be needed to describe such a simple thing,
e.g. `1 0` for m = (1, 0), and in the worst-case scenario m = (-1, -1), we will
need to use 5: `-1 -1`. 40 bits used to carry a 4-bit piece of data, freaking
insane, right? So instead, we decided to *slightly* encode it like this:

| Direction | Left  |  Nil  | Right |
| --------- | :---: | :---: | :---: |
| Up        |   0   |   1   |   2   |
| Nil       |   3   |   4   |   5   |
| Down      |   6   |   7   |   8   |

### Angle

Direction to point to hero to, might be useful to aim or to perform close-range
attack manually. This value should also be converted to degrees and cast to a
nonnegative integer.

### Attack

Attack acan be either of the three values:

0. Do nothing
1. Long-range attack
2. Close-range attack

Simple, huh? Though be aware that this won't have any effect if the hero cannot
strike an attack yet (as described in section about
[Server output](https://github.com/McSinyx/brutalmaze/wiki/Remote-control#the-hero)).

## Pseudo-client

1. Create INET, STREAMing socket *s*
2. Connect *s* to the address `host:port` which the server is binded to
3. Receive length *l* of data
4. If *l* > 0, close *s* and quit
5. Receive the data
6. Process the data
7. Send instruction for the hero to the server and go back to step 3
