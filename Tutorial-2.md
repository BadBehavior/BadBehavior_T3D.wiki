### Disclaimer

This section isn't really a tutorial.


## Building more complex behavior trees  
If you open up the behavior tree editor and click on the behavior tree drop-down box (beneath the file menu), you will find a small selection of behavior trees that I built while testing the BadBehavior framework.

**WanderTree**  
-  This is very similar to the lookAboutTree that we built in Tutorial1, but instead of using ScriptEval nodes to run TorqueScript commands, this tree uses a [ScriptedBehavior](ScriptedBehavior) node to call the wanderTask behavior which is written in a normal TorqueScipt file.  
If you open up scripts/server/BadBehavior/BadBot.cs, you will find the wanderTask behavior definition which is used by the **move somewhere** node.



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

