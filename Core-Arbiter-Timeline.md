## Client API
* Design: done
* Make client a singleton: done

## Communication between client and server
* Design: done
* Code: done
* Unit tests: 3 days (in progress)

## Basic Core Arbitration (one priority level, no preemption)
 - *Before*: Threads don't wake up from `blockUntilCoreAvailable`.
 - *After*: If an application calls `setNumCores(n)`, `n` cores will wake up on exclusive cores when cores become available. No preemption.
* Design: done
* Code: done
* Unit tests: 3 days (in progress)

## Only take cores when needed
 - *Before*: Core Arbiter takes over `n` cores at startup. 
 - *After*: Core Arbiter takes over cores as needed and to gives them back to the kernel when not needed.
* Code: 2 days
* Unit tests: 1 day

## Real Core Arbitration
3 phases
- multiple priority levels (sharing within level)
- must have priority levels and moving threads to the unmanaged core
- round-robin for must-haves (optional?)

- *Before*:
  - Only one priority level, no threads are preempted until they voluntarily give up cores.
- *After*:
  - Threads with higher priority will preempt lower priority, and the request to give up cores is enforced by a timer.
* Design: 2 days
* Code: 5 days
* Unit tests: 3 days

## Benchmarking
 1. How quickly can we move threads around? (Take timestamps at application level)
  - 1 week (pessimistic because the numbers probably won't make sense)
 2. Application in which performance scales directly with the number of
    cores available. For example, spawn threads at a variable
    (user-controlled) rate and measure the latency and throughput of thread
    completions as the number of dedicated cores changes.
 3. Interference of other apps on the unworthy core with the Core Arbiter.
    - Run several CPU-bound tasks on the unworthy core along with the
      Arbiter, and measure the effect on the arbiter's throughput and
      latency.
