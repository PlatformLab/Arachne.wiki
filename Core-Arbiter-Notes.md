The core arbiter sits between the Arachne library and the kernel, and decides how to allocate cores amongst multiple applications.

# Startup
* The arbiter needs to be told which cores it will control
  - Throw an error if given all cores. At least one needs to be reserved for itself and other processes
* Kick all other processes (including itself) off of those cores

# Communication
* Domain sockets

## Talking to the arbiter
* Use a pipe to talk to the arbiter
* `setNumCores(priorityArray[])`: Given an array of the number of cores to allocate at each priority, the arbiter will asynchronously wake up the requested number of threads from their calls to `blockUntilCoreAvailable` and allow them to run on individual cores

## Reading from the arbiter
* Use a shared memory page to read from the arbiter (makes polling efficient).
* This page tells the application how many threads it is currently allowed to run.

# Internals
* `blockUntilCoreAvailable(coreInfoSharedMemoryPtr)`: Adds the calling thread to the arbiter's internal list of sleeping threads that it will wake up and run when a core becomes available. The shared memory pointer is used to tell the application which core this thread is running on (it should point to a thread local variable) after this call returns.
* 

## Arachne Side
The Arachne library creates n+k kernel threads (using `std::thread`), where n is the number of cores and k is some extra number of cores to have in reserve in case of blocking system calls. It adds more threads to the pool if it ever runs out. Each thread will have the following main loop:

    while (true):
        blockUntilCoreAvailable()
        if we are the first thread running on this core (check shared memory):
            initialize state
            run normally
        else:
            // There was a blocking system call on this core
            increment counter for the threads running on this core
            run until the kernel tells us via shared memory that we should yield

When the application notices via the shared memory with the arbiter that it needs to give back some number of cores, it will choose which cores to give up and then call `blockUntilCoreAvailable` on all threads running on that core.

# Questions
* Get rid of blocking syscalls documentation for now?
* Arbitration policy?