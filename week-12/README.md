So i had these specs:
cpu : ryzen 5 3400g 4 cores 8 threads
ram: 16gb ddr4 2666mhz
os: Ubuntu

so i got these results here this is just copied from the terminal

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

 Screenshots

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

1 - Main differences

All 4 programsdo the same thing they read the CSV and do a small calculation and write the results to a binary file The difference is who does the reading and writing.

In Example 1 only rank 0 reads the file then it sends parts of the data to the other processes, they calculate, send it back, and rank 0 writes everything. So only the calculation is parallel 

In Example 2 every process reads its own part of the CSV and writes its own part to the output file. They don't send each other any data.

Example 3 reads the same way as Example 2, but all processes write together with MPI_File_write_all. It also uses hints that tell MPI how to do the writing better.




2 - Execution times

Almost all of the time goes to reading the CSV  With 1 process it takes about 16 s while the calculation takes only 0.05 s and writing takes less than 0.4 s.

Example 1 doesn't get faster with more processes, it actually gets slower. It goes from 17.4 s with 1 process to 25.6 s with 8

Examples 2 and 3 get a lot faster, from about 17 s with 1 process to about 5.3 s with 4. With 8 processes there is almost no improvement because the CPU only has 4 real cores. Writing gets a bit slower with more processes because they all write to the same SSD. Examples 2 and 3 have almost the same times.

3 - Why Example 1 is slower

Because rank 0 does almost everything. It reads all 15 million lines alone while the others wait, so adding more processes doesn't help. It also loses time sending the data out and getting it back, and then it writes the whole file alone too. In Examples 2 and 3 the reading is split between the processes, and reading is the slowest part. With 4 processes it's 19.5 s vs about 5.3 s, and with 8 it's 25.6 s vs about 5.2 s.

4 - Example 3 improvement

In Example 3 all processes write together, so MPI knows what everyone wants to write and can plan it better. A few processes  collect the data from the others and write it in big pieces instead of a lot of small ones the file size is also set at the start, so the file doesn't have to grow during writing. This helps the most on big clusters.

5 - Example 2 vs Example 3

Example 2 can be just as fast or faster here because each process already writes one big block per array, so there is nothing to combine. Example 3 has some extra work because the processes have to wait for each other and set things up with 1 process the write takes 0.122 s in Example 3 and 0.057 s in Example 2 Also, this is one computer with one SSD, so the problems that Example 3 solves don't really show up writing is a tiny part of the total time anyway.

Example 3 is better when the data is split into many small pieces that are mixed together or on a big cluster with a lot of processes writing to the same file. So for one computer and big blocks Example 2 is enough and it's simpler, but for big systems Example 3 is better
