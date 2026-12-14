# Week 11 - Slurm

## Setup
I installed Slurm on Ubuntu and used my own computer data in slurm.conf.

I got the data with these commands: hostname, nproc and sudo slurmd -C.
- hostname: faris-System-Product-Name (I put it in the config)
- nproc: 8
- slurmd -C: CPUs=8 Boards=1 SocketsPerBoard=1 CoresPerSocket=4 ThreadsPerCore=2 RealMemory=15406

My PC has 4 cores and each core has 2 threads, so 4 x 2 = 8 threads. That is why I used 8 in the scripts (8 workers in compute.sh, stress --cpu 8 in overload.sh and -n 8).

Small changes I had to make:
- I removed the gpu part from the slurmd -C line, because the config has no gpu setup.
- I added SlurmUser=slurm, because slurmctld did not start without it.
- In compute.sh I changed 50000 to 1000. With 50000 the job stopped after 5 minutes (time limit). One bc calculation takes about 0.045 s, so 50000 would need around 38 minutes.

![timeout](screenshots/compute_attempt_timeout.png)
![timing](screenshots/timeout_and_timing.png)

## compute.sh
I ran it 3 times with sbatch. squeue shows the job running (R) and top shows all 8 CPUs around 90%.

![run 1](screenshots/compute_run1.png)
![run 2](screenshots/compute_run2.png)
![run 3](screenshots/compute_run3.png)

## overload.sh
I ran it 3 times with sbatch. top shows 8 stress processes at 100% and all CPUs at 100%.

![run 1](screenshots/overload_run1.png)
![run 2](screenshots/overload_run2.png)
![run 3](screenshots/overload_run3.png)

## What if I run overload.sh without Slurm?
I ran it in 2 terminals at the same time. Both started right away, so there were 16 stress processes on 8 threads. Every process only got around 50% CPU.

Both finished after 60 seconds, so the result looks the same. But it is not really the same, because each one did only about half of the work, they slowed each other down. With Slurm the second job waits in the queue until the first one is done, so every job gets the full CPU.

![no slurm](screenshots/no_scheduler.png)

## salloc with 1 node and 1 thread
![salloc](screenshots/salloc_alloc.png)

With stress on 2 threads, top shows 2 CPUs at 100%.

![2 threads](screenshots/salloc_2threads.png)

With stress on 4 threads, top shows 4 CPUs at 100%.

![4 threads](screenshots/salloc_4threads.png)

So Slurm gave me only 1 thread, but stress still used 2 and 4. This happens because slurm.conf has TaskPlugin=task/none, so Slurm only keeps track of the allocation and does not limit the CPUs. With cgroups it would be limited to 1 CPU.
