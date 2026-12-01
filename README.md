cat > assignment-8/README.md << 'EOF'
# Lab 09: Babel STREAM

Faris Zolj, IT 2004 Parallel Programming

## What I did

I ran the Babel STREAM memory bandwidth benchmark on my CPU and my GPU and compared the results.

- **CPU:** AMD Ryzen 5 3400g
- **GPU:** Asus Radeon RX 570 4 GB strix

I used OpenCL instead of CUDA because i have and amd card so

## Results 

| Kernel | CPU | RX 570 | Speedup |
|---|---|---|---|
| Copy | 14,768 | 172,184 | 11.7x |
| Mul | 14,703 | 172,074 | 11.7x |
| Add | 17,013 | 185,426 | 10.9x |
| Triad | 17,005 | 185,128 | 10.9x |
| Dot | 28,674 | 191,877 | 6.7x |

## Conclusion

The GPU is about 11 times faster than the CPU at moving data (6.7 times faster to be precise) The reason is memory the GPU has its own fast memory that can move up to 224 GB/s while my CPU uses normal RAM that is cheap and slow and  can only move up to 42.7 GB/s. The GPU also makes better use of its speed on Triad it reaches about 83% of its limit, and the CPU only about 40%.


