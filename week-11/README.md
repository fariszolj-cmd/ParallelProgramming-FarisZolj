# Week 11 - Slurm

## Setup
I installed Slurm on Ubuntu and used my own computer 


My PC has 4 cores and each core has 2 threads, so 4 x 2 = 8 threads. That is why I used 8 in the scripts

I had to make a couple of changes cause stuff wouldn't work
- I removed the gpu part from the slurmd -C line, because the config has no gpu setup.
- I added SlurmUser=slurm, because slurmctld did not start without it.


![timeout](screenshots/compute_attempt_timeout.png)
![timing](screenshots/timeout_and_timing.png)

## compute.sh
I ran it 3 times with sbatch. squeue shows the job running  and top shows all 8 CPUs working 

![run 1](screenshots/compute_run1.png)
![run 2](screenshots/compute_run2.png)
![run 3](screenshots/compute_run3.png)

## overload.sh
I ran it 3 times with sbatch. top shows 8 stress processes at 100% and all CPUs at 100%.

![run 1](screenshots/overload_run1.png)
![run 2](screenshots/overload_run2.png)
![run 3](screenshots/overload_run3.png)


![no slurm](screenshots/no_scheduler.png)

## salloc with 1 node and 1 thread
![salloc](screenshots/salloc_alloc.png)

With stress on 2 threads, top shows 2 CPUs at 100%.

![2 threads](screenshots/salloc_2threads.png)

With stress on 4 threads, top shows 4 CPUs at 100%.

![4 threads](screenshots/salloc_4threads.png)

So Slurm gave me only 1 thread, but stress still used 2 and 4. This happens because slurm.conf has TaskPlugin=task/none, so Slurm only keeps track of the allocation and does not limit the CPUs. With cgroups it would be limited to 1 CPU.
