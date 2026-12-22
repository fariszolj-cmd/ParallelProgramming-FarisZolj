# Lab 12 – Parallel File I/O (Assignment 11)

**Student:** Faris Zolj
**Machine:** AMD Ryzen 5 3400G (4 cores / 8 threads), 16 GB RAM, Ubuntu, Open MPI
**Dataset:** `temperature_data.csv`, 15,000,000 records, ~880 MB (made with `file_generator.c` using the default arguments)

## How to run

```bash
cd week-12
gcc -O2 -o file_generator file_generator.c -lm && ./file_generator   # makes ../temperature_data.csv for the examples
cd Example_01 && make && mpirun -n 4 ./version1
# 8 processes (hardware threads):
mpirun --use-hwthread-cpus -n 8 ./version1
```

The same commands work for `Example_02` (`version2`), `Example_03` (`version3`) and `Example_04` (`version4`).
The full program output for each run is in `results/`, and the screenshots are in `screenshots/`.

## Results

| Processes | Example | Read (s) | Compute (s) | Write (s) | Total (s) | Write BW (MB/s) |
|---|---|---|---|---|---|---|
| 1 | Ex01 serial      | 16.52 | 0.047 | 0.355 | 17.44 | 966.5 |
| 1 | Ex02 independent | 16.31 | 0.048 | 0.057 | 16.94 | 6039.6 |
| 1 | Ex03 collective  | 16.31 | 0.049 | 0.122 | 17.04 | 2821.2 |
| 2 | Ex01 serial      | 16.82 | 0.025 | 2.386 | 19.83 | 143.9 |
| 2 | Ex02 independent |  8.52 | 0.025 | 0.302 |  9.24 | 1135.2 |
| 2 | Ex03 collective  |  8.50 | 0.025 | 0.250 |  9.21 | 1375.3 |
| 4 | Ex01 serial      | 17.22 | 0.013 | 1.606 | 19.46 | 213.7 |
| 4 | Ex02 independent |  4.61 | 0.013 | 0.425 |  5.29 | 807.1 |
| 4 | Ex03 collective  |  4.64 | 0.013 | 0.524 |  5.39 | 655.3 |
| 8 | Ex01 serial      | 23.26 | 0.008 | 1.385 | 25.62 | 247.9 |
| 8 | Ex02 independent |  4.25 | 0.009 | 0.620 |  5.24 | 554.1 |
| 8 | Ex03 collective  |  4.22 | 0.008 | 0.679 |  5.13 | 505.9 |

<!-- The screenshots are separate reruns, so their numbers differ a little from this table. -->

## Screenshots

| | |
|---|---|
| Dataset generation | ![](screenshots/01_generate_csv.png) |
| Example_01, 4 processes | ![](screenshots/ex01_np4.png) |
| Example_02, 4 processes | ![](screenshots/ex02_np4.png) |
| Example_03, 4 processes | ![](screenshots/ex03_np4.png) |
| Example_01, 8 processes | ![](screenshots/ex01_np8.png) |
| Example_02, 8 processes | ![](screenshots/ex02_np8.png) |
| Example_03, 8 processes | ![](screenshots/ex03_np8.png) |
| Example_04, 8 processes (optional) | ![](screenshots/ex04_np8.png) |

---

## 1. Main differences between the executions

All four programs read the same CSV, compute a simple per-record transformation, and write temperature, humidity and pressure (15M doubles each, ~360 MB) to a binary file. They differ in **who does the I/O and how**:

- **Example_01 (serial I/O):** only rank 0 opens and parses the CSV. It then `MPI_Scatter`s the three arrays to the other ranks, everyone computes on their part, and the results come back to rank 0 with `MPI_Gather`. Rank 0 writes the whole output file with `fwrite`. The parallelism only covers the compute step.
- **Example_02 (independent MPI-IO):** every rank opens the CSV itself, skips to its own range of lines and parses only that part. No data is sent between ranks. Each rank writes its block straight into the shared output file with `MPI_File_write_at` at an offset it calculates itself, without coordinating with the others.
- **Example_03 (collective MPI-IO):** reading works the same way as in Ex02, but the write is collective. The file is pre-sized with `MPI_File_set_size`, each rank sets a file view (`MPI_File_set_view`) and all ranks call `MPI_File_write_all` together. ROMIO hints (`collective_buffering`, `cb_buffer_size` = 16 MB, `cb_nodes`, `romio_cb_write`) turn on two-phase I/O, where a few aggregator processes gather the data and do larger, combined writes.
- **Example_04 (optional):** this one shows a 2D domain decomposition with halo cells. It uses `MPI_Type_create_subarray` to describe the interior of each local grid (in memory) and its position in the global grid (in the file), so a single `MPI_File_write_all` writes only the useful data, without the halos and without manual packing.

## 2. Difference between the execution times

