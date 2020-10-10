To have an easy way of reading output of your code and help with debugging you can use a **`Logger`** class. Create an instance of this class with your mod's name and use its methods (Ex. _info_, _error_) to print some information to the console. The name passed into a constructor will become a prefix of the messages.

**Note:** Your `Logger` instance didn't need to be static and you're free to have multiple loggers.

**Note 2:**  **`Logger`** class is located in the **`com.xaron.equilinoxmodded.utils`** package.

_`new Logger(String messagePrefix)`_

_`Logger.info(String message)`_

![](https://i.imgur.com/BqvYGL7.png)