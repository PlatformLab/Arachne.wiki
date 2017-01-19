The core arbiter sits between the Arachne library and the kernel, and decides how to allocate cores amongst multiple applications.

# Startup
* The arbiter needs to be told which cores it will control
  - Throw an error if given all cores. At least one needs to be reserved for itself and other processes
* Kick all other processes (including itself) off of those cores. The arbiter runs at high priority (possibly even sched_fifo).

# Communication
## Talking to the arbiter
* Use a domain socket (pipe) to talk to the arbiter
* `setNumCores(priorityArray[])`: Given an array of the number of cores to allocate at each priority, the arbiter will allocate a certain number and communicate to the application via its shared memory page how many it has. 
* `send(threadId)`: Tells the arbiter which application a given thread is associated with.
  - Implementation detail: Communication over the socket will have to include the process id as well as the thread id.
* `recv(threadId)`: Blocks the caller until the arbiter decides to give the application a core (must have previously used `send` saying which application it belongs to).

## Reading from the arbiter
* Use a shared memory page to read from the arbiter (makes polling efficient).
* This page tells the application which cores it has available.

# Internals
## Arbitration Loop
    create a domain socket for communication with applications (`appSocket`)
    initialize set of sockets to `epoll` on to contain just `appSocket`
    while (true):
        

## Arbitration Policy
* If an application does not give up a core in a timely manner when asked to, the arbiter demotes threads by putting them in the cpuset with itself and all the other non-Arachne threads.

## Arachne Side
The Arachne library only creates as many threads as the arbiter has said it has available. When it notices via the shared memory with the arbiter that it needs to give back some number of cores, it will choose which threads to stop.

# Questions
* Arbitration policy?