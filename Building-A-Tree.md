## Building a Behavior Tree from Scratch  

This step-by-step tutorial covers the creation of a new behavior tree using the behavior tree editor. The tree that we will develop is simple in concept and illustrates how the BadBehavior system can be used to quickly prototype AI behaviors.  

At the end of this tutorial we will have a behavior tree that makes an AIPlayer bot look around by facing a random direction. If the bot faces the player, then the bot will wave.  

### Preparation  
Launch the game, and load up the behavior testbed mission. When the mission has loaded, open the console and spawn a bot called Bob by typing into the console `badbot::spawn(Bob);` then move your player backwards until you can see Bob.  
Step1_video


### Create a new behavior tree
- Launch the behavior tree editor by hitting `F9`.  
- From the `File` menu select `New Tree...`  
- In the Create New Tree dialog that pops up, enter **sayHi** as the name for the tree then hit the `Create` button.  

The new behavior tree will open in its own editor tab page.  
Step2_video

### Adding Leaves and Branches  
The tree currently consists of a single node, the root node.  

The first thing we will do is make the bot execute a short sequence of tasks. These tasks will make the bot face a random direction then make the bot wait for a short period of time before repeating  

1. Create a [Sequence](Sequence) node as a child of the Root node.  
  - Right-click on the **Root** node, then choose `Add node -> Composite -> Sequence` from the popup menu.

2. We will use a [ScriptEval](ScriptEval) leaf node to run some TorqueScript. We will use it to make the bot face a random point on a circle of radius 100 centered at its position.
  - Right-click on the Sequence node, then choose `Add node -> Leaf -> ScriptEval`
  - Left-click on the behaviorScript field in the inspector pane and type the following code:  
`%obj.setAimLocation(randomPointOnCircle(%obj.position, 100));`  
Then click the OK button.  

3. We will use a [RandomWait](RandomWait) leaf node to pause for a random amount of time between 1.5 and 3 seconds.  
  - Right-click on the Sequence node, then choose `Add node -> Leaf -> RandomWait`  
  - Change the **waitMs** field to 1500 milliseconds
  - Change the **waitMax** field to 3000 milliseconds


