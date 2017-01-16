The core arbiter sits between the Arachne library and the kernel, and decides how to allocate cores amongst multiple applications.

# Startup
* The arbiter needs to be told which cores it will control
  - Throw an error if given all cores. At least one needs to be reserved for itself and other processes
* Kick all other processes (including itself) off of those cores

# Communication
* Domain sockets

## Talking to the arbiter
* Use a pipe to talk to the arbiter
* `setNumCores(priorityArray[])`: Given an array of the number of cores to allocate at each priority, the arbiter will allocate a certain number and communicate to the application via its shared memory page how many it has.
* `placeThreadOnCore(threadId, cpu)`: Places the specified thread on the specified core. The caller must have previously been told that it had that core available.

## Reading from the arbiter
* Use a shared memory page to read from the arbiter (makes polling efficient).
* This page tells the application which cores it has available.

## Arachne Side
The Arachne library only creates as many threads as the arbiter has said it has available. When it notices via the shared memory with the arbiter that it needs to give back some number of cores, it will choose which threads to stop.

# Questions
* What does Arachne do with the running threads when it notices it needs to give up cores?
* Arbitration policy?