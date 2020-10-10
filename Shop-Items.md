Adding entities to the shop is as simple as using `GameRegistry.registerShopItem()` method in the **`InitializationEvent`** after registering an entity, giving a shop category and the registry name of that entity.

_GameRegistry.registerShopItem(Shop shopCategory, String registryName)_

![](https://i.imgur.com/YkzmC3T.png)

**Note**: An entity needs to have an **`InformationComponent`** added to be displayed in the shop. That component is explained [here](components).