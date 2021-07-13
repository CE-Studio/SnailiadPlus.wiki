# Building a room
Where Flash Snailiad requires Tiled map files to be run through a python script or imported with no extra modding, maps in Unity Snailiad are created in the game itself using Unity's built-in tilemap editor.
***
### Getting started
To built a room, you first need access to the Tile Palette. This can be found under `Window > 2D > Tile Palette`. It holds the current active tilemap, shows which layer of the map you're editing, and offers a selection of Tiled-like tools with which to build.

![This is what the window should look like](https://cdn.discordapp.com/attachments/628770714157318154/864597347949608990/unknown.png)

To draw tiles into the world, select the paintbrush, rectangle fill, or paint bucket tools. To move parts of the world around, use the cursor tool to select a rectangle area and use the four arrow tool to drag it around.
By default, ONLY the ground tilemap has collision! The different layers are drawn from bottom to top as seen under the Grid.

![As an example](https://cdn.discordapp.com/attachments/628770714157318154/864599051960844308/unknown.png)
***
### Adding new tiles
Replacing a tilemap image is easy (there are still things to worry about, though. Refer to the "Adding new assets" page for details). Adjusting the tile divisions and collision is a different story.
To add new tiles, re-slice an image, rename tiles, etc. you'll need access to the Sprite Editor window, found under `Window > 2D > Sprite Editor`. By default, your editing mode is set to "Sprite Editor." Here, you can draw and tune quick bounding boxes that'll house each tile. To streamline the process, though, there's a "Slice" dropdown in the top left. For best effect, change the type to "Grid By Cell Size," set the size to 16x16, and click Slice. This will automatically create 16x16 bounding boxes around every part of the tilemap with a drawn pixel in it. By default, it will ignore completely empty squares. If you don't want that, check "Keep Empty Rects" before slicing. The slicing process will also reset custom tile names if you're not careful! If you don't want this to happen, change the method from "Delete Existing" to "Smart" or "Safe" before slicing.

When first imported, a new tilemap image may have weird auto-generated collision if it's lacking a completely- or near-completely-square shape (left). To fix this, or create your own collision shapes, open the master tilemap image in the Sprite Editor, flip your editing mode to "Custom Physics Shape," select the tile of interest, keep Snap on to remain pixel-perfect, and draw and adjust a new collision box with your mouse (right).

![Like so (seen with lime lines)](https://cdn.discordapp.com/attachments/755473137730322610/861774190272184340/unknown.png) ![Like so](https://cdn.discordapp.com/attachments/628770714157318154/864600532952809522/unknown.png)
***
### Making rooms act correctly
Every room needs a trigger spanning its whole surface that'll activate it upon contact. Activating a room tells every other room to unload, enables every entity inside it, and gives the camera new bounds to restrict itself to.

![An example (The trigger's bounds are marked by the green outline around the room's perimeter)](https://cdn.discordapp.com/attachments/628770714157318154/864605197627949056/unknown.png)

To keep things neat, every room trigger is kept as a child of an empty Room Triggers object. Likewise, all objects a room holds are children of the room trigger. When activating or deactivating objects, a trigger will only affect objects parented to it.

![](https://cdn.discordapp.com/attachments/628770714157318154/864606480798580806/unknown.png)

Room triggers can be found under the folder `Assets > Resources > Objects`. When placing one, make sure it's centered on the room you want it to associate with. If the room is bigger than 25x15, seek out the trigger's BoxCollider2D component in the Inspector window and adjust its size to match. The collider's size should be the room's dimensions minus 0.5 on each side. Lastly, ensure the trigger is parented to the master Room Triggers object. This is mainly to keep things neat, but some assets might inquire about the master object if they need to.
***
### Populating your rooms
Much like room triggers, everything you need to fill your rooms can be found under `Assets > Resources > Objects`. Placing them is easier; most objects don't require component-modifying. For ones that do, though, refer to the "Objects" page. To ensure they behave properly, make sure they're parented to the corresponding trigger.

![](https://cdn.discordapp.com/attachments/628770714157318154/864615430429474836/unknown.png)

Note: When not parented to anything, an object's coordinates under its Transform component are relative to the world's origin. When parented, however, these values change accordingly to be relative to the parent's origin.