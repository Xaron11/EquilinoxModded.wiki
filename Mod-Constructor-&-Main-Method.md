### Mod Constructor
To execute code when a mod is loaded to the game, `constructor` of the mod's class is used.

![](https://i.imgur.com/pShqyS2.png)

### Main Method
Some of the actions such as generating custom entities files have to be done only once before building your mod and not every time a game runs. Because of that we need to use java's static **``main``** method in the mod class to perform these tasks after compiling code in IDE.

![](https://i.imgur.com/OPV41pm.png)