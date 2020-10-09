### To test your mod at any time you need to setup a run configuration in your IDE.

In Eclipse IDE it will be as follows:
1. Click on _Run_ -> _Run configurations..._
2. In the open window choose _Java Application_. Right-click it and then _New configuration_
3. Type in the name of the configuration. (I'll choose: _Run_)
4. Set the _Main class_ to ``com.xaron.equilinoxmodded.Test``
5. In _Arguments_ tab, set _Working directory_ to the ``run`` folder by clicking on _Other:_ -> _Workspace..._

### In other editors it should be similar.

## Note:
### When you want to test your mod, you need to build it first by running ``gradlew jar`` in _CMD_ line or in your IDE.