In the config file is a option named `autoWrappedPeripherals`. When a block ID is added to this list the NBT data of the block can be read by calling the method `readNBT` which returns a table which contains the NBT data. When `*` is added to the list every block with TileEntity can be used as peripheral.

With this configuration the furnace and the beacon can be used as peripheral:

    S:autoWrappedPeripherals <
        minecraft:furnace
        minecraft:beacon
     >
