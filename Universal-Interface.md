
API
--------
`table help(string)`  
Get Help about an function  
######Arguments
1. string : the name of the function you need help with

######Returns  
1. table : an help like this


`table getMethods()`  
Lists all function of this peripheral
######Arguments:

######Returns:
1. table : An table filled with the names of all function

`nothing setMaxEnergyOutput(number)`  
Sets the maximum amount of energy that goes out
#####Arguments:
1. number : The new amount of maximum energy output
#####Returns:

`nothing setMaxEnergyInput(number)`  
Sets the maximum amount of energy that goes in
#####Arguments:
1. number : The new amount of maximum energy input
#####Returns:

`number getMaxEnergyOutput()`  
Returns the maximum amount of energy that goes out
#####Arguments:
#####Returns:
1. number : The current maximum amount of energy that goes out

`number getMaxEnergyInput()`  
Returns the maximum amount of energy that will goes in
#####Arguments:
#####Returns:
1. number : The current maximum amount of energy that comes in

`number getEnergyStored()`  
Returns the current amount of stored energy
#####Arguments:
#####Returns:
1. number : The current amount of stored energy

`number getMaxEnergyStored()`  
Return the maximum amount of energy that can be stored
#####Arguments:
#####Returns:
1. number : The maximum amount of energy that can be stored

`table getHeldStack()`  
Returns the current hold stack
#####Arguments:
#####Returns:
1. table : An table which holds informations about the item, or nil if no item is in inventory

`table pushStack(string, string)`  
Pushs the currently holded stack into an external inventory
#####Arguments:
1. string : The direction, where the items should be pushed(valid inputs: north, south, west, east, top, bottom)
2. string : Only used if you want to simulate that the item was push from an specific direction, if you don't simply insert this argument an empty string then it will use the real direction from where the items come(valid inputs: [an empty string], north, south, right, left, top, bottom)
#####Returns:
1. table : The stack if was sucessfull transfered into the inventory, otherwise nil

`table suckStack(string, string)`  
Pulls the first stack it gets from an inventory which stands on the given side into it's own inventory
#####Arguments:
1. string : The direction from where the items should be sucked(valid inputs: north,south west,east,top,bottom)
2. string : Only used if you want to simulate that the item was pulled from an specific direction, if you don't simply insert this argument an empty string then it will use the real direction from where the items come(valid inputs: [an empty string], north, south, right, left, top, bottom)
#####Returns:
1. table : The pulled stack, or nil if nothing canned be sucked

`nothing setAllowAutoInput(bool)`  
Sets if the Universal Interface allows that other blocks insert items
#####Arguments:
1. bool : The new value
#####Returns:

`bool isAutoInputAllowed()`  
Returns if the Universal Interface allows that other blocks insert items
#####Arguments:
#####Returns:
1. bool : True if it is allowed

`nothing setSideConfiguration(string, string)`  
Sets the IO configuration on a specific side
#####Arguments:
1. string : The side where the configuration should be changed(valid inputs: front, back, right, left, top, bottom)
2. string : The new configuration (valid inputs: neutral, universal, items, energy, fluids)
#####Returns:

`table getSideConfiguration()`  
Returns an table which contains the IO configuration
#####Arguments:
#####Returns:
1. table : A table which is in the format { "side" : "configuration" }
