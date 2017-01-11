## Priority Ordered List of Necessary Tasks for the Paper

 1. RAMCloud integration and first-pass performance tuning. Can we get some
    throughput improvement?
 2. Implement kernel thread ramp up / ramp down and first-pass performance
    tuning.
 3. Kernel patch with new scheduler class up and running.
    - Core exclusivity.
    - Blocking IO handling.
 4. Picking and running benchmarks for the evaluation.
    - John believes we want to run indexing benchmarks?
    - YCSB Workloads A and F.
        - Stephen and John both ran them.
        - YCSB Repo has a README file.
 5. Writing a first draft of the paper.
 6. Benchmark competing systems like as uThreads to see how well we compare.
    Golang is well-known, so we may want to benchmark against that as well.
 7. Try an Arachne integration with a third-party application.
 8. Addressed issue of hyperthreads.
    - Want to expose all of the performance-critical stuff for the application.

## In-Progress Tasks

    3, 1, 6, 7