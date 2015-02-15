## Getting Started  

This step-by-step tutorial covers the creation of a new behavior tree using the behavior tree editor. The tree that we will develop is simple in concept and illustrates how the BadBehavior system can be used to quickly prototype AI behaviors.  

At the end of this tutorial we will have a behavior tree that makes an AIPlayer bot look around by facing a random direction 4 times before moving to a random position.

### Prerequisites  
This tutorial assumes that you are using the BadBehavior repository, have created a new project based on the FULL template, and have compiled the exe for your new project.  

### Meet Bob
Launch the game, and load up the behavior testbed mission. When the mission has loaded, open the console and spawn a bot called Bob by typing into the console `badbot::spawn(Bob);` then move your player backwards until you can see Bob.  

[![Step1 Video](http://img.youtube.com/vi/_xJvdN1g7hY/0.jpg)](http://www.youtube.com/watch?v=_xJvdN1g7hY)


### Create a new behavior tree
- Launch the behavior tree editor by hitting `F9`.  
- From the `File` menu select `New Tree...`  
- In the Create New Tree dialog that pops up, enter **lookAboutTree** as the name for the tree then hit the `Create` button.  

The new behavior tree will open in its own editor tab page.  

[![Step2 Video](http://img.youtube.com/vi/dDv24o3Bk78/0.jpg)](http://www.youtube.com/watch?v=dDv24o3Bk78)

### Adding some branches and leaves  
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

[![Step3 Video](http://img.youtube.com/vi/Xx56jC_KJRU/0.jpg)](http://www.youtube.com/watch?v=Xx56jC_KJRU)


### Growing the tree  
The next step is to make Bob move to a random position before looking around.  

1. Insert another Sequence node before the **Look around** Sequence  
  - Right-click on the **Look around** Sequence and choose `Insert node -> Composite -> Sequence` from the popup menu  
  - Change the internalName field of the new Sequence to **look then move**  

2. We will use a ScriptEval again, this time to move the bot to a random position 10 units from its current position  
  - Right click on the **look then move** Sequence, and choose `Add node -> Leaf -> ScriptEval` from the popup menu  
  - Left-click on the behaviorScript field in the inspector pane and type the following code:  
`%obj.clearAim();`  
`%obj.setMoveDestination(randomPointOnCircle(%obj.position, 10), false);`  
Then click the OK button.  
  - Change the internalName field of the new node to **Move to random point**  

3. We will use a [WaitForSignal](WaitForSignal) node to make the behavior tree pause until Bob reaches his new location  
  - Right click on the **look then move** Sequence, then choose `Add node -> Leaf -> WaitForSignal` from the popup menu  
  - Left-click the signalName field and enter **onReachDestination**  

4. We will save the tree again and test it. As Bob is running this tree already, when we close the editor Bob will use the updated tree automatically
  - Save the current tree by selecting `Save Tree` from the `File` menu
  - Exit the behavior tree editor by hitting `F9`  

Bob now moves to a random position, then looks around, waits and repeats the process.  

[![Step4 Video](http://img.youtube.com/vi/JVdG3HhOzDY/0.jpg)](http://www.youtube.com/watch?v=JVdG3HhOzDY)  

### Tweaks and fixes  

You may have noticed by now that Bob isn't looking around 4 times like I promised at the beginning. We can fix this easily by using a [Loop](Loop) decorator to run the **look around** Sequence 4 times before continuing on to the movement leafs.  
  - Open the behavior tree editor (`F9`)  
  - Right-click on the **look around** Sequence, then choose `Insert node -> Decorator -> Loop` from the popup menu  
  - Select the new Loop node, and change the value of the **numLoops** field to 4  
  - Save the tree, exit the behavior tree editor (`F9`) and Bob should now look around 4 times between moving to a new location  

[![Step5 Video](http://img.youtube.com/vi/yCRO4W4uFc8/0.jpg)](http://www.youtube.com/watch?v=yCRO4W4uFc8)  
  

When Bob stops he instantly turns to face a new direction. We can use a [Wait](Wait) node to add a short pause 
after the WaitForSignal node to give Bob time to catch his breath after reaching the new spot  
  - Open the behavior tree editor (`F9`)  
  - Right-click on the **look then move** Sequence and choose `Add node -> Leaf -> Wait` from the popup menu  
  - Keep the default **waitMs** field value of 1000  
  - Save the tree, exit the behavior tree editor, and bob should now pause briefly after running to his new position  

[![Step6 Video](http://img.youtube.com/vi/ZBRLdtk10jk/0.jpg)](http://www.youtube.com/watch?v=ZBRLdtk10jk)  

### Moving on  
Hopefully this short tutorial has given you a feel for the BadBehavior system.  
Behaviors can be rapidly prototyped from directly within the editor, and any changes made to the behavior trees are applied right away.  

There are several example trees included with the BadBehavior download. Now that you have an understanding of how things work, take a look at these trees to see some of the more advanced functionality that can be developed. Detailed information of how each node works can be found on the [Node Types](Node Types) page of this wiki.