### Python and pip

Brutal Maze should run on any recent Python (2 or 3) version. If you're using
an Unix-like operating system, you're likely to have Python installed on your
computer. Otherwise, you can download it from
[python.org](https://www.python.org/downloads/).

This game also uses the PyGame library, which is recommended to be installed
using `pip`. There is a detailed documentation about getting this package
manager on [pypa.io](https://pip.pypa.io/en/latest/installing/).

Note: When you follow either of the instruction below, `pip` will automatically
install PyGame as an dependency.

### Install from PyPI

For convenience reasons, every release of Brutal Maze is uploaded to the Python
Package Index. You only need to open your terminal (on Windows: Command Prompt)
and run:

    pip install brutalmaze

Replace `pip` with `pip3` if you have Python 3 instead of Python 2 and `pip` is
installed using your Unix-like distribution package manager. `sudo` might be
needed on Unix-like systems otherwise you must add the flag `--user` to the
command to use [the user scheme](https://docs.python.org/2/install/index.html#alternate-installation-the-user-scheme).
The later would require [Python scripts directory](https://docs.python.org/2/install/index.html#alternate-installation-the-user-scheme)
to be in your environmental variable `$PATH`.

### Install from Github

If you want to tweak the game or contribute, clone the Github repository:

    git clone https://github.com/McSinyx/brutalmaze.git

Then install it using `pip` with the `--editable` flag, like so:

    pip install -e ./brutalmaze
