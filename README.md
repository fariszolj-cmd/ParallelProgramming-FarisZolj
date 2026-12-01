cat > assignment-8/README.md << 'EOF'
# Lab 09: Babel STREAM

Faris Zolj, IT 2004 Parallel Programming

## What I did

I ran the Babel STREAM memory bandwidth benchmark on my CPU and my GPU and compared the results.

- **CPU:** AMD Ryzen 5 3400G, OpenMP version (built and run in WSL2 Ubuntu)
- **GPU:** AMD Radeon RX 570 4 GB, OpenCL version (run on Windows)

I used OpenCL instead of CUDA because the RX 570 is an AMD card. I did not use the integrated Vega 11 GPU.

## Results (MBytes/sec)

| Kernel | CPU | RX 570 | Speedup |
|---|---|---|---|
| Copy | 14,768 | 172,184 | 11.7x |
| Mul | 14,703 | 172,074 | 11.7x |
| Add | 17,013 | 185,426 | 10.9x |
| Triad | 17,005 | 185,128 | 10.9x |
| Dot | 28,674 | 191,877 | 6.7x |

## Conclusion

The GPU is about 11x faster on Copy, Mul, Add and Triad, and 6.7x faster on Dot. Its dedicated GDDR5 memory has a much higher peak bandwidth (224 GB/s) than my dual-channel DDR4-2666 system RAM (42.7 GB/s). The GPU reaches about 83% of its peak on Triad, and the CPU about 40% of its peak.

## Files

- results/: raw output of the CPU run (omp.txt) and two GPU runs (ocl.txt, ocl2.txt)
- screenshots/: screenshots of the runs
EOF
