1. Generate a new gradle project by running **``gradle init``** command in a folder of your choose.
   * Follow the instructions in the terminal typing in your project name and a source package name of your mod.
   * Example of the process and recommended settings are shown in the picture:

       ![](https://i.imgur.com/Jvox9Ee.png)

2. Create a new folder called ``run`` in the project directory.
3. Copy **``EquilinoxWindows - Modded.jar``** from the game's directory to the ``run`` folder.
4. Edit **``build.gradle``** file by adding:
   * **``implementation files('/run/EquilinoxWindows - Modded.jar')``** in the ``dependencies`` section.
   * **``jar { destinationDirectory = file('/run/mods')} ``** to the bottom of that file. 

   **``build.gradle``** file should look now like that:

   ![](https://i.imgur.com/vgEGQ1G.png)

5.  Open created gradle project in your IDE and you're good to go.