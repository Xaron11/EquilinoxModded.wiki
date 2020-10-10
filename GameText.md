Game Texts are mainly used for adding names and descriptions to the game. They are created using `GameRegistry.addGameText()`. Text IDs are generated automatically and then you can obtain them by `gameText.getId()` method. 

I recommend instantiating them as _public_, _static_ and _final_ in a main mod class, for them to be referenced in all of the needed places and also having them in a one location if you would need to do some changes.

_GameRegistry.addGameText(String text)_

For example:

![](https://i.imgur.com/kxIQC5c.png)