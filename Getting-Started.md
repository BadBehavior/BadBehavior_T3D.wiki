### Prerequisites

This section assumes that you are using the BadBehavior repository, have created a new project based on the FULL template, and have compiled the exe for your new project.  

### Meet Bob

Fire up the engine, hit the play button, select the **Behavior Testbed** mission then hit Go!

Open the console (~) and enter the command  
`BadBot::spawn(Bob);`

Bob will be spawned with weapons, but will not do anything very interesting. We can make him wander around by giving him a behavior tree. Enter the following into the console  
`Bob.setBehavior(wanderTree);`  
And bob will wander around in the level.

Entering  
`Bob.clearbehavior();`  
into the console will make him stand around doing nothing again.

### A look at the behavior tree editor
To see what the wanderTree looks like, hit **F9** to open the behavior tree editor. You will be greeted with a fairly complicated looking tree called botMatchTree. Ignore that for now, and click on the dropdown box that is located beneath the menu bar and select the wanderTree from the dropdown list. The wanderTree will be displayed in ts own tab.  

This is a very simple behavior tree that contains three leaf nodes that are executed in a sequence. Left-clicking on any node in the tree view will display its properties in the inspector pane on the right of the screen. Right-clicking on a node will bring up a context menu for creating and deleting nodes.  

Take a look at the three leaf nodes.  
The first one is a ScriptedBehavior with a class called wanderTask. When this node is run, it calls wanderTask::behavior which you can find in the badbot.cs script file. This node makes the bot move to a random position.  

The next node is a WaitForSignal node, with a signalName of onReachDestination. When evaluated, this node waits until the bot has reached its destination.  

The final node is a RandomWait node. It has waitMinMs set to 0 and waitMaxMs set to 1000. When this node is evaluated, it pauses the bot for a random amount of time between 0 and 1 second.  


### Back to bob
Close the editor by pressing **F9** again.  

The Behavior Testbed mission contains a path which connects each of the orange platforms. We can make bob patrol along this path using an included behavior tree called patrolTree:  
`Bob.setBehavior(patrolTree);`  
And Bob just stands there doing nothing, hmm. For this behavior tree to work, it looks for a 'path' field on the bot. Currently Bob doesn't have a path set, so enter into the console  
`Bob.path = PatrolPath;`  
And off he goes!  

Bob isn't too smart, but he can do more than just walking around. Enter into the console  
`Bob.setBehavior(botTree);`  
And Bob has become a killing machine!


### More than AI
The behavior trees can be used for more than AI. The system is designed to allow for behavior trees to be run on any SimObject. As an example of this, let's try out the botMatchTree. This runs a behavior tree which manages a simple gametype.  

Before we start, pull down the console and enter:  
`setGodMode(1);`  
This will prevent the bots from targetting you.  
Then we can start a bot match with 20 bots by entering into the console:  
`botMatch(20);`  
And a 20 bots will be spawned and begin to fight each other.

