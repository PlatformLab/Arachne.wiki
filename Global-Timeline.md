# Arachne Timeline

## Project Components

## User Library: Scaling number of cores
 - *Before*
    - Arachne uses an over-eager heuristic for scaling up the number of cores,
      and never scales down.
 - *After*
    - Arachne has benchmarked and well-tuned heuristic with appropriate
      hysteresis for detecting load, and will properly scale the number of
      cores up and down with offered load.
 - Components
     - Ramp up mechanism.
     - Ramp up detection.
     - Ramp down mechanism (including migration of long-running threads)
     - Ramp down detection
 - Initial implementation by 3/6 (Policy will changed based on benchmarks)

## Core Arbiter: Full Priority Scheme
 - *Before*
     - Arbiter only supports a single priority level in requests from its clients.
 - *After*
     - Arbiter supports multiple priority levels, with different policies for must have vs. nice have threads and the same vs. different priority levels. (See the Core Arbiter page for details.)
 - Add must have scheme by 3/16
 - If deemed necessary by benchmarks: add running some threads on the unmanaged core by 3/30 (a notification system should accompany this since well-behaved applications need to know if they're running on the unmanaged core)

## Core Arbiter: Graceful Exit
 - *Before*
     - Arbiter does not clean up its files when interrupted.
 - *After*
     - Arbiter catches interrupt and cleans up all its state before exiting.
 - Done by 3/23

## User Library: Core Arbiter Integration
 - *Before* 
     - Arachne ramps up by creating kernel threads.
     - Arachne ramps down by returning from the main kernel thread function.
 - *After*
     - Arachne ramps up by creating threads which call
       `blockUntilCoreAvailable()` and invoking `setNumCores()` with a larger
       number of cores.
     - Arachne ramps down by setting invoking `setNumCores()` with a fewer
       number of cores.
     - Arachne's main loop polls on `shouldReleaseCore()` and globally
       synchronizes to have one thread call `blockUntilCoreAvailable()`.
 - Initial implementation by 3/10.

## Benchmarks
 - RAMCloud (Finish by 3/6)
    - ClusterPerf::writeThroughput.
        - How much greater write throughput can RAMCloud support with Arachne,
          and what are the remaining bottlenecks?
    - Indexing benchmarks
    - YCSB Workloads A and F
    - TPC-C
 - Synthetic benchmarks (Finish by 3/16)
    1. Benchmark core oversubscription under preemptive kernel threading vs
       Arachne threading.
       - Two applications (perhaps two instances of a webserver, memcached, or
         ramcloud)
       - Test one case where we are oversubscribed and one case where we are
         undersubscribed.
    2. Benchmark 2 competing applications with load variations over time. How
       quickly does Arachne move cores between competing applications?
    3. Look at the tail latency curve for an service application (such as a
       webserver (nginx?)) as you ramp up the number of cores.
    4. μBenchmark for ramping up and ramping down
        - A single dispatch thread creates threads at a Poisson arrival rate,
        - Two Knobs:
           1. Duration of thread's runtime.
           2. Frequency of thread creation.
        - Benchmark with a workloads with increasing & decrease average CPU load
            - Measure how well Arachne tracks CPU load.
            - Does Arachne scales unstably at various combinations of load?
 - Core Arbiter
     1. End-to-end latency of core request and running thread on core under two conditions:
         - Arbiter can grant core request immediately.
             - One process, one thread. Repeatedly acquire and release core. (Implemented)
         - Arbiter can grant request, but first needs to preempt a core. (In progress)
             - Two processes (high and low priority), each with one thread (and one core available).
                 - Low priority process starts with the core.
                 - High priority process requests core, lower priority is preempted.
                 - Two cases: low priority process is cooperative or uncooperative.
                 - Measure how long it takes before the high priority process is running on a thread (shouldn't be much more than the preemption timeout)
             - Another case to consider: requesting thread on dedicated core vs. unmanaged core
     2. Check the performance of the arbiter when competing with other applications on the unmanaged core.
     3. Compare the throughput and latency of some application with and without the arbiter (preferably something whose performance scales with the number of cores)

## Paper Writing
 - First draft (March 21)

<hr>

# Completed Items

## Project Components
 - Priority implementation.
 - Core arbiter nice-to-have scheme.

## Benchmarks
 - Nanobenchmarks.
   - Cost of block & signal
   - Cost of wait & notify
   - Cost of thread creation
   - Cost of no-opt yield
   - Cost of yielding
   - Arachne thread creation overheads vs basic cost of cross-core
      communication.
 - External & Comparison Benchmarks
   - Raw pairwise cross-core communication cost.
   - Measure Kernel Jitter on a variety of machines.
   - Measure cross core communication cost on a variety of machines.
   - Golang thread creation cost (same core)

<hr>

# Items unlikely to be done before deadline

## Project Components
 - Asynchronous IO
    - Simplify the uThreads approach to be more efficient and clean for
      Arachne's use case. DEFER.
 - Core Arbiter
     - Round robin scheduling.
     - Consider hyper twins when making core assignments.
     - Server-side TimeTrace

## Benchmarks
 - uThreads webserver throughput and latency

## Performance Improvements
 - Evaluate & Improve random number generation used for selecting cores to run on

