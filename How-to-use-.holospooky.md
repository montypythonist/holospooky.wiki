## CONNECTING YOUR COZMO:
You will need:
- A personal computer (Windows, Mac, Linux) with WiFi access
- A Cozmo
- A Cozmo Charger

This process is very simple and verified to work as of 2025.

Step 1: Get your Cozmo and place it on the charger. (If it is dead, please wait until it is charged to move to the next step.)

Step 2: Manually lift up Cozmo's head to face upwards

Step 3: Manually move Cozmo's lift up and down ONCE (It should now display a WiFi name and Password. If not, keep moving the lift up and down until it does display.)

Step 4: Connect your computer to the WiFi displayed.

Step 5: Your Cozmo is ready! You can now use the Pycozmo and Holospooky modules. Remember to reconnect when beginning a new session, as the WiFi may not automatically connect.

## CONTROLLER USAGE:
Holospooky only works with Playstation controllers. 
Other brands/controllers either...
- Have a completely different layout of controls (will still connect but controls will be all over the place)
- Will fail to be recognized by Pygame and not allow connection/usage of Holospooky

There will be no updates to allow usage of other controllers.

To connect your Playstation controller:
press and hold the "PS" button and the "Share" button for 5 seconds. There should now be a flashing light to show that it can now connect to new devices. Select the controller in your computer's Bluetooth settings and connect. use `holospooky.joystick_test()` for further testing of your controller if needed

## INSTALLING HOLOSPOOKY:
Using any feature in Holospooky is easy. First import Holospooky using this command in the Terminal:

```
pip install holospooky
```
_**(NOTE: some versions require you to type ``pip3`` instead of ``pip``)**_

Next, make a new Python file and type this in:

```py
import holospooky
holospooky.deploy()
```
Now connect your cozmo and your


## ALL COMMANDS:

`holospooky.joystick_test()`
allows you to test your console controller and make sure the controls work with the program

`holospooky.deploy()`
this command begins the program, letting you view the camera and control it with a console controller. you can only use Playstation controllers (Xbox may work but it hasn't been tested.)
There will not be any updates for more controllers


**Console Controls:**
```
Up arrow = move forward
Down arrow = move backward
Left arrow = turn left
Right arrow = turn right
Left Axis joystick = move head up and down
Right Axis joystick = move arms up and down
```

