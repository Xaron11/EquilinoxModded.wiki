### Mod Resources
**Mod resources** are all of the assets of your mod such as 3D models and entity blueprints. 3D models must in an `.obj` format which is supported by many 3D Modeling Tools (e.g. Blender, Autodesk 3ds Max). They can be also exported with `.mtl` files which are used to specify the material color of an entity. (`.mtl` files must have the same names as corresponding `.obj` files). One entity can have multiple model files added as `SubBlueprints` which can be used as plant growth stages etc.

### Project Structure
Your mod's project structure should look like this:
* _Project Directory_:
   * **src**
      * **main**
         * **java**
            * _Mod Package_ (Ex. `com.author.mod`)
               * _Mod Files_ (`.java`)
         * **resources**
            * **res**
               * **entities**
                  * _Entity Blueprints_ (`.txt`)
               * **models**
                  * _Entity Models_ (`.obj` and `.mtl`)

**Important: The names of folders in bold should be spelled exactly like shown.**

**For example:**

![](https://i.imgur.com/oZYH2s7.png)

### Resource Paths
Directory paths to the resources are relative to the **res** folder or to the specific subfolders: **entities** and **models** in different cases:
 * When adding `SubBlueprint` to an entity the path is relative to the **models** folder.<br>
   For example: 
      * **_grass_** corresponds to the path: _src/main/java/resources/res/models/grass_
      * **_plants/grass_** corresponds to the path: _src/main/java/resources/res/models/plants/grass_
 * When generating a blueprint file with `BlueprintGenerator` the path is relative to the **entities** folder.<br>
   For example:
      * **_grass_** corresponds to the path: _src/main/java/resources/res/entities/grass_
      * **_plants/grass_** corresponds to the path: _src/main/java/resources/res/entities/plants/grass_
