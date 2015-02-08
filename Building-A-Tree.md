## Building a Behavior Tree from Scratch  

This step-by-step tutorial covers the creation of a new behavior tree using the behavior tree editor. The tree that we will develop is simple in concept and illustrates how the BadBehavior system can be used to quickly prototype AI behaviors.  

At the end of this tutorial we will have a behavior tree that makes an AIPlayer bot move to a random position. The bot will then look around by facing a random direction 4 times before moving onto another random position.

### Preparation  
Launch the game, and load up the behavior testbed mission. When the mission has loaded, open the console and spawn a bot called Bob by typing into the console `badbot::spawn(Bob);` then move your player backwards until you can see Bob.  
Step1_video


### Create a new behavior tree
- Launch the behavior tree editor by hitting `F9`.  
- From the `File` menu select `New Tree...`  
- In the Create New Tree dialog that pops up, enter **lookAboutTree** as the name for the tree then hit the `Create` button.  

The new behavior tree will open in its own editor tab page.  
Step2_video

### Adding Leaves and Branches  
The tree currently consists of a single node, the root node.  

The first thing we will do is make the bot execute a short sequence of tasks. These tasks will make the bot face a random direction then make the bot wait for a short period of time before repeating  

1. Create a [Sequence](Sequence) node as a child of the Root node.  
  - Right-click on the **Root** node, then choose `Add node -> Composite -> Sequence` from the popup menu.

2. We can use the internalName field of nodes as comments to make the behavior trees easier to understand at a glance.
  - Select the Sequence that we just added, then change the internalName field to **Look around**.

3. We will use a [ScriptEval](ScriptEval) leaf node to run some TorqueScript. We will use it to make the bot face a random point on a circle of radius 100 centered at its position.
  - Right-click on the **Look around** Sequence node, then choose `Add node -> Leaf -> ScriptEval`
  - Left-click on the behaviorScript field in the inspector pane and type the following code:  
`%obj.setAimLocation(randomPointOnCircle(%obj.position, 100));`  
Then click the OK button.  
  - Change the internalName field of the new node to **Look at random point**  

4. We will use a [RandomWait](RandomWait) leaf node to pause for a random amount of time between 1.5 and 3 seconds.  
  - Right-click on the **Look around** Sequence node, then choose `Add node -> Leaf -> RandomWait`  
  - Change the **waitMinMs** field to **1500** milliseconds  
  - Change the **waitMaxMs** field to **3000** milliseconds  
  - Change the **internalName** field to **Pause**  

5. At this point, we can test our simple behavior tree.
  - Save the current tree by selecting `Save Tree` from the `File` menu
  - Exit the behavior tree editor by hitting `F9`  
  - Make Bob use the behavior tree by opening the console and entering `Bob.setBehavior(lookAboutTree);`  
  - Bob should now turn and face a new direction every few seconds  

