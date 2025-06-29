# TkScrollbar
Used to vertically and/or horizontally scroll content that's inside of other widgets.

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