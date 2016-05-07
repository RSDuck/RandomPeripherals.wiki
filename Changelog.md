* 1.5 Beta 1
  * Added the Interdimensional File Synchroninator
  * Added the generation of icon maps
  * Fixed issue #9
* 1.4d
  * Projected transparent blocks render with transparency
  * Hologram Projector can't be placed down if there is not one block space above them
  * Partly fixed(probably that which was my fault) asiekierka/Computronics#160
  * Maybe something I don't remember but I think that is everything
* 1.4c
  * Fixed crashes becauese recursive peripheral detaching when breaking to one of two UIs which stand together UIs only recognise attached peripheral when breaking and replacing them
  * Startup crashes on servers
  * Increased the performance of hologram projectors(they are using now display lists!)
  * The hologram touch events includes now also informations where the hologram projectors is located
  * Fixed that UIs only recognise neighbor peripheral when breaking and replacing them
  * Added the method `setBlockMeta` to the Hologram Projector. It can be used to set a block and it's metadata with one function
* 1.4b
  * Bug fixes
  * The hologram can now be rotated
* 1.4 "Falco"
  * Added the hologram projector
  * The side where the front of an Universal Interface has now a special texture
  * The Universal Interface can now be used to wrap peripherals just like a Computer
  * `/iname` or `/itemname` can be used to retrieve informations about the item that the player is currently holding
  * Countless bugfixes
  * The UI can fill or drain an exact amount of fluid into an inventory
  * You can get informations about what fluid is currently in the UI
  * The energy output and input can be regulated for each side individually.
  * You can add in the config blocks. Every block you add can be used as a peripheral where you can read the NBT data
* 1.3
  * Added an help system. For more infos simply call the functions `help("getMethods")` and `help("help")`
  * Lots of internal changes how peripherals work
  * All functions who used before an number for direction declaration use now an string(e.g. north, south)
  * Added the Dispenser Turtle which can dispense items
  * Fixed some bugs who exits since the mod exits
* 1.3b
  * Fixed startup crash on servers