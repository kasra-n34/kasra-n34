# Hi, I'm Kasra Noyan

Final-year Computer Engineering student at McMaster University (graduating **April 2027**). I build across the hardware and software boundary: embedded firmware, GPU and CPU performance work, and backend services.

**Looking for full-time new grad roles starting May 2027** in embedded and firmware, GPU and performance engineering, or backend software. Canadian citizen, based in the Greater Toronto Area.

[LinkedIn](https://www.linkedin.com/in/kasra-noyan-1b105421b) · kasra.noyan@gmail.com

---

### Experience

- **Associate Software Engineer (Co-op), Flipp** (Sept 2025 to Aug 2026): built and shipped a Go MCP server that exposes Flipp's creative advertisement API to AI agents, secured with Auth0 OAuth 2.0. Owned observability for the Ad Demand team; Datadog dashboards and monitors helped cut ad load latency by 10%. Automated Tyk API gateway key auditing, reducing active keys by 60%.
- **Co-Founder & CTO, SENS** (The Forge incubator, Sept 2025 to present): a smart wearable for healthcare professionals. Real-time sensor fusion across dual IMUs, an on-device ML classifier, low-power firmware in C with 72+ hour battery life, and custom hardware (KiCad and Altium PCB, 3D-printed enclosure, wireless power).
- **Software/Firmware Engineer Co-op, KROP** (May to Aug 2023): a Python and LangChain pipeline that summarizes agronomic research, plus embedded firmware prototypes for an aeroponic growth system.
- **Founder & Lead Developer, Focus** (2024): led a team of 3 building an iOS habit tracker in Swift with a Firebase backend; targeted push notifications improved 30-day retention by 15% across 100+ TestFlight users.

**Posture device prototype demo (Capstone):** as the board tilts away from the calibrated posture, the deviation readings climb past the threshold and the haptic driver fires, with a cooldown to stop repeat alerts (ESP32, BLE between two IMU nodes, DA7280 haptic driver). Source code is private; happy to walk through it.

<img src="assets/sens_demo.gif" width="300" alt="SENS posture wearable prototype: deviation readings rising until a haptic alert fires">

---

### Recent projects

- **Dense and sparse neural network acceleration (C++, CUDA)**: custom GEMM, GEMV, SpMM and SpMV kernels for an MNIST network. CUDA kernels with shared memory tiling, coalesced access and Tensor Core WMMA reached 6.1 TFLOP/s in mixed precision; the GPU network ran 2.6x faster than an Intel MKL baseline. Verified with 38 Google Test cases.
- **Out-of-order execution in a multicore cache simulator (C++)**: added a reorder buffer and load store queue with store to load forwarding to a cycle-based simulator, then swept ROB size and retire width to find the bottleneck.
- **[Northstar](https://github.com/kasra-n34/northstar)**: a local-first desktop app (Electron, React/TypeScript, Express) with a weekly AI coaching system built on the Anthropic API. 41 unit tests and a CI release workflow.
- **[Embedded Motion Intelligence](https://github.com/kasra-n34/Embedded-Motion-Intelligence)**: FreeRTOS firmware on a TI MSP432E401Y that streams LSM6DSO IMU data over UART; a host-side Random Forest classifies stationary, walking and running.

Earlier academic work: an FM software-defined radio (Python and C++, 20 ms latency on a Raspberry Pi), an FPGA image decompressor in Verilog, a pacemaker DCM with Simulink and Stateflow pacing logic, and a 2D LIDAR mapper on the MSP432.

_Some repositories are private to preserve academic integrity. Happy to walk through any of them._

---

### Skills

**Languages:** C, C++, CUDA, Python, Go, TypeScript, JavaScript, Swift, Java, Verilog
**Embedded and hardware:** FreeRTOS, I2C, UART, BLE, KiCad, Altium, Keil, PlatformIO, FPGA/RTL design
**Performance:** OpenMP, AVX2 SIMD, Tensor Cores, Intel MKL, Google Benchmark, NVIDIA nvbench, SLURM
**Backend and cloud:** REST APIs, Auth0, Datadog, Kubernetes, Firebase, React, Linux, Git
