### BlueprintGen Class
**`BlueprintGen`** class can be extended to make a blueprint for an entity with unique attributes and a custom 3D model.
In the constructor of the extended class you can set a properties of that entity such as size or classification using **`this`** keyword.

![](https://i.imgur.com/LMfqHSZ.png)

You can attach a 3D model to your entity using **`SubBlueprintGens`**. Entity can have multiple **`SubBlueprintGens`** added by returning an array of them in inherited `getSubBlueprints()` method. **`SubBlueprintGens`** are made by a **`ModelGenerator`** passing to `generate()` method a path to the entity's model files. You can get more information about mod resources [here](resources).

_`ModelGenerator.generate(String modelFile)`_

![](https://i.imgur.com/7TZjCBO.png)

Optionally you can also add components to your entity in `getComponents()` method. All components are located in the **`com.xaron.equilinoxmodded.framework.blueprintgen.components`** package.

**Note**: All of blueprint generation stuff is located in the **`com.xaron.equilinoxmodded.framework.blueprintgen`** package.