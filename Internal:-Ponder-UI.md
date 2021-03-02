This page guides you through creating and editing scenes visible in the Ponder environment.

<br>

### What's ponder?
Ponder is Create's approach to in-game user documentation. It was started as the ultimate approach to avoid the need of online wikis or lengthy tooltips on items.  
**Ponder Scenes** can be created and assigned to items represented by them.  
As a result, the user can then enter these scenes by holding down the 'forward' key on them in any other UI.<br><br>
![](https://i.imgur.com/cXbnNHo.png)  

At the core of a Ponder Scene lies a [Schematic](create-schematics). It provides the world and blocks required to show interactions explained by the editor. The same schematic file can be used in different scenes, but scene storyboards are usually coupled quite tightly to the blocks that make up their underlying schematic.  

Schematics used by ponder can be found at `src/main/resources/ponder` and will be shipped with the mods' jar on release. Any users' ponder library cannot be updated live, they are packed and baked into each version of the Create mod.<br><br>
![](https://i.imgur.com/AeqPBxe.png)

This is a **Scene**. If more scenes are registered to this item, the player will be able to navigate to them using the buttons below.  
In order to give the scene more than a static view of the structure you build, a **Storyboard** has to be created.  
Storyboards are simplified java code, which queue **Instructions** on a scene. Upon opening the Ponder UI the script is assigned to, the instructions will then be executed in the order they were created in. In the above example, the script created a text window, and made the gantry carriage animate to move along the x-Axis.  

TLDR;
* Any Item can be assigned multiple Ponder UI **Scenes**. In-game, these scenes can be navigated with ponder UI.
* A **Scene** consists of a reference to a **Schematic File**, as well as a **Storyboard**
* **Storyboards** are java code that define an ordered list of **Instructions** to be carried out while the scene plays.
* A large amount of **Instructions** are provided by Ponder's API. Examples are `showSection`, `idle`, `rotateCameraY`, `showText`

<br>

### Making the schematic