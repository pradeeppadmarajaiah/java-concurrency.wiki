Java threads will require a code to run.The logic will be framed inside a thread methods.
This can be done using

* Extending **Thread** class and adding logic in the run() method

`public class SampleThread extends Thread{`

`@Override`

`public void run()` `{`
`//Logic to be performed` `} }`

**To Run** 

SampleThread sampleThread = new SampleThread();

sampleThread.run();
 
* Implementing **Runnable** Interface and adding logic in the run() method

`public class SampleThread implements Runnable{`

`@Override`

`public void run()` `{`
`//Logic to be performed` `} }`

**To Run** 

Thread sampleThread = new Thread(new SampleThread());

sampleThread.run();

