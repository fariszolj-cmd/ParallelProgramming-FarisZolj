# IT 2004 - Parallel Programming (Lab 10)

I tested all 4 GPU programming models (`openacc`, `omp`, `cuda`, and `ocl`) on my Linux terminal without an NVIDIA GPU installed. Here are the screenshots, why some of them failed, how they compare for portability, and a simple breakdown of how GPUs changed over time.

---

## 1. Results and Why They Failed or Worked

### OpenACC
![OpenACC Build](screenshots/paralelno%201.png)
![OpenACC Run](screenshots/paralelno%202.png)

Everything compiled and ran without errors. Since I don't have a GPU set up here, GCC just ran the OpenACC loops on my CPU cores instead. The basic version took `0.070957 secs` and the parallel ones took around `0.037 – 0.039 secs`.

### OpenMP
![OpenMP Initial Error](screenshots/paralelno%203.png)
![OpenMP Offload Error](screenshots/paralelno%205.png)
![OpenMP Host Fallback](screenshots/paralelno%204.png)
![OpenMP Stack Fix](screenshots/paralelno%206.png)

This one failed three times before working:
* First, `make` failed because the `-qthreaded` flag in the Makefile is for IBM's compiler, not GCC.
* Second, it failed because the Makefile tried to build for an NVIDIA GPU (`-foffload=nvptx-none`), and I don't have NVIDIA tools or a GPU installed. Changing it to `-foffload=disable` made it run on the CPU instead.
* Third, `StreamTriad_par1` crashed with a segmentation fault because the arrays were too big for Linux's default 8 MB stack limit. Running `ulimit -s unlimited` fixed it and it finished in `0.049847 secs`.

### CUDA
![CUDA Build Error](screenshots/paralelno%207.png)
![CUDA & OpenCL Errors](screenshots/paralelno%208.png)

Failed to build because `nvcc` wasn't found. CUDA only works on NVIDIA GPUs and needs NVIDIA's own compiler and drivers installed, so it can't just fall back to my CPU like OpenACC or OpenMP.

### OpenCL
![OpenCL Build Error](screenshots/paralelno%208.png)

Failed to build because `CL/cl.h` was missing. Even though OpenCL works on CPUs and GPUs from any brand (like NVIDIA, AMD, or Intel), you still need to install the OpenCL headers and drivers on Linux first, which I don't have.

---

## 2. Portability Comparison

* **OpenACC:** Pretty portable. You just add `#pragma acc` lines to normal C code, and if there is no GPU, the compiler can still run it on the CPU like what happened in my test.
* **OpenMP:** Very portable. It works on CPUs as well as NVIDIA, AMD, and Intel GPUs, though getting the best GPU speed takes longer directives.
* **CUDA:** Not portable at all. It only runs on NVIDIA GPUs and won't work on anything else without rewriting the code.
* **OpenCL:** Runs on almost any hardware (CPUs, GPUs from any brand), so it's very portable, but the setup code is super long and you usually have to tweak it for each brand to get good speed.

---

## 3. Bonus: How GPUs Changed Over Time

GPUs started out only for video game graphics and slowly became the main chips for science and AI:

* **Late 1990s (Fixed graphics):** Early GPUs had rigid circuits that could only draw triangles and color pixels for games—you couldn't run general math on them.
* **Early 2000s (Programmable shaders):** They added small customizable programs called "shaders" for lighting effects, which was the first step toward doing general math on a GPU.
* **2006–2011 (Unified cores & CUDA):** Instead of separate graphics parts, GPUs merged everything into identical general-purpose cores and added caches and 64-bit math so people could run real science programs on them.
* **2012–2016 (Faster memory):** GPUs got way faster at math, so companies stacked high-speed memory right next to the chip (HBM2) and added faster links (NVLink) so data wouldn't get stuck waiting.
* **2017–2022 (Tensor Cores & AI):** GPUs added special cores built just for multiplying big grids of numbers (matrices) at once, which was what made modern AI and LLMs fast.
* **2024–Now (Chiplets & Superchips):** Single chips hit their physical size limit, so modern GPUs connect multiple smaller chips together to act like one giant GPU, and often put the CPU and GPU right next to each other sharing memory so data doesn't have to travel slowly back and forth.
