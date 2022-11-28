Welcome to the tileGraphics wiki!

how-to tileGraphics

---note that this is a very basic graphics program, it's not designed to do anything too intensive. its purpose is to speed up the development of simple games by having basic, but powerful commands---

basic stuff
first import tileGraphics

`import tileGraphics`

then create a screen

`graphicsObject=tileGraphics.graphics(15,10)`

this will initialize a new tile based screen of width 15 and height of 10
tileGraphics automatically scales this screen to be the maximum size which will fit that ratio onto the size of the display

to change the name of the window use this:

`graphicsObject.setName("window name")`

to change the icon of the window use this:

`graphicsObject.setIcon("icon.png")`

in order to specify a smaller screen use this:

`graphicsObjct=tileGraphics.graphics(15,10,roughSize=800)`

this will limit the maximum size of the width and height to be 800 pixels

you can also limit the window to a certain percentage of the available screen

`graphicsObject=tileGraphics.graphics(15,10,roughPercent=.6)`

this will limit the window to 60% of the screen size

now that we have a screen let's draw some stuff
to draw a single tile we can do it one of two ways, both using the put() command
first, let's just use a simple RGB tuple to set the coordinate x=2 y=1 to magenta

`graphicsObject.put(2,1,(255,0,255))`

the other way involves the colorPallete class
we don't need to directly create a new palette, as the default palette was created when the screen was created
all that the colorPallete does is store a selection of colors
the default palette is initialized with the following RGB tuples in this order
(0, 0, 0), (0, 0, 255), (0, 255, 0), (0, 255, 255), (255, 0, 0), (255, 0, 255), (255, 255, 0), (255, 255, 255)
as we can see magenta is at index 5 in this list, therefore the put command would be

`graphicsObject.put(2,1,5)`

you can also add colors to the palette on the fly like this

`graphicsObject.palette.add((100,100,100))`

once you have drawn the object to the screen you need to update the display in order for the changes to be visible

`graphicsObject.update()`

when creating the screen, you can specify tileGraphics to create a fullscreen environment, instead of a windowed one. you don't have to write any of the code differently for fullscreen, tileGraphics handles all scaling in the background
to make a fullscreen use this bool

`graphicsObject=tileGraphics.graphics(15,10,fullScreen=True)`

really quickly lets show how to start the screen with a different pallete other than standard

`tempPalette=tileGraphics.colorPalette((0,0,0),(100,100,100),(200,200,200))
graphicsObject=tileGraphics.graphics(15,10,palette=tempPalette)`

lets talk about some more advanced usage of the put command and its related commands.

firstly, a larger area can be specified when using the put command, to specify more than one tile
this can be done by varying the width and height of the area effected

`graphicsObject.put(2,1,5,width=3,height=2)`

this will set 6 total tiles to magenta
tileGraphics also keeps tracks of all tiles which have been colored by a put command and they are stored in a matrix
this matrix can be accessed directly by using

`graphicsObject.matrix`

or indirectly by using

`graphicsObject.get(x,y)`

and if you ever need to redraw the contents of the matrix onto the screen, use

`graphicsObject.redraw()`

to fill the screen with a certain color (in this example, magenta) use the fill command

`graphicsObject.fill(5)`

using these commands you can create some fairly basic games, things like tetris and such which only require rectangles. but theres alot more to tileGraphics
there are also some quality of life things that make it easier to debug like the outline command
the outline command creates an outline around all the tiles on the screen

`graphicsObject.outline(7)`

the above command creates a white outline

the x and y coordinate as well as width and height of the outlined area can be modified as well

`graphicsObject.outline(7,x=1,y=2,width=3,height=4)`

the highlight command works in a similar fashion but instead of outlining all tiles in the selected area, a box is drawn around the selected area.
by default the width and the height of the drawn box will be one tile
here the tile at coordinate x=3 y=2 is being highlighted with a magenta box

`graphicsObject.highlight(5,3,2)`

here the tiles from x=3-5 and y=2-3 are being highlighted with a magenta box

`graphicsObject.highlight(5,3,2,width=3,height=2)`

the width of the lines used can also be adjusted

`graphicsObject.highlight(5,3,2,lineWidth=10)`

now let's talk about input
to get input from the mouse buttons use the command

`graphicsObject.checkClick()`

this will return true if the left mouse button is pressed
the other mouse buttons can be specified by changing the button input (0=left mouse button 1=middle mouse button 2=right mouse button)

`graphicsObject.checkClick(button=2)`

to get the mouse position there are two ways
the first returns which tile the mouse is over

`position=graphicsObject.mouseTile()`

the second returns what pixel the mouse is over

`position=graphicsObject.mouse()`

to get input from the keyboard we have to specify which key to check, to do this use the key lookup table

`key=tileGraphics.keycodes["w"]`

