# TkJoystick

A widget that functions similar to joysticks found on video game controllers. Specifically designed for Tkinter game development on Android (Pydroid).

***
## Creating a TkJoystick
To create a TkJoystick, you pass in a parent widget and any additional options.

```
w = TkJoystick(parent, option)
```
***
## TkJoystick Options
* **base_color**: Sets the color of the base.
* **base_outline_color**: Sets the width of the base outline color.
* **base_outline_width**: Sets the width of the base outline. Default value is 0.
* **bg**: Sets the color of the canvas that the joystick is drawn on.
* **command**: The function you want the joystick to call every frame. 
* **knob_color**: Sets the color of the knob.
* **knob_outline_color**: Sets the color of the outline on the knob.
* **knob_outline_width**: Sets the width of the outline on the knob.
* **knob_ratio**: Sets the size of the knob relative to the base. Should be greater than 0 and less than 1 for the best results.
* **output**: The joystick widget continuously sends the joystick’s current direction and strength to the function you provide via the command option. This option determines how its formatted. Valid values include "cartesian" and "polar".
  - _**cartesian**_: Returns an (x,y) as values between -1 and 1. Useful for directional movement.
  - _**polar**_: Returns an (angle, strength)
    - **_angle_**: in degrees (0° = right, 90° = up)
    - **_strength_**: is between 0 (center) and 1 (edge)
* **size**: Sets the size of the joystick.
* **stick_color**: Sets the color of the stick. Default color is black.
* **stick_width**: Sets the width of the stick.
