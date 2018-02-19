## Configuration files

At the time of writing, this is the default configuration file:

```ini
[Graphics]
Screen width: 640
Screen height: 480
# OpenGL should be supported on all machines with hardware acceleration.
OpenGL: no
# FPS should not be greater than refresh rate.
Maximum FPS: 60

[Sound]
Muted: no
# Volume must be between 0.0 and 1.0
Music volume: 1.0

[Control]
# Input values should be either from Mouse1 to Mouse3 or a keyboard key
# and they are case-insensitively read.
# Aliases for special keys are listed here (without the K_ part):
# http://www.pygame.org/docs/ref/key.html
# Key combinations are not supported.
New game: F2
Toggle pause: p
Toggle mute: m
Move left: Left
Move right: Right
Move up: Up
Move down: Down
Long-range attack: Mouse1
Close-range attack: Mouse3
```

By default, Brutal Maze also then tries to read site (system-wide) and user
configuration.

### Site config file location

* Apple macOS: `/Library/Application Support/brutalmaze/settings.ini`
* Other Unix-like: `$XDG_CONFIG_DIRS/brutalmaze/settings.ini` or
  `/etc/xdg/brutalmaze/settings.ini`
* Microsoft Windows:
    * XP: `C:\Documents and Settings\All Users\Application Data\brutalmaze\settings.ini`
    * Vista: Fail! (`C:\ProgramData` is a hidden *system* directory, however
      if you use Windows Vista, please file an issue telling us which error you
      receive)
    * 7 and above: `C:\ProgramData\brutalmaze\settings.ini`

### User config file location

* Apple macOS: `~/Library/Application Support/brutalmaze/settings.ini`
* Other Unix-like: `$XDG_CONFIG_HOME/brutalmaze/settings.ini` or
  `~/.config/brutalmaze/settings.ini`
* Microsoft Windows (roaming is not supported until someone requests):
    * XP: `C:\Documents and Settings\<username>\Application Data\brutalmaze\settings.ini`
    * Vista and above: `C:\Users\<username>\AppData\Local\brutalmaze\settings.ini`

## Command-line arguments

```sh
$ brutalmaze -h
usage: brutalmaze [-h] [-v] [--write-config [PATH]] [-c PATH] [-s X Y]
                  [--opengl] [--no-opengl] [-f FPS] [--mute] [--unmute]
                  [--music-volume VOL]

optional arguments:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  --write-config [PATH]
                        write default config and exit, if PATH not specified use stdout
  -c PATH, --config PATH
                        location of the configuration file
  -s X Y, --size X Y    the desired screen size
  --opengl              enable OpenGL
  --no-opengl           disable OpenGL
  -f FPS, --max-fps FPS
                        the desired maximum FPS
  --mute, -m            mute all sounds
  --unmute              unmute
  --music-volume VOL    between 0.0 and 1.0
```

First, Brutal Mazes read the default settings, then it try to read site and
user config whose locations are shown above. These files are listed as fallback
of the `config` option and their values are fallback for graphics options (if
they are absent default values are used instead). We (actually there is no *we*
here but I try to sound a bit more formal and well, less lonely) don't support
control configuration via CLI because we think that is ugly.

If `config` option is set, Brutal Maze parse it before command-line options.
The later-read preferences will overide the previous ones.
