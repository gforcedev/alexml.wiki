# The Xml File

The xml file used consists of a ```<sprite>```, with ```<subsprite>```s within it.

Within the ```<subsprite>``` elements, there are different ```<animation>```s. Within these, there are ```<frame>``` elements.

### Comments
Comments can literally just be plaintext, as the interpreter only looks at the frame elements.
```xml
<subsprite path="sprite.png"> The head
....
</subsprite>
```

# Using AleXML
The class used is an ```AlexSprite```, which (indirectly) extends the libgdx actor, this means that, like a libgdx actor, it has useful methods:
  * setX()
  * setY()
  * setScaleX()
  * setScaleY()
  * setWidth()
  * setHeight()

You do ```stage.addActor(myAlexSprite)```. A really good tutorial on how to use scene2d can be found at [gamefromscratch](http://www.gamefromscratch.com/post/2015/01/06/LibGDX-Video-Tutorial-Scene2D-Actors-and-Actions.aspx)

# Advance Alex
For more advanced usage of aleXML visit [[Advanced Alex]] 