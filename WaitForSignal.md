### WaitForSignal ![wait for signal leaf node](https://github.com/BadBehavior/BadBehavior_T3D/blob/master/Templates/Full/game/tools/behaviorTreeEditor/images/classIcons/waitForSignal.png)

**Description:**  
The WaitForSignal leaf node waits until it receives a specific signal before returning SUCCESS to its parent.

**Parameters:**  
* signalName - the name of the signal to wait for
* timeoutMs - the maximum time in milliseconds to wait for the signal.
  * A value of 0 indicates no timeout.
  * If the signal is not received before the timeout, the node returns FAILURE.