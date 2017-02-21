# Project Components
 - Scaling number of cores
   - Ramp up mechanism.
   - Ramp up detection.
   - Ramp down mechanism
   - Ramp down detection
 - Asynchronous IO
    - Simplify the uThreads approach to be more efficient and clean for
      Arachne's use case
 - Tooling
   - Cache miss cost estimator.
   - Pairwise cross-core communication cost.
 - Priorities (Needed for Scaling `ClusterPerf::writeThroughput` although we could respond to Ping in dispatch as a workaround)

# Benchmarking
 - MicroBenchmarks
     - Cost of block & signal
     - Cost of wait & notify
     - Cost of thread creation
     - Cost of no-opt yield
     - Cost of yielding
 - RAMCloud
    - ClusterPerf::writeThroughput. IN PROGRESS.
    - indexing benchmarks
    - YCSB Workloads A and F
    - TPC-C
 - Misc
    - Measure Kernel Jitter on a variety of machines. DONE.
    - Measure cross core communication cost on a variety of machines. DONE.
    - uThreads webserver throughput and latency
    - Golang thread. DONE.

# Experiments
 - Evaluate performance effect of putting a worker thread and dispatch thread
   on the same core to improve latency in the unloaded case.

# Questions to Answer
 - Why is limiting throughput in RAMCloud under Arachne?
 - What is increasing latency in RAMCLoud under Arachne?
 - What are the factors that contribute to the high cost of thread creations on
   a multi-socket machine such as on CloudLab?
 - How much of Arachne's costs are accounted for by cache coherency?

# Top priority items
 - P0: Tooling for cache performance understanding
 - P0: Understanding performance in RAMCloud benchmarks.
 - P1: Understanding microbenchmark performance on CloudLab machines.
 - P1: Design the interface with the core arbiter.
 - P2: Revising Thesis proposal.
 - P2: Start writing paper.
