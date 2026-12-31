# Image Convolution on FPGA, CPUs, and GPUs

**Course:** ECE 1756 – Reconfigurable Computing  
**Institution:** University of Toronto  
**Term:** Fall 2025  
**Author:** Kuan-Yu Chang  

## Overview
This project implements and evaluates a **3×3 image convolution engine** across three computing platforms:
- **FPGA (Intel Arria 10 GX)**
- **CPU (Intel Core i7-11700)**
- **GPU (NVIDIA RTX 3070)**

The goal is to compare **performance, power efficiency, and area efficiency** between hardware-accelerated and general-purpose computing approaches. The FPGA implementation emphasizes **deep pipelining and parallelism**, while the CPU and GPU implementations rely on software optimization and parallel execution models.

---

## Key Features
- Fully pipelined **FPGA convolution engine**
- Processes **512-pixel-wide images** of arbitrary height
- **1 pixel per cycle throughput** after pipeline fill
- Parallel **9-multiplier datapath** with multi-level adder tree
- Detailed comparison against optimized CPU and GPU implementations

---

## Repository Structure
```text
.
├── docs/
│   ├── report.pdf       Full lab report
│   └── diagrams/        Comparison diagrams (PNG)
├── fpga/
│   ├── rtl/             Convolution engine (SystemVerilog)
│   ├── tb/              Self-checking testbench
│   ├── tests/           Input images and golden outputs (PGM)
│   ├── quartus/         Quartus project, settings and timing constraints
│   └── reports/         Synthesis, fitter and power reports
└── software/            CPU (C++/AVX/OpenMP) and GPU (CUDA) implementations
```

## Getting Started

### Simulate the FPGA design
With ModelSim or Questa, from the `fpga/` directory:

```sh
vlib work
vlog -sv rtl/lab2.sv tb/lab2_tb.sv
vsim -c lab2_tb -do "run -all; quit -f"
```

The testbench compares every output pixel with the golden image and prints `TEST PASSED` or `TEST FAILED`. To run a different test, uncomment its block in `fpga/tb/lab2_tb.sv`. When simulating from another directory, including through Quartus NativeLink, set the testbench's `PROJECT_DIR` parameter to the absolute path of `fpga/`.

### Synthesize
Open `fpga/quartus/lab2.qpf` in Quartus Prime Standard 20.1 (Arria 10 device support required).

### Run the CPU and GPU versions
See [software/README.md](software/README.md).

---

## How the Three Compare
Yellow marks where the multiply-adds happen.

### Flow chart
The FPGA repeats every step on each clock, the CPU loops over every multiply-add, and the GPU gives each output pixel its own thread. The GPU block count is for a 512×512 image with 64 filters.

![Flow charts of the FPGA, CPU and GPU implementations side by side](docs/diagrams/flowchart.png)

### Structure
![Structure of the FPGA, CPU and GPU implementations, from pixel storage to output](docs/diagrams/structure.png)

### Timing
![FPGA pipeline timing: 5-clock latency, then one pixel per clock](docs/diagrams/timing-fpga.png)

![CPU timing, one pixel after another, and GPU timing, 1024 threads per block in step](docs/diagrams/timing-cpu-gpu.png)

---

## FPGA Design

### Architecture
- **Input buffering:**  
  A serial-in/parallel-out (SIPO) shift register stores pixels across image rows to support overlapping 3×3 windows.
- **Datapath:**  
  - 9 parallel multipliers  
  - 3-level adder tree  
  - Fully pipelined to ensure correct timing and high throughput
- **Control logic:**  
  Pixel and row counters manage padding and output validity
- **Output:**  
  Results are clamped to 8-bit grayscale values (0–255)

### Performance (FPGA)
| Metric | Value |
|------|------|
| Max Frequency | **442.28 MHz** |
| ALM Usage | 2,220 |
| DSP Usage | 9 |
| Throughput (single module) | **7.47 GOPS** |
| Throughput (full device, est.) | **1.25 TOPS** |
| Dynamic Power (single module, est.) | **~226 mW** |
| Total Power (full device, est.) | **~25 W** |
| Energy Efficiency (full device, est.) | **~50 GOPS/W** |

Power is scaled from the 50 MHz Quartus power analysis (`fpga/reports/lab2.pow.rpt`) to 442.28 MHz. The full-device figures assume 168 modules and have not been verified by building that design.

These values differ from the lab report (108 mW, 12.66 W and 104.4 GOPS/W). The report did not scale routing power with frequency and left out the 1.71 W of device static power. Its 104.4 GOPS/W also used 11.98 W instead of its own 12.66 W total.

---

## CPU & GPU Implementations

### CPU
- Nested-loop convolution with optional vectorization
- Tested with compiler optimizations (`O2`, `O3`)
- Multi-threaded execution using 4 threads

### GPU
- CUDA-based convolution
- Uses thread blocks and shared memory
- Optimized for data reuse and parallel execution

### Runtime Comparison (512×512 image)
| Platform | 1 filter | 64 filters |
|--------|--------|--------|
| GPU | 0.015 ms | 0.49 ms |
| CPU (O3, 1 thread) | 0.53 ms | 33.87 ms |
| CPU (O3, 4 threads) | 0.53 ms | 33.81 ms |
| FPGA, 1 module | 0.60 ms (calculated) | 38.2 ms (calculated, one filter after another) |
| FPGA, 64 modules in parallel | – | 0.60 ms (projected, not built) |

- **FPGA:** 264,243 simulated cycles at the 442.28 MHz maximum frequency, not measured on a board. One module applies one filter at a time. The report estimates that up to 168 modules fit on the device.
- **GPU:** kernel time only, excluding memory copies.
- **CPU:** basic (non-intrinsics) version. The 4-thread run shows almost no speedup over 1 thread.

---

## Evaluation Summary
- **FPGA** delivers the **highest energy and area efficiency**
- **GPU** offers strong performance but at significantly higher power
- **CPU** performance improves with optimization but remains limited by general-purpose overhead

The FPGA outperforms CPU and GPU in efficiency because it executes **only the operations required for convolution**, without control-flow or scheduling overhead.
