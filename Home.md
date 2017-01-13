## Arachne Progress Tracking

This wiki is currently being used for project progress tracking. 
If you are interested in trying out Arachne, please see the [public introduction](https://platformlab.github.io/Arachne/) and [API Documentation](https://platformlab.github.io/Arachne/group__api.html).

## Paper Tracking

 - [Tasks](Tasks)
 - [Contributions](Contributions)

 - [Kernel Timeline](Kernel Timeline)
 - [User Timeline](User Timeline)

## Misc

 - [Notes on working in the kernel](KernelNotes)
 - [Extracting information about hardware](Extracting-hardware-information-from-the-kernel)


## Questions to answer for kernel module
 - Where are all the different priority levels in the kernel?
    - We need to know so that the new scheduler class's priority falls between
      `SCHED_FIFO` and `SCHED_CFS`, but is also lower priority than SoftIRQ.
 - How do we do we prevent CFS's load-balancing mechanism from scheduling CFS
   tasks onto our core, which will never get run and possibly stall the system?
 - To what extent do the in-kernel threads actually introduce  jitter?
