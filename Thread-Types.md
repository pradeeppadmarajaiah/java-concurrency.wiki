### User thread  (Foreground thread)

* Foreground thread
* JVM will wait until are the Foreground threads are terminated
* Can be converted to daemon thread by using the method setDaemon(true)


### Daemon thread (Background thread)

* Foreground thread
* JVM will wait until are the Foreground threads are terminated even though the there is Daemon thread task are still running.
* API to check the type of thread is isDaemon();


