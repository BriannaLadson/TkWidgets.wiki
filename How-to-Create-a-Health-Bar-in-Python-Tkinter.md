# How to Create a Health Bar in Python Tkinter
![1_mFpqZ7Kk9zUE05C6RMsuog](https://github.com/user-attachments/assets/ef33a517-d31e-4dd1-8430-fe6d4d9f0a73)

## Introduction
![1_52IkLdxa2gDUPRE5zrgp4g](https://github.com/user-attachments/assets/91ab7f3f-2705-428d-b890-06ab3b4513a5)

In this guide, you’ll learn how to create a simple health bar in Python Tkinter and increase or decrease the health using buttons.

***
## Starter Code
The following code sets up our project. It creates a full screen Tkinter window and imports the random module, which we’ll be using later on to change the health.

```
from tkinter import *
import random

if __name__ == "__main__":
 root = Tk()
 root.state("zoomed")
 
 root.mainloop()
```

## Result
This is what you should see when you run the code.

![1_BBKLQLNv3qm0rjyxbtNqhw](https://github.com/user-attachments/assets/8a97c09f-06b9-475f-95cd-2da55d671e96)

***
## Creating the Health Bar
We’re going to create the health bar as a reusable class that can be repurposed into other things like mana bars, stamina bars, hunger bars — whatever you want.

We’ll be using Tkinter’s canvas widget to draw the health bar, so we’ll have it inherit from it.

```
class StatusBar(Canvas):
```

### Making the Health Bar Customizable
Next, we’re going to use the __init__ function to make the health bar customizable. Whenever you initialize a health bar you’ll be able to pass in different parameters to get the bar to look and behave how you want.

There are two parameters that it’s required to have:
* self — This just refers to the health bar we’re creating so it can remember its own settings.
* parent — Determines where the health bar appears.

```
class StatusBar(Canvas):
 def __init__(
  self, # New Line
  parent, # New Line
 )
```

The next parameter is the text option. This determines what text is used to label the health bar. We’ll set it to “Status” by default.

```
class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status", # New Line
 )
```

If you pass in “Health” for the text option when initializing it, it’ll look like this.

![1_hImuUnZ03BkbNOk-9ociYQ](https://github.com/user-attachments/assets/4eee7aae-2963-4344-ad67-a42101b222f3)

Then we’ll add the color option, which determines the color of the health bar. It’ll be red by default.

```
class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red", # New Line
 )
```

Here’s an example of a blue bar.

![1_5yjvIBE5RgO8Hw31dftGjw](https://github.com/user-attachments/assets/d287ff1d-4c18-4d48-86c9-4384533ce970)

Value sets the bar’s current amount while max_value sets the highest amount the bar can hold. We’ll set them both to 100 by default.

```
class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100, # New Line
  max_value = 100, # New Line
 )
```

In this example, the value is set to 50 while the max_value is 200.

![1_6Pv--LRbKi5q9nLEynvb1g](https://github.com/user-attachments/assets/105e2987-0511-4b46-931f-ac050660e6d0)

Next, we have the width and height which determines the size of the bar. A larger width than height gives you the standard horizontal bar.

```
class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100,
  max_value = 100,
  width=250, # New Line
  height=50, # New Line       
 )
```

Highlightthickness determines how thick the border around the bar is while highlightbackground sets the border’s color.

```
class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100,
  max_value = 100,
  width=250,
  height=50,
  highlightthickness=3,
  highlightbackground="black",
 )
```

Finally, we have the font option. The font has to be a tuple that contains the font name, font size, and any font modifiers.

```
class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100,
  max_value = 100,
  width=250,
  height=50,
  highlightthickness=3,
  highlightbackground="black",
  font=("Arial", 12, "bold")):
```

The StatusBar class inherits from Tkinter’s Canvas widget. That means a StatusBar is a Canvas, just with extra features that we’re adding on top. Because we’re extending a Tkinter widget, we still need to initialize the original Canvas underneath. We do that by calling super().__init__() and passing in any settings that the Canvas needs.

```
super().__init__(
   parent, 
   width=width, 
   height=height, 
   bg="gray", 
   highlightthickness=highlightthickness, 
   highlightbackground=highlightbackground,
  )
```

Next, we’re going to store some of the options as attributes inside the class so we can use them later.

```
self.value = value
self.max_value = max_value
self.text = text
self.color = color
self.font = font
  
self.actual_width = width
self.actual_height = height
```

### Making the Health Bar Size Reactive
We want the health bar to update whenever its size changes (like when minimizing or maximizing the window). To do this we can create an event binding that checks whenever the bar changes. If it detects a change, we’ll then have it run a function.

```
self.bind("<Configure>", self.on_resize)
```

Now we have to create the on_resize method that was used in the event binding.

```
def on_resize(self, event):
```

By default the functions referenced in event bindings are expected to have an event parameter. The event is just the widget that you’re using the event binding on. In our case, it’s just the StatusBar class.

Because the size of the bar can change, each time we update the bar we want to store the bar’s updated width and height as well.

```
def on_resize(self, event):
  self.actual_width = event.width # New Line
  self.actual_height = event.height # New Line
```

Now, we want to call a function that draws the rectangle that actually makes up the health bar and adds the text that tells you how much health is left.

```
def on_resize(self, event):
  self.actual_width = event.width
  self.actual_height = event.height
  self.update_bar() # New Line
```

### Drawing the Health Bar
We called a method named update_bar that doesn’t exist, so we’ll need to add it to the StatusBar class.

```
def update_bar(self):
  pass
```

Now, inside of update_bar we’re going to draw the health bar’s rectangle but we’ll start off with completely clearing out the canvas.

```
def update_bar(self):
  #Clear Canvas
  self.delete("all")
```

Then, we’ll get the canvas width and height, which we’ll need to calculate the size of the bar’s rectangle.

```
def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
```

Next, we’ll calculate what percentage of the health bar should be filled.

```
def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0
```

Now we can calculate how wide the health bar’s rectangle should be.

```
def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0

  bar_w = int(can_w * pct)
```

We can finally draw the rectangle now.

```
def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0

  bar_w = int(can_w * pct)
  
  #Add Bar
  self.create_rectangle(
   0, 0, 
   bar_w, can_h, 
   fill=self.color, 
   width=0
  )
```

Next, we have to add the text that displays how much health is left. We’re going to place the text in the middle of the health bar.

```
def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0

  bar_w = int(can_w * pct)
  
  #Add Bar
  self.create_rectangle(
   0, 0, 
   bar_w, can_h, 
   fill=self.color, 
   width=0
  )
  
  #Add Text
  self.create_text(
   can_w // 2, 
   can_h // 2, 
   text=f"{self.text}: {int(self.value)}/{int(self.max_value)}",
   font=self.font,
  )
```

The StatusBar is now set up to where we can display it in our Tkinter app so we’ll do that next.

### Full Code
```
from tkinter import *
import random

class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100,
  max_value = 100,
  width=250,
  height=50,
  highlightthickness=3,
  highlightbackground="black",
  font=("Arial", 12, "bold")):
  
  super().__init__(
   parent, 
   width=width, 
   height=height, 
   bg="gray", 
   highlightthickness=highlightthickness, 
   highlightbackground=highlightbackground,
  )
 
  self.value = value
  self.max_value = max_value
  self.text = text
  self.color = color
  self.font = font
   
  self.actual_width = width
  self.actual_height = height
  
  self.bind("<Configure>", self.on_resize)
 
 def on_resize(self, event):
  self.actual_width = event.width
  self.actual_height = event.height
  self.update_bar()
  
 def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0

  bar_w = int(can_w * pct)
  
  #Add Bar
  self.create_rectangle(
   0, 0, 
   bar_w, can_h, 
   fill=self.color, 
   width=0
  )
  
  #Add Text
  self.create_text(
   can_w // 2, 
   can_h // 2, 
   text=f"{self.text}: {int(self.value)}/{int(self.max_value)}",
   font=self.font,
  )

if __name__ == "__main__":
 root = Tk()
 root.state("zoomed")
 
 root.mainloop()
```

***
## Displaying the Health Bar
In order to display the health bar, we need to initialize it first. We’ll do this inside of the if statement at the bottom of the file right before root.mainloop().

```
status_bar = StatusBar(
  root,
 )
```

Then we’ll display it to the screen using .pack().

```
status_bar = StatusBar(
  root,
 )
 status_bar.pack()
```

This is what the bar looks like with no customization.

![1_wpIWhPEu0l6NbjMdDzoBqw](https://github.com/user-attachments/assets/93b8a3c1-d25d-4a06-9e08-bf9713726a28)

Remember that we designed the StatusBar class to be flexible so that you can use it for any type of bar you need. I’m going to turn this into a blue mana bar by using the class parameters we setup at the beginning.

```
status_bar = StatusBar(
  root,
  text="Mana",
  color="blue",
 )
```

Here is the result.

![1_65hqj2p8Tq6w7r-1FUAItw](https://github.com/user-attachments/assets/18e208b1-d489-465b-b097-39c1a1aa6e0b)

### Full Code
```
from tkinter import *
import random

class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100,
  max_value = 100,
  width=250,
  height=50,
  highlightthickness=3,
  highlightbackground="black",
  font=("Arial", 12, "bold")):
  
  super().__init__(
   parent, 
   width=width, 
   height=height, 
   bg="gray", 
   highlightthickness=highlightthickness, 
   highlightbackground=highlightbackground,
  )
 
  self.value = value
  self.max_value = max_value
  self.text = text
  self.color = color
  self.font = font
   
  self.actual_width = width
  self.actual_height = height
  
  self.bind("<Configure>", self.on_resize)
 
 def on_resize(self, event):
  self.actual_width = event.width
  self.actual_height = event.height
  self.update_bar()
  
 def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0

  bar_w = int(can_w * pct)
  
  #Add Bar
  self.create_rectangle(
   0, 0, 
   bar_w, can_h, 
   fill=self.color, 
   width=0
  )
  
  #Add Text
  self.create_text(
   can_w // 2, 
   can_h // 2, 
   text=f"{self.text}: {int(self.value)}/{int(self.max_value)}",
   font=self.font,
  )

if __name__ == "__main__":
 root = Tk()
 root.state("zoomed")
 
 status_bar = StatusBar(
  root,
 )
 status_bar.pack()
 
 root.mainloop()
```

***
## Increasing and Decreasing Health
Now we’re going to add two buttons that increase or decrease the health bar whenever you click on them.

First, we’re going to add a set_value method to the StatusBar class.

```
def set_value(self, value):
  self.value = max(0, min(value, self.max_value))
  self.update_bar()
```

We pass in how much health we want the bar to have, we make sure that the value is greater than 0 while being less than or equal to the max value. Then we update the bar visually.

Next, we’re going to add a set_max_value method.

```
def set_max_value(self, max_value, keep_ratio=True):
  if keep_ratio:
   pct = self.value / self.max_value if self.max_value > 0 else 0
   self.max_value = max_value
   self.value = pct * max_value
   
  else:
   self.max_value = max_value
   self.value = min(self.value, max_value)
   
  self.update_bar()
```

We pass in how much total health the bar can have and whether or not to keep the current health to max health ratio.

For example, you may start off with 50 / 100 health, which is a 50% ratio. If you change the max health to 200 while keeping the ratio the new health will be 100 / 200. While if you don’t keep the ratio, the new health is 50 / 200.

Again, after the proper calculations are done, the bar is updated visually.

Back inside of the if statement at the bottom of the file we’re going to define a heal function and a damage function.

Starting with the heal function.

```
def heal():
  status_bar.set_value(status_bar.value + random.randint(1, 10))
```

We’re just calling the set_value method we just created, getting the health bar’s current value and adding it to random integer between 1 and 10.

The damage function is just a copy of the heal function but subtracting from the health bar’s value instead of adding.

```
def damage():
  status_bar.set_value(status_bar.value - random.randint(1, 10))
```

Now we just need a heal button that calls the heal function when clicked.

```
heal_btn = Button(root, text="Heal", command=heal)
heal_btn.pack()
```

And a damage button that calls the damage function when clicked.

### Full Code
Here's the complete code.

```
from tkinter import *
import random

class StatusBar(Canvas):
 def __init__(
  self,
  parent,
  text="Status",
  color="red",
  value=100,
  max_value = 100,
  width=250,
  height=50,
  highlightthickness=3,
  highlightbackground="black",
  font=("Arial", 12, "bold")):
  
  super().__init__(
   parent, 
   width=width, 
   height=height, 
   bg="gray", 
   highlightthickness=highlightthickness, 
   highlightbackground=highlightbackground,
  )
 
  self.value = value
  self.max_value = max_value
  self.text = text
  self.color = color
  self.font = font
   
  self.actual_width = width
  self.actual_height = height
  
  self.bind("<Configure>", self.on_resize)
 
 def on_resize(self, event):
  self.actual_width = event.width
  self.actual_height = event.height
  self.update_bar()
  
 def update_bar(self):
  #Clear Canvas
  self.delete("all")
  
  #Get Canvas Width & Height
  can_w = self.actual_width
  can_h = self.actual_height
  
  #Calculate Bar Width
  pct = self.value / self.max_value if self.max_value > 0 else 0

  bar_w = int(can_w * pct)
  
  #Add Bar
  self.create_rectangle(
   0, 0, 
   bar_w, can_h, 
   fill=self.color, 
   width=0
  )
  
  #Add Text
  self.create_text(
   can_w // 2, 
   can_h // 2, 
   text=f"{self.text}: {int(self.value)}/{int(self.max_value)}",
   font=self.font,
  )
  
 def set_value(self, value):
  self.value = max(0, min(value, self.max_value))
  self.update_bar()
  
 def set_max_value(self, max_value, keep_ratio=True):
  if keep_ratio:
   pct = self.value / self.max_value if self.max_value > 0 else 0
   self.max_value = max_value
   self.value = pct * max_value
   
  else:
   self.max_value = max_value
   self.value = min(self.value, max_value)
   
  self.update_bar()

if __name__ == "__main__":
 root = Tk()
 root.state("zoomed")
 
 status_bar = StatusBar(
  root,
 )
 status_bar.pack()
 
 def heal():
  status_bar.set_value(status_bar.value + random.randint(1, 10))
  
 def damage():
  status_bar.set_value(status_bar.value - random.randint(1, 10))
  
 heal_btn = Button(root, text="Heal", command=heal)
 heal_btn.pack()
 
 dmg_btn = Button(root, text="Damage", command=damage)
 dmg_btn.pack()
 
 root.mainloop()
```

### Result
If you run the code, you should be able to decrease the health bar by clicking the damage button.

![1_SBwWFz2yt2uBIM-8mVjHvQ](https://github.com/user-attachments/assets/95274adc-5146-4b8b-8ae2-d564068d74e0)

And you should be able to increase the health bar by clicking the heal button.

![1_Ai39azuoW7IjO-s4KAFdig](https://github.com/user-attachments/assets/02c327c2-2bae-47b9-abdd-faaf8af39bfd)

***
## Other Bar Types
You don’t have to use this code only for health or mana. Try changing the text and color to create different kinds of game stats:

### Stamina
```
status_bar = StatusBar(
  root,
  text="Stamina",
  color="green",
 )
```
![1_Vie0L1vVSWi7waRgl26vVA](https://github.com/user-attachments/assets/285589fc-ec61-441a-97b9-e30fa1b9e3a3)

### Hunger
```
status_bar = StatusBar(
  root,
  text="Hunger",
  color="orange",
 )
```

![1_wxsYj6taZwHbZ105w8oMWQ](https://github.com/user-attachments/assets/61e5c779-82b6-4ea4-bbd6-868170553db0)

### Oxygen
```
status_bar = StatusBar(
  root,
  text="Oxygen",
  color="cyan",
 )
```

![1_SM8bLFPwJR08SQ_OuoNMEQ](https://github.com/user-attachments/assets/6300ec5c-b3e0-4867-a0ac-260ca55e8eee)

### Experience
```
status_bar = StatusBar(
  root,
  text="Experience",
  color="purple",
  value=75,
  max_value=200,
 )
```

![1_0bdUsyyJMC9XKbcTdE8lQA](https://github.com/user-attachments/assets/21987c0b-accf-4a91-bfe9-57c90d721ab2)

***
## Wrapping Up
And that’s it! You now have a reusable status bar you can use for health, mana, stamina, or any other game stat. Try playing with the text, colors, and values to create your own variations. In future tutorials we’ll build more themed and advanced bars, so stay tuned!