### ActiveSelector ![active selector composite node](https://github.com/BadBehavior/BadBehavior_T3D/blob/master/Templates/Full/game/tools/behaviorTreeEditor/images/classIcons/activeSelector.png)

**Description:**  
The ActiveSelector uses the same evaluation criteria as a standard [Selector](Selector), but higher priority branches are periodically re-evaluated. This allows for reactive behavior, interrupting long-running lower priority branches.

**Returns:**  
* SUCCESS if any child succeeds  
* FAILURE if all children failed  

**Parameters:**  
* recheckFrequency - The time in milliseconds between re-evaluations of higher priority branches.