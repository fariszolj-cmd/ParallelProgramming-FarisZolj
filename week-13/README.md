
## 1. Screenshots

### Example_01 



![Sequential run](screenshots/1-sequential.png)

### Example_02 (parallel)

```bash
mpicc -O3 mpi_wordcount.c -o wordcount
mpirun --oversubscribe -np 8 ./wordcount ~/parallel/D1.7GB
```

`--oversubscribe` is needed because Open MPI offers one slot per physical core, and this CPU has 4.

![Parallel run](screenshots/2-parallel.png)

## 2. How the parallel version differs from the sequential one

The sequential program reads every file one after another and counts all words in a single hash table.

The parallel program splits the work among MPI processes:


Only the map step is parallel. The final merge and sort run on process 0 alone, which limits the speedup

The first "Unique words" line printed by the parallel program is only process 0's local count

## 3. Different numbers of processes

Times are the real value from time

| Processes | Time (s) | Speedup vs 1 process |
|---|---|---|
| 1 | 98.15 | 1.00 |
| 2 | 42.33 | 2.32 |
| 4 | 24.21 | 4.05 |
| 8 | 20.77 | 4.73 |
| 16 | 21.65 | 4.53 |

![Process count comparison](screenshots/3-processes.png)

- Time drops sharply up to 4 processes, the number of physical cores.
- 8 processes use the extra hardware threads and gain only a little.
- 16 processes are more than the CPU can run at once, so the time gets slightly worse.
- The speedup at 2 and 4 processes is higher than the process count. 

## 4. Sequential compared with parallel

The sequential run took 83.70 s.

| Version | Time (s) | Speedup vs sequential |
|---|---|---|
| Sequential | 83.70 | 1.00 |
| Parallel, 1 process | 98.15 | 0.85 |
| Parallel, 2 processes | 42.33 | 1.98 |
| Parallel, 4 processes | 24.21 | 3.46 |
| Parallel, 8 processes | 20.77 | 4.03 |
| Parallel, 16 processes | 21.65 | 3.87 |

All runs found the same number of total and unique words. The top 20 words of the sequential run and the 8-process run are identical.

With 1 process the MPI version is slower than the sequential one, because it does the same counting and then also copies, gathers and merges the results. The best result was about 4 times faster, with 8 processes.

## 5. Sorting instead of a hash table for grouping

`Example_02/mpi_wordcount_compare.c` 



| Method (4 processes) | Grouping time (s) | Total time (s) |
|---|---|---|
| Hash table | 1.51 | 25.48 |
| Sorting | 7.59 | 35.59 |

![Hash table and sorting](screenshots/4-sorting.png)
