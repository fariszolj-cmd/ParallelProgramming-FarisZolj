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

TODO

## 2. Difference between the execution times

TODO

## 3. Why Example_01 is so much slower than Example_02 / Example_03

TODO

## 4. What Example_03 improves (hints)

TODO

## 5. Example_02 vs Example_03: why 02 can win, and when 03 fits better

TODO
