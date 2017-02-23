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

## Arachne Integration
 - *Before* 
     - Arachne ramps up by creating kernel threads.
     - Arachne ramps down by returning from the main kernel thread function.
 - *After*
     - Arachne ramps up by creating threads which call `blockUntilCoreAvailable()` and invoking `setNumCores()` with a larger number of cores.
     - Arachne ramps down by setting invoking `setNumCores()` with a fewer number of cores.
     - Arachne's main loop polls on `shouldReleaseCore()` and globally synchronizes to have one thread call `blockUntilCoreAvailable()`.

## Benchmarking
How quickly can we move threads around? (Take timestamps at application level)
* 1 week (pessimistic because the numbers probably won't make sense)

Other benchmarks?