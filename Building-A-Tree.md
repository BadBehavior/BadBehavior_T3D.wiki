## Building a Behavior Tree from Scratch  

This step-by-step tutorial covers the creation of a new behavior tree using the behavior tree editor. The tree that we will develop is simple in concept and illustrates how the BadBehavior system can be used to quickly prototype AI behaviors.  

At the end of this tutorial we will have a behavior tree that makes an AIPlayer bot look around by facing a random direction. If the bot faces the player, then the bot will wave.  

### Preparation  
Launch the game, and load up the behavior testbed mission. When the mission has loaded, open the console and spawn a bot called Bob by typing into the console `badbot::spawn(Bob);` then move your player backwards until you can see Bob.


### Create a new behavior tree
- Launch the behavior tree editor by hitting `F9`.  
- From the `File` menu select `New Tree...`  
- In the Create New Tree dialog that pops up, enter **sayHi** as the name for the tree then hit the `Create` button.  
![](https://GitHub.com/BadBehavior/BadBehavior_T3D/wiki/images/tutorial1/newTreeDialog.png)  

The new behavior tree will open in its own editor tab page.  
![](https://GitHub.com/BadBehavior/BadBehavior_T3D/wiki/images/tutorial1/newTree.png)  


### Adding Leaves and Branches  
The tree currently consists of a single node, the root node.  

The first thing we will do is make the bot turn to face a random direction.

- Add a **Sequence** node by right-clicking on the **Root** node, then choose `Add node -> Composite -> Sequence` from the popup menu.  
![](https://GitHub.com/BadBehavior/BadBehavior_T3D/wiki/images/tutorial1/newSequence1.png)  



  

