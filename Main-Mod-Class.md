The core of every mod is a main class with **``@Mod(MODNAME)``** annotation.

To start, create a new java class in your project's source package. It can be named the same as the mod. Then add a **``@Mod(MODNAME)``** annotation on top of this class specifying a name of your mod (Remember to import **``com.xaron.equilinoxmodded.framework``** package in the file). 

This is all you need to register your mod to the mod loader.

![](https://i.imgur.com/DBFlJfE.png)