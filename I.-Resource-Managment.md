**1. Thread Counts:**
* Low (1 thread)
* Medium (4 threads)
* High (8 threads)
* Custom (1-1000 threads)

ClatsCracker uses Python’s _ThreadPoolExecutor_ to parallelize tasks, optimizing performance for large-scale dictionary attacks or brute-force attempts. Thread locks (_progress_lock_ and _found_lock_) ensure data consistency.