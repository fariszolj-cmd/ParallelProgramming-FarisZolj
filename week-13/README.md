# Week 13: Word Count with MapReduce

## Test setup

- CPU: AMD Ryzen 5 3400G (4 physical cores, 8 threads)
- OS: Ubuntu, gcc 15.2.0, Open MPI
- Dataset: 2808 `.txt` files, 197,572,278 words, 9,631,226 unique words
- All programs compiled with `-O3`. Each timing below is from a single run.

## 1. Screenshots

### Example_01 (sequential)

```bash
gcc -O3 sequential_wordcount.c -o wordcount
time ./wordcount ~/parallel/D1.7GB
```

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

1. **File list:** process 0 reads the folder and broadcasts the file names to all processes (`MPI_Bcast`).
2. **Distribution:** each process takes a contiguous block of files. The split is by number of files, not by size, so the load may not be perfectly even.
3. **Map:** each process counts the words of its own files in its own hash table, without communicating.
4. **Totals:** the word counts of all processes are added with `MPI_Reduce`.
5. **Gather (shuffle):** each process turns its table into an array of (word, count) pairs and sends it to process 0 (`MPI_Gatherv`).
6. **Reduce:** process 0 merges equal words, sorts them by count and prints the top 20.

Only the map step is parallel. The final merge and sort run on process 0 alone, which limits the speedup.

The first "Unique words" line printed by the parallel program is only process 0's local count. The value in the performance summary is the correct global one.

## 3. Different numbers of processes

Times are the `real` value from `time`.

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
- The speedup at 2 and 4 processes is higher than the process count. A likely reason is the fixed hash table size (1,000,003 buckets): with one process, 9.6 million unique words give long chains, while smaller per-process tables are faster to search.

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

`Example_02/mpi_wordcount_compare.c` can group with either method:

```bash
mpicc -O3 mpi_wordcount_compare.c -o wc_hash
mpicc -O3 -DUSE_SORT mpi_wordcount_compare.c -o wc_sort
```

With `-DUSE_SORT`, process 0 sorts the gathered (word, count) pairs by word with `qsort` and adds up neighbouring equal words. Only this final grouping changes. The local counting in each process still uses a hash table.

| Method (4 processes) | Grouping time (s) | Total time (s) |
|---|---|---|
| Hash table | 1.51 | 25.48 |
| Sorting | 7.59 | 35.59 |

![Hash table and sorting](screenshots/4-sorting.png)

**Yes, the execution times are different.** Grouping by sorting was about 5 times slower, and the whole run about 10 s longer.

A hash table finds a word in constant time on average, so grouping grows roughly linearly with the number of pairs (long chains make it slower). Sorting needs O(n log n) string comparisons and also moves whole records in memory. Sorting does return the words in alphabetical order, but this task does not need that, because the results are ordered by count afterwards.
