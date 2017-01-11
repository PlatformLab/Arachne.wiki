## Priority Ordered List of Necessary Tasks for the Paper

 1. RAMCloud integration and first-pass performance tuning. 
    - Why kind of throughput improvement can we obtain and why?
 2. Implement kernel thread ramp up / ramp down
    - Ramp up mechanism. DONE.
    - Ramp down mechanism
    - Ramp up detection
    - Ramp down detection
    - First pass performance tuning on ramp-up and ramp down.
 3. Kernel patch with new scheduler class up and running.
    - Initial design. DONE.
    - Core exclusivity - Excluding all other non-in-kernel threads
    - Core exclusivity - Evaluate impact of in-kernel threads
    - Blocking IO handling.
    - Core exclusivity - Excluding even in-kernel threads
    - Load balancing between applications based on requested priorities
 4. Picking and running benchmarks for the evaluation.
    - Indexing benchmarks?
    - YCSB Workloads A and F.
        - Stephen and John both ran them.
        - YCSB Repo has a README file.
    - Microbenchmarks
       - John: What are the questions we want to answer?
    - Scale-up and scale-down workloads to show the performance of core ramp-up and ramp-down
       - How efficiently (stability vs responsiveness) detect changes in workload and adjust the number of cores accordingly?
       - Workload with a step function that goes up and down and see how long it takes Arachne to detect this.
       - How do we know that we have a reasonably realistic workload? Fast enough, but not too fast.
    - Non-RAMCloud workload involving core arbitration between multiple application sharing a machine.
 5. Writing a first draft of the paper.
    - Writing software and benchmarks is less predictable than writing the paper.
 6. Benchmark competing systems such as uThreads to see how well we compare.
    Golang is well-known, so we may want to benchmark against that as well.
 7. Try an Arachne integration with a third-party application.
 8. Design a clean interface for application to specify core constraints.
    - Want to expose all of the performance-critical stuff for the application.
    - Usage of hypertwins
    - Usage of NUMA nodes
    - Usage of different cores on different sockets    
 9. Understand Arachne performance on CloudLab's dual-processor 8-core machines so that we can have more cores to do arbitration on.

## In-Progress Tasks

    3, 1, 6, 7, 9