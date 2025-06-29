# TkScrollbar
Used to vertically and/or horizontally scroll content that's inside of other widgets.

![TkScrollbar ](https://github.com/user-attachments/assets/1db255dc-759e-4330-84f7-fce882ed3ab0)


***

## Creating a TkScrollbar
To create a TkScrollbar, you pass in the parent widget and any additional options.

```
w = TkScrollbar(parent, option)
```
***
## Scrolling with TkScrollbar
To make TkScrollbar control a scrollable widget you must:
1. Pass the widget's scroll method (**yview** or **xview**) to the scrollbar using the **command** parameter.

```
scrollbar = TkScrollbar(parent, command=canvas.yview)
```

2. Configure the widget to call the scrollbar's **set** method using **yscrollcommand** or **xscrollcommand**.

```
canvas.config(yscrollcommand=scrollbar.set)
```
***
## TkScrollbar Options
* animation: Determines the type of animation used. Valid options are "scroll", "shimmer", and "pulse". Default value is None.
* bg: Sets the scrollbar's track color. Default value is #DDDDDD.
* command: Links scrollbar to another widget for scrolling. Set it to the widget's yview or xview method. Default value is None.
* gradient_thumb: Determines scrollbar's thumb color when using animations. Pass in a list or tuple of at least 2 rgb colors.
* orient: Determines whether the scrollbar is vertical or horizontal. Default value is "vertical".
* thickness: Determines how wide or tall the scrollbar is. Default value is 12.
* thumb_color: Sets the scrollbar's thumb color. Default value is #888888.
* thumb_hover_color: Sets the scrollbar's thumb hover color. Default value is #666666.