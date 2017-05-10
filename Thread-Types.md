### User thread  (Foreground thread)

* Foreground thread
* JVM will wait until all the Foreground threads are terminated
* Can be converted to daemon thread by using the method setDaemon(true)


### Daemon thread (Background thread)

* Foreground thread
* JVM will wait until all the Foreground threads are terminated even though the there is Daemon thread task are still running.
* ForkJoinPool in the java.util.concurrent package creates in daemon mode (http://grepcode.com/file/repository.grepcode.com/java/root/jdk/openjdk/7-b147/java/util/concurrent/ForkJoinPool.java)
* API to check the type of thread is isDaemon();


**JVM itself will exist when all the user threads have terminated**


**Complete Running Sample**

https://github.com/pradeeppadmarajaiah/java-concurrency/blob/master/src/com/basics/creation/ThreadTypes.java