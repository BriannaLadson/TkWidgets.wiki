# TkSkillWeb
A visual chart that shows multiple skill values as points connected on a polygon, making it easy to compare them at a glance.

![Skill Web Wiki Gif](https://github.com/user-attachments/assets/7254c987-42eb-45e9-9b22-4fc6b1d320f1)


***
## Creating a TkSkillWeb
To create a TkSkillWeb, you pass in the parent widget, a skills dictionary, and any additional options.

The skills dictionary requires at least 3 items. The key is the name of the skill and the value is the skill level.

```
skills = {
     "Strength": 25,
     "Intelligence": 50,
     "Agility": 75,
}

w = TkSkillWeb(parent, skills, option)
```
***
## TkSkillWeb Options
* **bg**: The color of the canvas that the skill web is drawn onto. Default color is white. Valid values include hex colors and color names as strings.
* **fill_color**: The color of the web. Default color is black. Valid values include hex colors and color names as strings.
* **inner_radius**: Controls how close to the center a skill value of 0 appears. Default value is 50.
* **label_color**: The color of the skill names. Default color is black. Valid values include hex colors and color names as strings.
* **label_font**: The font of the skill names. Default value is ("Arial", 10).
* **label_offset**: How far away the skill names are drawn from the skill web. Default value is 20.
* **layers**: The number of lines that are drawn inside of the skill web. Default value is 5.
* **outline_color**: The color of the lines that make up the skill web. Default color is black. Valid values include hex colors and color names as strings.
* **outer_radius**: Controls the overall size of the skill web. Default value is 200.
* **point_color**: The color of the points (circles) on the skill web. Default color is black. Valid values include hex colors and color names as strings.