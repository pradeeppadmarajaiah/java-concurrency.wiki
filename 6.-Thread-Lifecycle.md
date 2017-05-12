### **Six States**

* **New** 
  * Thread is created but not started. JVM allocates resources required to run the thread.
  * new Thread()

* **Runnable**
  * thread.start() 
  * It moves to runnable state
  * When a thread scheduler selects current thread to execute, it moves to Running state  (thread.run())

* **Blocked**
  * During Running, current thread may attempt to access the synchronised resource. if the resource is not available, it 
    will move to the Blocked state. Once it is available, current thread will move to Runnable state

* **Wating**
   * Waiting indefinitely for another thread to perform a particular action is in this state.
   * Object.wait with no timeout. Thread.join with no timeout
   * Once Object.notify() or Object.notifyAll() is called , thread moves to Runnable state

* **Timed Waiting**
   * When the current thread calls, thread.sleep() with timeout , Object.wait() with timeout, thread.join(). After timing 
     elapses, it will move to a Runnable state

* **Terminated**
   * when run() method exists

**Note**: Thread can be in only one state in a specific.

**Reference**
https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html#WAITING

**Complete Running Sample to print the Thread state**

https://github.com/pradeeppadmarajaiah/java-concurrency/blob/master/src/com/basics/creation/ThreadState.java

