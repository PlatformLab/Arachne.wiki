# Kernel
## Project Components
* Evaluate impact of in-kernel threads
  - Time estimate: 1 week
* Core exclusivity of non-kernel threads
  - Time estimate: already done if using cpusets, otherwise 2 weeks
* Core exclusivity of kernel threads
  - Time estimate: 1 week for investigation/understanding what the kernel threads are doing; after that unknown
* Blocking IO
* Load balancing between applications based on priorities
  - Time estimate: 2 weeks for either in or out of kernel (I hope)

## Experiments
* Try different policies for how the kernel arbitrates between applications
* Run a CPU-bound workload and look at /sys/kernel/debug/tracing information for what's happening in the kernel.
  - Future: try different workloads based on kernel documentation
* RAMCloud micro-benchmark (can we reduce tail latency?)
  - Underloaded latency test (do we still get 100us jitter?)

## Questions to Answer
* What is the easiest way to remove kernel jitter?
  - Augment cgroups
  - Implementing a scheduler class
* What kinds of workloads generate what kinds of kernel jitter?
* Is there a procedure (or set of procedures) somewhere called when a core goes offline that we can just call directly?
* Should load balancing based on priorities be in or out of kernel?

# Top priority items
* P0: Figure out whether we need to move kernel threads at all (if not, then we probably don't need a kernel module)
* P0: Implement user component that enables exclusivity (makes experimentation easier)
* P1: Priority policy experiment design
* P1: Design for RAMCloud benchmark