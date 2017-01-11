## List of Contributions

### Core Contributions
 - Core-Aware scheduling - move the thread scheduling to user-level, and let
   kernel allocate cores (arbitrate cores between apps)
    - Mechanisms for scaling number of cores up and down concurrently with
      application running.
    - Reasonable Policies for relating the number of cores to logical
      concurrency (number of user threads)
    - Kernel has to ask permission to take cores back - Application gets some
      control over when it releases cores.
    - Core arbitration with requested core counts at different priority levels
 - Efficient handling of blocking IO. Solving a traditional problem with
   user-level thread schedulers.

### Usual benfits of User Threading
 - Cheap context switches and synchronization primitives (block / signal /
   sleep/ lock/ cv, etc) reduce the need for applications to build their own
   synchronization out of atomic primitives.
 - Allow hundreds of user threads to run, and thereby make distributed resource
   deadlock very unlikely.
 - Allow application threads to run tasks to a good stopping point, rather than
   getting preempted at random points.

## Highlights
 - Reduced tail latency via core exclusion?
