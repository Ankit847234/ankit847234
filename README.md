# Hi, I'm Ankit Kumar Jha 👋

**Building NexCompute (AI Compute Control Plane) | GPU Systems & vLLM Contributor | Physics @ LNMU**

Building an AI Compute Control Plane to help AI teams analyze hardware dependencies, migrate workloads across GPU platforms, validate correctness, and benchmark cost and performance.

### Key Engineering Proof

**1. Upstream vLLM ROCm Contribution — MERGED**

[vLLM PR #68946](https://github.com/vllm-project/vllm/pull/68946)

- Fixed ROCm breakable CUDA graph defaults for GLM DSA and DeepSeek V3.2 MTP architectures.
- Merged into the official vLLM main branch.
- Passed 113 checks.
- Reviewer-validated AMD gfx950 benchmark reported a 3.35% increase in output-token throughput.

**2. CUDA-to-ROCm Dependency Scanner (V11)**

- Scanned 6,963 files in vLLM.
- Identified 1,983 files containing potentially hardware-specific dependencies.
- Analyzes Python, C++/CUDA kernels, custom operations, compiler flags, and build configurations.
- Built to assess hardware migration complexity across GPU platforms.

**3. Triton Kernel Benchmarking**

[triton-fused-quant-benchmark](https://github.com/Ankit847234/triton-fused-quant-benchmark)

Exploring fused quantization kernel benchmarking for efficient, low-latency LLM inference.

**4. Physics-Informed Reinforcement Learning**

[pinn-ppo-plasma-control](https://github.com/Ankit847234/pinn-ppo-plasma-control)

Developed a 2D plasma control project combining Physics-Informed Neural Networks (PINNs) and Proximal Policy Optimization (PPO).

---

### Technical Interests

- GPU Computing: CUDA, AMD ROCm, Triton
- AI Infrastructure: vLLM, LLM Inference, Model Serving
- Machine Learning: PyTorch, Reinforcement Learning, PINNs
- Programming: Python, C++

📫 **Contact:** ankit.k.jha2005@gmail.com

**LinkedIn:** https://www.linkedin.com/in/ankit-kumar-jha-782471402/
