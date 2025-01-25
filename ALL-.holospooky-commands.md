## ACTIVE WORKING COMMANDS:

`holospooky.deploy()`
this command simply secures the connection from Cozmo to your program. have it run once at the top of your program and you're good! (you must run this command to use `holospooky.joystick()`

`joystick_connect()`
run this command to connect your controller to the program (must be run before using `holospooky.joystick()`)

`holospooky.joystick()`
this command lets you use a controller with your Cozmo! you can only use Playstation controllers 
(Xbox may work but it hasn't been tested.)

**Console Controls:**
```
Up arrow = move forward
Down arrow = move backward
Left arrow = turn left
Right arrow = turn right
Left Axis joystick = move head up and down
Right Axis joystick = move arms up and down
```

`holospooky.keyboard()`
this is similar to `holospooky.joystick()` but using your computer's keyboard instead. If you have multiple keyboards connected, the program will take input from all of them. you do not need to use `holospooky.joystick()` to use this command.

**Console Controls:**
```
Up arrow = move forward
Down arrow = move backward
Left arrow = turn left
Right arrow = turn right
Left Axis joystick = move head up and down
Right Axis joystick = move arms up and down
```