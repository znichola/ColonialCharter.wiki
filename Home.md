# Welcome to the Colonial Charter wiki! *still being worked on**

# Contributing 

This is where to start if you want to contribute to the mod. 

## Graphics

The most annoying aspect of moding has been trying to figure out the internal units and how the graphics get aligned. This is what I have found so far and seems to be working: 

The basic unit is 32px with hr graphics 64px, this then gets scaled down to 32px. 

### collision and selection boxes
So as the name suggests collision box is what allows your character to walk between two entitles even though they both touch. 
```
collision_box = {{-1.2, -1.2}, {1.2, 1.2}},
selection_box = {{-1.5, -1.5}, {1.5, 1.5}},
```
This is the setup for a basic 3x3 entity, such as an assembling machine. The alignment is done from the centre of the image, with the first set of coordinated describing the bottom right corner and the next set the top left.

When generating graphics I will make them at x2 resolution (1 unit is 64px) so they work for high res as well also try make the dimensions even so they can easily get divided by two. Here are some useful grids to import into a finished image to help with figuring out the selection box alignment as well as pip placement if the building takes liquids. 
[Even dimentions](https://github.com/zinovic/ColonialCharter/blob/master/src_graphics/allignment/even%2064%20grid.png)
[Odd dimentions](https://github.com/zinovic/ColonialCharter/blob/master/src_graphics/allignment/odd%2064%20grid.png)

Ok so that's the easy-ish part, now comes the image alignment, after countless game reloads I think I have it figured out. 
```
width = 343,
height = 381,
frame_count = 5,
line_length = 5,
animation_speed = 1 / 30,
shift = util.by_pixel(18, -47), 
scale = 0.5\