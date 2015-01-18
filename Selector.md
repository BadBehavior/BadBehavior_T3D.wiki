### Selector ![selector composite node](https://github.com/BadBehavior/BadBehavior_T3D/blob/master/Templates/Full/game/tools/behaviorTreeEditor/images/classIcons/selector.png)

**Description:**  
The Selector composite node evaluates its children sequentially, moving on to the next child only if the current child returned FAILURE.  
The selector completes when any child node returns SUCCESS or the last child completes.

**Returns:**  
* FAILURE if all children failed.  
* SUCCESS if any child succeeded.

