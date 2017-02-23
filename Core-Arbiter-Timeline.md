## Client API
* Design: done
* Make client a singleton: < 1 day

## Communication between client and server
* Design: done
* Code: done
* Unit tests: 3 days (in progress)

## Basic Core Arbitration (one priority level, no preemption)
Before: Threads don't wake up from `blockUntilCoreAvailable`.
After: If an application calls `setNumCores(n)`, `n` cores will wake up on exclusive cores when cores become available. No preemption.
* Design: done
* Code: 3 days (in progress; done except for cleanup when a thread exits)
* Unit tests: 2 days

## Only take cores when needed
Right now the server claims `n` cores at startup. Change it to only claim cores when needed and to give them back when not needed.
* Code: 2 days
* Unit tests: 1 day

## Real Core Arbitration
Add priority levels and preemption.
* Design: 2 days
* Code: 5 days
* Unit tests: 3 days

## Arachne Integration
* We'll probably find bugs, so > 1 week

## Testing
* Syscall testing framework: done
* Communication testing framework: 1 day (in progress)

## Benchmarking
How quickly can we move threads around? (Take timestamps at application level)
* 1 week