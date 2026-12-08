# IT 2004 - Parallel Programming (Lab 10)

For this lab I tested all 4 GPU programming models (`openacc`, `omp`, `cuda`, and `ocl`) from the `week-10` branch on my Linux terminal (WSL2 on Windows, without an NVIDIA GPU installed). Below are the screenshots of what happened when I tried to compile and run each one, the reasons why some of them threw errors, a comparison of portability between the models, and a short summary of how GPU architectures changed over the years.

---

## 1. Execution Results and Explanations

### OpenACC (`week-10/openacc`)
![OpenACC Build](screenshots/paralelno%201.png)
![OpenACC Run](screenshots/paralelno%202.png)

* **What happened:** Everything compiled and ran fine with exit code `0` for all 8 executables[cite: 5, 6].
* **Why:** GCC supports OpenACC (`-fopenacc`) out of the box[cite: 6]. Since my laptop doesn't have a GPU set up for offloading here, GCC just compiled the loops to run on my CPU cores instead[cite: 5, 6]. In the compiler output you can see it still parallelized the loops (`assigned OpenACC gang vector loop parallelism` for `parallel loop` and `assigned OpenACC gang loop parallelism` for `kernels`)[cite: 6].
* **Timings:** The normal serial version (`StreamTriad`) took `0.070957 secs`, while the parallel ones (`StreamTriad_par2`–`par4` and `StreamTriad_kern2`–`kern3`) dropped to around `0.0368 – 0.0398 secs`[cite: 5].

---

### OpenMP (`week-10/omp`)
![OpenMP Initial Error](screenshots/paralelno%203.png)
![OpenMP Offload Error](screenshots/paralelno%205.png)
![OpenMP Host Fallback](screenshots/paralelno%204.png)
![OpenMP Stack Fix](screenshots/paralelno%206.png)

* **What happened:** This one failed three different times before I got it to run properly[cite: 1, 2, 3, 4].
* **Why:**
  1. **Unrecognized `-qthreaded` flag:** Just running `make` gave `error: unrecognized command-line option '-qthreaded'`[cite: 4]. That flag is for IBM's XL compiler, not GCC.
  2. **Missing `mkoffload` for NVIDIA:** After taking `-qthreaded` out, linking failed with `could not find accel/nvptx-none/mkoffload`[cite: 2]. The Makefile had `-foffload=nvptx-none` which tries to compile for an NVIDIA GPU, and I don't have the NVIDIA PTX offload backend or CUDA installed[cite: 2]. Changing that flag to `-foffload=disable` made GCC compile it for the CPU instead[cite: 3].
  3. **Segmentation fault (exit code `139`):** When running the programs, `StreamTriad_par2` worked (`0.039185 secs`), but `StreamTriad_par1` crashed with a segfault[cite: 3]. Checking `ulimit -s` showed the default Linux stack limit is 8192 KB (8 MB), which is too small for the big arrays allocated on the stack in `par1`[cite: 8]. Running `(ulimit -s unlimited; ./StreamTriad_par1)` fixed it and it finished in `0.049847 secs` (exit code `0`)[cite: 1].

---

### CUDA (`week-10/cuda`)
![CUDA Build Error](screenshots/paralelno%207.png)
![CUDA & OpenCL Errors](screenshots/paralelno%208.png)

* **What happened:** Failed to compile (`make: nvcc: No such file or directory`, error 127)[cite: 7, 8].
* **Why:** CUDA is a proprietary language made by NVIDIA that only works on NVIDIA GPUs. Unlike OpenACC or OpenMP, it can't just fall back to compiling for the CPU with GCC. You need the NVIDIA CUDA Toolkit (`nvcc` compiler) and an NVIDIA GPU with CUDA drivers installed, which aren't on my machine[cite: 7, 8].

---

### OpenCL (`week-10/ocl`)
![OpenCL Build Error](screenshots/paralelno%208.png)

