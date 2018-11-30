# Welcome to the Colonial Charter wiki! *still being worked on**
This focuses the workings of the mod, both as a guide to contributing and for reference. 

## Graphics

The most annoying aspect of moding has been trying to figure out the internal units and how the graphics get aligned. This is what I have found so far and seems to be working ok.

The basic unit is 32px with hr graphics 64px, this then gets scaled down to 32px, and the rest to come below:

### Factorio 3D perspective
If you're making 3D models in blender use an orthographic camera set to look down at 45deg. You can also transform any image by squashing it vertically and it will look like it's flat on the ground. 

The models should all have the sun casting a shadow from the left perpendicular to the camera direction, for the sun angle, idk, something around 45deg. I will adjust this if the shadow seems too long for the entity.

*ground plane: object properties > cycles setting > uncheck camera ray visibility, check shadow catcher*

*sunlamp: object data > size > set to 0 for a sharp shadow*

By toggling camera visibility you can render just the shadow separately. It's also important to disable any ambient lights to get a sharp shadow. In photoshop I will also paint the edges where the entity sits on the ground to add some realism. 

### Collision and selection boxes
So as the name suggests collision box is what allows your character to walk between two entitles even though they both touch. 
```
collision_box = {{-1.2, -1.2}, {1.2, 1.2}},
selection_box = {{-1.5, -1.5}, {1.5, 1.5}},
```
This is the setup for a basic 3x3 entity, such as an assembling machine. The alignment is done from the centre of the image, with the first set of coordinated describing the bottom right corner and the next set the top left.

When generating graphics make them at x2 resolution (1 unit is 64px) so they work for high res as well. Here are some useful grids to import into a finished image to help with figuring out the selection box alignment as well as pipe placement if the building takes liquids. 
 
![Even dimentinos](https://github.com/zinovic/ColonialCharter/blob/master/src_graphics/allignment/even%2064%20grid.png)

And for the [Odd dimentions](https://github.com/zinovic/ColonialCharter/blob/master/src_graphics/allignment/odd%2064%20grid.png)

*When adding to photoshop make sure the image is set to 100% scale!* 

You can add grid lines that show the centre of your image, then align the axis and count how many squares your graphic takes, sometimes you need to scale the graphic to make sure it fits. 

### Image alignment
Ok so that was the easy-ish part, now comes image alignment, after countless game reloads I think I have it figured out. 
```
width = 343,
height = 381,
shift = util.by_pixel(18, -47), 
scale = 0.5
```
We need to focus on this shit, which will be the same for the normal res image as the hr version gets scaled down. It's easiest if I just show an image and go from there. 

![image shift](https://github.com/zinovic/ColonialCharter/blob/master/src_graphics/allignment/coms-dish%20alignment%20example/coms-dish-alignment.png)

The numbers to focus on are a bit hard to read in blue, basically, you need to figure out the centre of the image and the footprint you want the entity to have, then where you want the centre to end up and measure the distance travelled. For whatever reason, down is negative and left is positive. 

Here is another example, figuring out the shift for the shadow. 

![shadow shift](https://github.com/zinovic/ColonialCharter/blob/master/src_graphics/allignment/coms-dish%20alignment%20example/coms-dish-shadow-alignment.png)

I imported the alignment which has the footprint outlined in pink then moved it into place and measured from the image centre. 

*view > new guides layout … > rows x2 columns x2* 

In photoshop use this to setup nice guides which indicate the centre of the image

### Animation

This stuff is fairly self-explanatory, the only quirk is figuring out working visualisations (which I am still figuring out).

To generate sprite sheets use [this](https://github.com/bogdanrybak/spritesheet-generator) script. Make sure your frames are in the animation timeline, you can generate the animation frames quickly form the layers in your image. 


### Questions?

Post an issue or message me and we'll work it out!

