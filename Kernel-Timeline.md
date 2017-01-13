# Project Components
* Evaluate impact of in-kernel threads
  - Time estimate: 1 day
* Core arbiter
  - Simple arbiter that can handle a single application
    - Time estimate: 1 week
  - Slightly less simple arbiter that has an easy policy for arbitrating two applications
    - Time estimate: 2 weeks
  - Full-fledged arbiter
    - Time estimate: 2 weeks
* Core exclusivity of kernel threads
  - Time estimate: deferred
* Blocking IO
  - deferred

# Experiments
* Try different policies for how the kernel arbitrates between applications
* Run a CPU-bound workload and look at /sys/kernel/debug/tracing information for what's happening in the kernel.
  - Future: try different workloads based on kernel documentation
* RAMCloud micro-benchmark (can we reduce tail latency?)
  - Underloaded latency test (do we still get 100us jitter?)
* Continuously poll rtsc to look for differences in timing caused by the kernel

# Questions to Answer
* What is the easiest way to remove kernel jitter?
  - Augment cgroups
  - Implementing a scheduler class
* What kinds of workloads generate what kinds of kernel jitter?
* Is there a procedure (or set of procedures) somewhere called when a core goes offline that we can just call directly?
* Should load balancing based on priorities be in or out of kernel?

# Top priority items
* P0: write trivial arbiter
* P1: design arbitration policy
* P1: Priority policy experiment design
* P1: Design for RAMCloud benchmark