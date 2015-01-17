### Parallel ![parralel composite node](https://github.com/BadBehavior/BadBehavior_T3D/blob/master/Templates/Full/game/tools/behaviorTreeEditor/images/classIcons/parallel.png)

**Evaluation:**
The Parallel composite node evaluates all of its children until the specified termination criteria are met.

**Returns:**  
Dependent on the chosen return policy.

**Parameters:**  
returnPolicy - determines when the node terminates and the return value.  
Valid policies are REQUIRE_ALL, REQUIRE_NONE and REQUIRE_ONE  
  
* REQUIRE_ALL
  * Returns SUCCESS if all children succeed.
  * Returns FAILURE immediately if any child fails.

* REQUIRE_NONE
  * Returns SUCCESS when all children complete.

* REQUIRE_ONE
  * Returns SUCCESS immediately if any child succeeds.
  * Returns FAILURE if all children fail.