## Setting Up Your Development Environment

### Download the Default Mod Repository
Download this repository as a zip. Unzip where you want to set up your dev environment.

![](https://i.imgur.com/WnDw5GY.png)

*Do not clone or fork unless you really want to go through the hassle of changing git things later*

### Adding Dependencies
You will need a 3 other mods in order to be able to build this/your mod:
BaseMod, ModTheSpire, and (for this mod specifically but it's a great utility for everyone:)  StSlib

Download the latest release `.jar` for each project or subscribe to them on the Steam Workshop. If you're using workshop mods, the mod locations are as follows:

- Mod the Spire: `Steam\steamapps\workshop\content\646570\1605060445`
- BaseMod: `Steam\steamapps\workshop\content\646570\1605833019`
- StSlib: `Steam\steamapps\workshop\content\646570\1609158507`

The final dependency you will need is the actual game. There is a file called `desktop-1.0.jar` located where your game is installed.

> ModTheSpire and BaseMod only support the main branch of the game (i.e. not the beta branch).


### Import Project Into an IDE
This set up should be IDE agnostic (i.e. you can use whatever IDE you like). Here are steps for importing your project into the more popular IDE

**IntelliJ**

*File -> Import -> Select theDefault folder or your own mod that follows the structure of the theDefault -> Select Maven -> Press next until your project is built*.

Click on the Maven Projects tab on the right of the editor (ignoring that this image shows it to the left)

![](https://i.imgur.com/rZfME3t.png)

This should open your pom.xml (Look at the top and make sure that's the file opened)

Name your mod a nice name change the steam path to correctly reflect your steamapps location.
Check all the locations to make sure they point to existing files.

Click the refresh icon to load your dependencies from the pom.xml into your project. (If no Maven projects tab on the right *View -> Tool Windows -> Maven Projects*)

(If it asks you, just enable auto-import)