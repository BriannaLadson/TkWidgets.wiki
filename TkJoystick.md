# TkJoystick

A widget that functions similar to joysticks found on video game controllers. Specifically designed for Tkinter game development on Android (Pydroid).

![TkJoystick Gif](https://github.com/user-attachments/assets/32853995-afd6-4cb2-b44c-0f5c7f0e2a88)

***
## Creating a TkJoystick
To create a TkJoystick, you pass in a parent widget and any additional options.

```
w = TkJoystick(parent, option)
```
***
## Note for Android (Pydroid)
When testing the TkJoystick on Pydroid, I found that you couldn't use multiple joysticks at the same time. For example, if you were creating a twin stick shooter where one joystick was for shooting and the other was for movement, only one of the joysticks would work. Also, because the phone registered two fingers on the screen, it would sometimes zoom the screen in/out.

A workaround would be to have a singular joystick for movement and have the player auto shoot, similar to games like Vampire Survivors. 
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

***
## Additional Resources
* [TkJoystick Video Tutorial](https://youtu.be/TC31YYJ8kc0?si=5Iy76hwWYlgxh3JY)
