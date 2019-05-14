
### Setting up an IDE
#### Prephase:
It is recommended to use IntelliJ over Eclipse, as Eclipse is considered an outdated IDE, with intelliJ having both more and better features. It will likely be a lot easier to learn and use IntelliJ, even if you used a bit of Eclipse in High School. If you're going to be asking questions in #modding (in the official Slay the Spire Discord, a link to which you can find [here](https://www.megacrit.com/)), while most people use, and therefore can help with IntelliJ issues, the same can't be said for Eclipse. 

Finally, as with all sections of the guide, it is recommended that you also look at the [BaseMod wiki](https://github.com/daviscook477/BaseMod/wiki/) in case you need more information. Keep in mind that it will show you how to start and use a brand new modding environemnt, rather than using the Default Base. In this case, the appropriate page is [this.](https://github.com/daviscook477/BaseMod/wiki/IntelliJ-Environment-Setup)

#### Setting up IntelliJ
1. [Download the free, community edition here.](https://www.jetbrains.com/idea/download/)
2.  Run the installer and follow the wizard steps.

### Download the Default Mod Repository
Download this repository as a zip.

![](https://i.imgur.com/WnDw5GY.png)

*Do not clone or fork unless you really want to go through the hassle of changing git things later.*
*That is, unless you're using the quick-start uncommented branch.*

Unzip where you want to set up your dev environment. I would 
### highly
 recommend getting a dedicated modding/coding folder rather than using your desktop or so. If you want to make a mod, you will end up needing to have dedicated folders for art files, your own code, other mods' source code, etc.

### Import Project Into an IDE
Once you start IntelliJ press Import Project

![](https://i.imgur.com/tmHESGB.png)

And select the Default folder you downloaded in the previous step.

![](https://i.imgur.com/RgBwcEC.png)

Select Maven -> press next until your project is built.
If it cannot find any projects, tick this box and try pressing next again.

![](https://i.imgur.com/CmQqzUS.png)

### Adding Dependencies
Click on the Maven tab (not "Project!") on the right of the editor. If you do not have a Maven tab, double-tap Shift to open the intelliJ search (your best friend!) and type "Maven" - you'll find it there. Alternatively, it's in `View -> Tool Windows -> Maven Projects`.

Right click on the DefaultMod project and press Jump to Sources. Alternativelly, click it and press F4.

![](https://i.imgur.com/5V6h5fJ.png)

This should open your pom.xml (Look at the top and double-check that that's the file opened).

![](https://i.imgur.com/IQh9WS6.png)

You will need a 3 other mods in order to be able to build this/your mod:
BaseMod, ModTheSpire, and (for this mod specifically but it's a great utility for everyone:)  StSlib
These are known as dependencies.

Subscribe to all there of these mods on the Steam Workshop. The locations to their `.jar` files are as follows:

- Mod the Spire: `Steam\steamapps\workshop\content\646570\1605060445`
- BaseMod: `Steam\steamapps\workshop\content\646570\1605833019`
- StSlib: `Steam\steamapps\workshop\content\646570\1609158507`

The final dependency you will need is the actual game. There is a file called `desktop-1.0.jar` located where your game is installed.

> ModTheSpire and BaseMod only support the main branch of the game (i.e. not the beta branch).

#### In the top of your pom.xml file:
Name your mod a nice name change the steam path to correctly reflect your steamapps location.
Scroll down and check all the locations of the dependencies to make sure they point to existing files.

Click the refresh icon to load your dependencies from the pom.xml into your project.

![](https://i.imgur.com/rK9uBla.png)

(If it asks you, just enable auto-import).

You are not ready to read the Default's code!
Proceed to [Step 2: Setting up the Default Mod for Packaging!](https://github.com/Gremious/StS-DefaultModBase/wiki/Step-2:-Setting-up-the-Default-Mod-for-Packaging)