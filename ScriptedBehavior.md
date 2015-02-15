### ScriptedBehavior ![Scripted behavior leaf node](https://github.com/BadBehavior/BadBehavior_T3D/blob/master/Templates/Full/game/tools/behaviorTreeEditor/images/classIcons/scriptedBehavior.png)

**Description:**  
The ScriptedBehavior leaf node allows for a structured behavior task to be defined in a script file.  
ScriptedBehavior tasks are composed of up to four parts:  

1. precondition - This function should return a boolean indicating whether or not the behavior should continue. If precondition returns true, the rest of the behavior is evaluated. If precondition returns false, the behavior will abort.  

2. onEnter - This is called the first time the behavior is run if the precondition was successful. onEnter does not use a return value.  

3. onExit - This is called when the behavior reaches completion. onExit does not use a return value.

4. behavior - This is the main behavior function, evaluated each tick.  
  behavior must return a status (SUCCESS / FAILURE / RUNNING).


The ScriptEval leaf node runs a snippet of TorqueScript which can be written and edited directly in the behavior tree editor.   
The variable %obj can be used to reference the object which owns the running tree.  
The snippet can return a behavior status (SUCCESS, FAILURE or RUNNING), or a boolean (true/false can be used to indicate SUCCESS / FAILURE).  
If the snippet does not return a value, then a default return status can be specified.

**Parameters:**  
* behaviorScript - the TorqueScript snippet to run when this node is evaluated.  
* defaultReturnStatus - the default status to return if the snippet does not return a value.