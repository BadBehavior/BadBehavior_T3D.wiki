### ScriptEval ![script eval leaf node](https://github.com/BadBehavior/BadBehavior_T3D/blob/master/Templates/Full/game/tools/behaviorTreeEditor/images/classIcons/scriptEval.png)

**Description:**  
The ScriptEval leaf node runs a snippet of TorqueScript which can be written and edited directly in the behavior tree editor.   
The variable %obj can be used to reference the object which owns the running tree.  
The snippet can return a behavior status (SUCCESS, FAILURE or RUNNING), or a boolean (true/false can be used to indicate SUCCESS / FAILURE).  
If the snippet does not return a value, then a default return status can be specified.

**Parameters:**  
* behaviorScript - the TorqueScript snippet to run when this node is evaluated.  
* defaultReturnStatus - the default status to return if the snippet does not return a value.