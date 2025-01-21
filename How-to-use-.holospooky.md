Using any feature in Holospooky is easy. First import Holospooky using this command in the Terminal:

```
pip install holospooky
```
_**(NOTE: some versions require you to type ``pip3`` instead of ``pip``)**_

Next, make a new Python file and import the module:

```py
import holospooky
```

Next, you will have to type the `holospooky.deploy()` function before typing in other commands to establish a connection to the Cozmo.
Then type in any command. Here is a list of all commands in Holospooky (insert link here)

Here is an example of what your file could look like:

```py
import holospooky
holospooky.deploy()
holospooky.joystick()
```
(this code will connect to the robot and establish controller connection)

We are working on compatibility of these module functions in other files, but for now, this mainly works as a standalone.