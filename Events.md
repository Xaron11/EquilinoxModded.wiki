### EventHandler
**`@EventHandler`** annotation is used to subscribe to game events. To execute code when chosen event was triggered, you need to create a new method in the main class of your mod with that annotation (name of the method doesn't matter). You specify a type of the event as argument to that method. You can then use a passed value of that argument in your code.

###  InitializationEvent
**`InitializationEvent`** is a type of the event that fires when game starts and everything is being initialized. Here you can register your entities e.g. plants, animals and tasks. **`InitializationEvent`** doesn't have any special properties at the moment.

**Note:** All classes related to events (also all event types) are located in **`com.xaron.equilinoxmodded.framework.events`** package.

_`@EventHandler`_<br />
_`public void methodName(Event event) {`_

_`}`_

![](https://i.imgur.com/EAAfbsd.png)