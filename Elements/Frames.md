# Frames
```<frame>```s are the main of the file. Found in ```<animation>``` elements, they contain the actual data for the rendering of the sprite. Each ```<frame>``` contains the rectangular section of the image to be drawn, as well as the internal coordinates to draw it at. (The AlexSprite itself as internal coordinates that the subsprites are positioned at, so that the whole AlexSprite can be drawn on the game screen in one line of code).

## Attributes
```x```, ```y```, ```width```, ```height``` - The x, y, width and height on the image of the rectangular section to be drawn. You can get the values for these by selecting the section of the image you want in paint.net, and seeing the values on the info bar at the bottom. (The x and y are for the top left of the quadrilateral you are drawing)

```drawx```, ```drawy``` - The internal coordinates for where the subsprite should be drawn within the AlexSprite for this particular frame of the animation. (The x and y are for where the bottom left corner of the animation will be drawn)

## Example
```xml
<frame x="0" y="0" width="100" height="100" drawx="10" drawy="10"> </frame>