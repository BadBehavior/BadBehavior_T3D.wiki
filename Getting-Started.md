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


The Behavior Testbed mission contains a path which connects each of the orange platforms. We can make bob patrol along this path using an included behavior tree called patrolTree:  
`Bob.setBehavior(patrolTree);`  
And Bob just stands there doing nothing, hmm. For this behavior tree to work, it looks for a 'path' field on the bot. Currently Bob doesn't have a path set, so enter into the console  
`Bob.path = PatrolPath;`  
And off he goes!  

Bob isn't too smart, but he can do more than just walking around. Enter into the console  
`Bob.setBehavior(botTree);`  
And Bob has become a killing machine!