- **Read time dominates everything.** At 1 process every version spends ~16.3–16.5 s reading and parsing the CSV, while compute takes ~0.05 s and writing 0.06–0.36 s. The total time is therefore basically the read time.
- **Ex01 does not scale at all, and actually gets slower:** 17.4 s → 19.8 s → 19.5 s → 25.6 s for 1/2/4/8 processes. Its read stays at ~17 s (23 s at 8), because rank 0 always parses the whole file, and on top of that it pays for Scatter/Gather and the 360 MB serial write (1.4–2.4 s with more than one rank).
- **Ex02 and Ex03 scale almost linearly up to 4 processes:** read time goes 16.3 → 8.5 → 4.6 s, total time 17 → 9.2 → 5.3 s (about **3.2× speedup at 4 processes**). From 4 to 8 processes there is almost no further gain (5.29 → 5.24 s for Ex02, 5.39 → 5.13 s for Ex03). The 3400G has only 4 physical cores, and the extra 4 hardware threads share the same cores. Also, every rank still has to `fgets` through all the lines before its own range, so that skipping cost grows with rank number.
- **Compute scales perfectly** (0.047 → 0.025 → 0.013 → 0.008 s), but it is so small that it has no effect on the total.
- **Write time increases with more processes** for Ex02/Ex03 (0.06 → 0.30 → 0.43 → 0.62 s for Ex02), even though the amount of data stays the same. More writers are competing for one local SSD and the same file. At 1 process the write mostly lands in the OS page cache, which is why the reported "bandwidth" of 6 GB/s is higher than the disk can actually do.
- **Ex02 and Ex03 are within a few percent of each other** in all runs. Ex03 is slightly faster at 2 and 8 processes, Ex02 at 1 and 4.

## 3. Why Example_01 is so much slower than Example_02 / Example_03

Example_01 has a **serial bottleneck at rank 0**:

1. **Reading is not parallel.** Rank 0 parses all 15M lines by itself with `fscanf`, which takes ~16–17 s no matter how many processes there are. In Ex02/Ex03 every rank parses only `1/nprocs` of the lines, so the read drops to 8.5 s (2 procs) and 4.6 s (4 procs).
2. **Extra communication.** The data goes rank 0 → all ranks (`MPI_Scatter`, 3 arrays) and back again (`MPI_Gather`, 3 arrays). That is about 720 MB of extra traffic that Ex02/Ex03 never send, because each rank reads and writes its own data.
3. **Writing is serial too.** Only rank 0 writes the 360 MB with `fwrite`, while the other ranks just wait. With 2+ processes this took 1.4–2.4 s, compared with 0.25–0.68 s for the MPI-IO versions.
4. **Memory and core contention.** Rank 0 needs buffers for the entire dataset (`all_*` and `global_*` arrays). At 8 processes it also shares its physical core with another rank (hyperthreading), which is why its read got even slower (23.3 s).

So by Amdahl's law Ex01 can never get faster than ~17 s on this dataset, while Ex02/Ex03 parallelise the part that actually costs time. At 4 processes that gives 19.5 s vs 5.3 s, about **3.7× faster**, and at 8 processes 25.6 s vs 5.1–5.2 s, about **5× faster**.

## 4. What Example_03 improves (hints)

Example_03 changes the write from independent to **collective** and gives the MPI-IO library more information so it can optimise:

- **`MPI_File_write_all` (collective):** all ranks enter the write together, so the library knows the whole access pattern at once and can plan it, instead of handling unrelated requests one by one.
- **Two-phase / collective buffering** (`collective_buffering=true`, `romio_cb_write=enable`): first the data is shuffled over the network to a few **aggregator** processes, then the aggregators write large contiguous blocks to the file. This turns many small or scattered writes into a few big sequential ones and reduces lock contention on the file system.
- **`cb_buffer_size = 16 MB`:** the size of the buffer each aggregator collects before writing. Bigger buffers mean fewer, larger I/O requests.
- **`cb_nodes`:** how many aggregators to use. Fewer writers means less contention on the file and the storage servers.
- **`MPI_File_set_view` with an offset:** each rank describes its region of the file once, so the write calls only need a count, not explicit offsets, and the library can see where every rank's data goes.
- **`MPI_File_set_size`:** pre-allocates the output file, so the file doesn't have to grow during the parallel write.

On a parallel file system (Lustre, GPFS) with many nodes, and especially with small or non-contiguous pieces of data, these improvements make a big difference.

## 5. Example_02 vs Example_03: why 02 can win, and when 03 fits better

**Why Example_02 can be just as fast or faster here:**

- **The access pattern is already ideal.** Each rank writes one large contiguous block per array (`my_count` doubles at its own offset). Two-phase I/O is meant to combine small, interleaved pieces, but here there is nothing to combine. Shuffling data to aggregators would only add an extra copy.
- **Synchronisation overhead.** Collective calls make all ranks wait for each other, and Ex03 also calls `set_size` and three `set_view`s. At 1 process this overhead shows clearly: 0.122 s for Ex03 vs 0.057 s for Ex02.
- **One machine, one SSD, page cache.** There is no parallel file system with lock servers or multiple storage targets, so the problems collective I/O solves (lock contention, many clients hitting many servers) don't exist here. Writes mostly go into the kernel page cache anyway.
- **Writing is a tiny share of the runtime.** It takes 0.06–0.7 s out of 5–17 s. Read/parse time dominates, and it is identical in both versions, so the totals end up within a few percent (5.29 vs 5.39 s at 4 procs, 5.24 vs 5.13 s at 8).

**When Example_03 is the better choice:**

- **Non-contiguous or interleaved data,** for example writing a struct-of-arrays as records, 2D/3D subarrays like Example_04, or block-cyclic distributions where each rank owns many small pieces. Collective buffering merges them into big sequential writes.
- **Parallel file systems on clusters** (Lustre, GPFS, BeeGFS) with many nodes and hundreds or thousands of processes. Aggregators reduce the number of clients hitting the storage servers and avoid lock conflicts on shared stripes.
- **Many small writes per process,** where independent I/O would produce a flood of tiny requests.
- **Tuning on a real system:** hints like `cb_nodes` and `cb_buffer_size` can be matched to the file system's stripe count and stripe size.

In short, Ex02 is fine (and simpler) when each process writes one big contiguous chunk on a single machine. Ex03 is the scalable choice for complex access patterns and large clusters.
