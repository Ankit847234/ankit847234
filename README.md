### Hi, I'm Ankit Kumar Jha — founder @NexCompute
Building an **AI Compute Control Plane** to automate CUDA-to-AMD/Intel migration, numerical correctness checks, and cost-per-token benchmarking inside CI/CD.

#### Key Engineering Proof:
- **Upstream vLLM ROCm Fix:** [vLLM PR #68946](https://github.com/vllm-project/vllm/pull/68946) — Validated for a **3–9% decode speedup** on AMD MI350 (gfx950) by adding GLM DSA & DeepSeek V3.2 MTP to default breakable CUDA graphs.
- **CUDA-to-ROCm Dependency Scanner (V11):** Scanned **6,963 files** in `vLLM` and identified **1,983 hardware-specific dependencies** (C++/CUDA kernels, compiler flags, custom ops).
- **Triton Kernel Benchmarking:** [triton-fused-quant-benchmark](https://github.com/Ankit847234/triton-fused-quant-benchmark) — Fused quantization kernel benchmarks for low-latency LLM inference.
- **Physics-Informed RL:** [pinn-ppo-plasma-control](https://github.com/Ankit847234/pinn-ppo-plasma-control) — 2D fusion plasma instability controller trained via PPO (**0.9996 accuracy**, **~2ms inference**).

📫 **Contact:** ankit.k.jha2005@gmail.com | [LinkedIn](https://www.linkedin.com/in/ankit-kumar-jha-782471402/)
