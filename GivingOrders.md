### Repeat command

![](https://github.com/EvolutionRTS/Evolution-RTS/blob/master/LuaUI/Images/commands/states/repeat_off.png)
![](https://github.com/EvolutionRTS/Evolution-RTS/blob/master/LuaUI/Images/commands/states/repeat_on.png)

Repeat commands will cause the selected unit to repeat it's given orders over and over until it dies. This is *extremely* useful for factories, so that you can set up your build queue and have the factory continually producing units with no further input from you which prevents you from building up excess metal and wasting it. You can enable/disable repeat by pressing `Q`.

Repeat commands can also be useful for engineers. For example you can give a repeat commands to an engineer and have him build all of your base structures then anytime one of those structures is destroyed the engineer will go back and rebuild the structure without being told by you.

### Line orders

![](https://github.com/EvolutionRTS/Evolution-RTS/blob/master/LuaUI/Images/commands/Bold/move.png) ![](https://github.com/EvolutionRTS/Evolution-RTS/blob/master/LuaUI/Images/commands/Bold/fight.png)

When giving a move or fight order to your units, try holding the right mouse button and drag rather than simply right clicking. This allows units to follow a custom formation defined by the line you draw.

### Fight command

![](https://github.com/EvolutionRTS/Evolution-RTS/blob/master/LuaUI/Images/commands/Bold/fight.png)

The fight command is the equivalent of the attack move command in other RTS games. Units on a fight command will stop to attack any enemy they come across. To give a fight command to your units press the `F` key or click the fight button in the orders panel, then left click on the destination or hold the left mouse button and drag to give a custom formation.

### Attack command

![](https://github.com/EvolutionRTS/Evolution-RTS/blob/master/LuaUI/Images/commands/Bold/attack.png)

You can force your units to attack the ground. This is often used to make artillery or bombers bombard an area or to force units to fire at targets they normally would not. To do so, press the `A` key or click the attack button in the orders panel, then left click on that dirt patch you hate so much. Be careful not to confuse this with the fight command, you do not want to see your units shooting at the ground while being pummeled by enemy units.

### Order queue

If you give an order while holding `Shift` it will get queued up after the orders you already gave to that unit. Holding `Space` instead places the order to the front of the queue which makes the unit abandon whatever it's doing and execute your order immediately and then return to its previous duties. You can even hold `Shift` and `Space` at the same time which will allow you to place orders in the middle of the queue.

### Making blocks of buildings

When placing a building you can hold `Shift` to place several in a line. While doing that use `X` and `Z` to change the spacing between the buildings. 
![](https://raw.githubusercontent.com/wiki/EvolutionRTS/Evolution-RTS/images/building-line.jpg)

Holding 'SHIFT' and `ALT` will allow you to queue up a rectangular block of buildings.
![](https://raw.githubusercontent.com/wiki/EvolutionRTS/Evolution-RTS/images/block-of-buildings.jpg)

Holding 'SHIFT' and 'CTRL' will allow you to surround a unit with your selected building.
![](https://raw.githubusercontent.com/wiki/EvolutionRTS/Evolution-RTS/images/building-surround.jpg)

### CTRL move

Holding the `CTRL` key while giving a move/fight command causes the units to move at the speed of the slowest unit in the group. Ideally the best way to use this command is with a line move or a line fight order. This way you can ensure that your entire army reaches the front lines at the same time as opposed to coming in piecemeal, one by one.