* **What happened:** Failed to compile (`fatal error: CL/cl.h: No such file or directory`, error 1)[cite: 7].
* **Why:** Even though OpenCL is an open standard that works across CPUs and GPUs from different brands (NVIDIA, AMD, Intel), it's a low-level native API instead of a compiler directive. To build OpenCL C code, you need the OpenCL header files (`opencl-headers` for `<CL/cl.h>`) and an OpenCL runtime/driver installed on Linux, which aren't installed on my setup[cite: 7].

---

## 2. Portability of Performance Models

When looking at portability, there is a difference between **functional portability** (whether the code compiles and runs on different hardware) and **performance portability** (whether it actually runs fast on different hardware without rewriting the code):

* **OpenACC:** Good portability. You keep regular C/C++/Fortran code and add `#pragma acc` directives. If there's no GPU available, GCC can still fall back to running it on the CPU like in my test. Using `#pragma acc parallel loop` is also more consistent across compilers than `#pragma acc kernels`.
* **OpenMP:** Very high portability. Since OpenMP is already used for CPU threads and added GPU offloading (`#pragma omp target...`), the same standard works on CPUs as well as NVIDIA, AMD, and Intel GPUs. The main downside is that getting good GPU speed usually takes long, complicated directives.
* **CUDA:** No portability across brands. It only runs on NVIDIA GPUs and requires `nvcc` plus separate `.cu` kernel files. It gives the best control and speed on NVIDIA hardware, but won't run on anything else without rewriting or porting it (for example with HIP).
* **OpenCL:** High hardware portability, lower convenience. It is an open standard that runs on CPUs, GPUs, and FPGAs from almost any vendor, so it works everywhere. However, the setup code is very long, and code tuned for one GPU brand often doesn't get the best performance on another brand without tweaking it again.

---

## 3. Bonus: How GPU Architectures Changed Over the Years

GPUs started out as chips made only for 3D graphics in video games, and slowly turned into the parallel processors used for science and AI today:

1. **Fixed-Function Graphics (Late 1990s):** Early GPUs (like the GeForce 256) had rigid, hardwired circuits where one part only handled triangle positions (vertices) and another only colored pixels. You couldn't run general math programs on them.
2. **Programmable Shaders (Early 2000s):** Those fixed stages were replaced with programmable "shaders," letting programmers write small custom code for lighting and pixel effects, which was the first step toward doing general math on a GPU.
3. **Unified Shaders & CUDA / GPGPU Era (2006–2011 – *Tesla & Fermi*):** Instead of separate vertex and pixel cores, GPUs combined them into identical general-purpose cores. With NVIDIA's **Fermi** architecture, GPUs also got proper L1/L2 caches, ECC memory, and fast 64-bit (`double`) math, making them good enough for real scientific programs like the `StreamTriad` benchmark in this lab.
4. **Better Memory Bandwidth & Interconnects (2012–2016 – *Kepler, Maxwell, Pascal*):** As the cores got faster, moving data became the main bottleneck. **Pascal** introduced **HBM2** (stacking memory chips vertically right next to the GPU for way higher bandwidth) and **NVLink** so multiple GPUs could send data to each other much faster than over a regular PCIe slot.
5. **Tensor Cores & AI (2017–2022 – *Volta, Turing, Ampere, Hopper*):** Normal GPU cores calculate one number at a time, while AI needs to multiply whole matrices of numbers at once. **Volta** added **Tensor Cores**, which are specialized hardware units built just for matrix multiplication. Later architectures (**Ampere**, **Hopper**) added support for smaller data types (`FP16`, `BF16`, `FP8`) and a **Transformer Engine** to speed up modern AI models.
6. **Chiplets & CPU-GPU Superchips (2024–2026 – *Blackwell & AMD Instinct MI300*):** Single GPU chips hit the size limits of what can be manufactured on one piece of silicon. Modern GPUs connect multiple smaller dies ("chiplets") together at very high speeds so they act like one massive GPU, and often put a CPU and GPU on the exact same board sharing memory—which avoids the slow CPU-to-GPU data transfer bottleneck we learned about in this lab.