then check the selected key

`graphicsObject.checkKey(key)`

this can be done in a bit more of a streamlined way like this

`graphicsObject.checkKey(tileGraphics.keycodes["w"])`

now let's talk about the fun stuff, sprites
one of my favorite parts about tileGraphics is how easy it is to create and work with sprites
to create a sprite, simply specify the graphics object being used as well as the picture file to use

`sprite=tileGraphics.sprite(graphicsObject,"sprite.png")`

the sprite will always be scaled to the size of 1 tile, to get around this sizeSprites must be used but we will get to that later

to specify the folder which the sprite is in you can do it one of two ways:

`sprite=tileGraphics.sprite(graphicsObject,"imageFolder\\sprite.png")
sprite=tileGraphics.sprite(graphicsObject,"sprite.png",folder="imageFolder")`

if you want to add transparency to the sprite, simply specify which color is the color used in the image for transparency. in this example white was used as the transparent color

`sprite=tileGraphics.sprite(graphicsObject,"sprite.png",backgroundColor=(255,255,255)`

backgroundColor can be used when creating sprite managers as well as complex sprites and complex sprite managers.
here we are placing the sprite on the screen at the coordinates x=3 y=4

`graphicsObject.putSprite(sprite,3,4)`

sprites can also be put at decimal coordinates to achieve fluid motion between tiles:

`graphicsObject.putSprite(sprite,3.5,4)`

to remove a sprite from the screen use the removeSprite command

`graphicsObject.removeSprite(3.5,4)`

this will draw the tiles underneath the sprite onto the screen using the color data from the matrix

sprite managers are a great way to let tileGraphics handle large amounts of sprites for you
lets say you have a folder "imageFolder" with all your sprites in it
first create a spriteManager from the imageFolder

`sprtmng=tileGraphics.spriteManager(graphicsObject,"imageFolder")`

now lets say you want to get the sprite from "enemy.png"

`sprtmng.get("enemy.png")`

if no file ending is present ".png" is assumed so this would also work in this example:

`sprtmng.get("enemy")`

there is more than one kind of sprite in tileGraphics, the next easiest to understand is a sizeSprite
a sizeSprite is a sprite which covers a certain width and height in tiles, allowing for sprites which are larger or even smaller than normal sprites which occupy one tile
to initialize a sizeSprite, simply specify the graphics object, image name, width, and height

`ssprt=tileGraphics.sizeSprite(graphicsObject,"bigImage.png",3,2)`

this will create a sprite 3 tiles wide and 2 tiles tall
decimal widths and heights are also allowed.

now let's talk about complex sprites. these are a bit weird but they can be useful in cases where non rectangular sprites are required
complex sprites are simply a way of constructing larger sprites out of a bunch of smaller sprites
from a file point of view, complex sprites are composed of two things: the sprites images and the .cplx file
the .cplx file simply tells tileGraphics what images compose the complex sprite and where they are located in the sprite

an example of what the contents of a .cplx file would be:

`enemy-top-left.png 0 0

enemy-top-right.png 1 0

enemy-bottom-left.png 0 1

enemy-bottom-right.png 1 1`

this describes a complex sprite with a width of 2 tiles and a height of 2 tiles
(also the same image can be refrenced more than once in the same .cplx file, this can help slim some complexSprites down if they are very large but not very complicated)
all sprite files and the cplx file must be in the same directory
to put a complex sprite on the screen first create the complex sprite, then put it on the screen (in this example sprite is placed such that enemy-top-left.png will be at x=3 y=2

`cplxsprite=tileGraphics.complexSprite(graphicsObject,"imageFolder")`
`graphicsObject.putComplexSprite(3,2,cplxsprite)`

similar to sprites, complex sprites can be removed from the screen, however, the complex sprite object must be given, due to the nonrectangular nature of complex sprites

`graphicsObject.removeComplexSprite(3,2,cplxsprite)`

a complexSpriteManager can also be created from a single directory. to do this put all images and cplx files in the same directory (this works because complexSprites are loaded from the .cplx files)
in this case all complex sprite files are in the folder named "complex"

`cplxmng=tileGraphics.complexSpriteManager(graphicsObject,"complex")`

note that because the complexSpriteManager is constructed based on the .cplx files, when referencing a sprite contained within the manager use the name of the .cplx files instead of any of the images
for example, let's say that one of the files contained within the directory "complex" is "enemy.cplx"
to put this on the screen we can simply say

`graphicsObject.putComplexSprite(3,2,cplxmng.get("enemy"))`

while you're here I'm gonna mention that text boxes are in tileGraphics, but they are not very well implemented, I'm still working on ironing out the implementation, as I'm still not quite sure how I want them to work so anything that you make using text boxes might break in future releases of tileGraphics but one of the things I try to maintain with this project is backwards compatibility.