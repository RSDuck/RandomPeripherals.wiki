The Interdimensional File Synchroninator is a item which can be mounted like a Floppy Disk. All files in a special directory located at *[Minecraft run directory]/CCSyncWithItem* can be accessed. 
Also Random Peripherals dumps the item(and block) icons rendered to multiple files into a sub directory of *CCSyncWithItem* called *imageMaps*. Additionally there is a JSON file which contains informations where which item is located.

The JSON file is structed as followed:
    
    {
     "iconMap": [
      {
       "filename": [The map which is decribed here],
       "stacksOnImage": [
        {
         "name": [The ID Name of the item],
         "damage": [The damage(also called meta) value of the item],
         "iconPositionX": [The X Position where the stack is located on the image],
         "iconPositionY": [Self explanatory]
        },
        {
         ...
        }
       ]
      }, 
      {
       ...
      }
     ]
    }