### Components
Components are all of the behaviours that can be added to custom entities. Many of the components are being still in development or hasn't been tested yet. 
Components are added to the entity in a `getComponents()` method of entity's blueprint class.

### InformationComponent
The most important component is an **`InformationComponentGen`**. It adds to an entity the following features: _name_, _description_, _shop price_, _dp generation_, _range_, and _sound_. The name and description are created using **`GameText`** class. You can learn how to use it in the [GameText section](gametext).

_new InformationComponentGen(int nameId, int descriptionId, int price, int dpPerMin, int range, String sound)_

![](https://i.imgur.com/1gjfpV7.png)

**Note**: All of the components are the inherited classes of **`ComponentGen`** and are located inside a **`com.xaron.equilinoxmodded.framework.blueprintgen.components`** package.