## Client API
* Design: done

## Communication between client and server
* Design: done
* Code: done
* Unit tests: 3 days (in progress)

## Basic Core Arbitration (one priority level, no preemption)
* Before this, threads that block didn't wake up. After, threads wake up on an exclusive core.
* Design: done
* Code: 2 days (in progress; done except for cleanup when a thread exits)
* Unit tests: 1 day
* Additional functionality: Only take cores when needed
  * 1 day

## Real Core Arbitration
* Design: 2 days
* Code: 5 days
* Unit tests: 3 days

## Arachne Integration
We'll probably find bugs, so ~1 week

## Testing
* Syscall testing framework: done
* Communication testing framework: 1 day (in progress)

## Benchmarking
* How quickly can we move threads around? (Take timestamps at application level)
* 1 week