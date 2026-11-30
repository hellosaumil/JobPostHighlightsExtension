**Profile**: Senior Software Engineer (Graphics Software Infrastructure), ~6 yrs industry experience + M.S. Computer Science (SDSU, 3.8 GPA). Qualcomm, 2021–present. Focus: compute & agentic infrastructure; prior deep learning research in CV & speech.
**Target Roles**: Backend, Platform/Infrastructure, Developer Productivity, CI/CD & Test/Benchmarking Infrastructure, HPC/Compute Infrastructure, ML/AI Infrastructure, Agentic AI Tooling. (Secondary: Data/Observability Pipelines, Applied ML.)

**Experience Highlights**:

- Led pre-silicon GPU driver validation platform across 5 Snapdragon generations (8 Elite Extreme mobile, X Elite Extreme PC); scaled to 300K+ containers/week and 1B+ tests on Windows/Linux HPC farm via fault-tolerant runner harness in sandboxed runtimes (Vulkan, OpenCL, OpenGL ES: CTS, VKPerf, GFXReconstruct, Device-capture Replays).
- Built pre-silicon validation platform end-to-end; parallelized 1,100+ days of serial CPU Adreno emulation into a 24h nightly cycle (1100x) with Docker/Singularity on IBM Spectrum LSF and version-pinned Jenkins deploys.
- Automated regression bisection: cron Jenkins CI/CD dispatcher diffing nightly failures, bisecting Gerrit DAGs, and filing Jira tickets; `autoresearch`-style JSONL multi-bisection engine (`O(C log N)`) cut compute 80%, shrank triage from 3 days to <12h, and sustained 99% weekly pass rate across simulation, memory, compiler, and graphics regressions.
- Observability & data: FastAPI REST backend on RedisJSON/RediSearch (sub-second over 2M+ records); async RabbitMQ → PostgreSQL + DuckDB/Parquet data lake with Artifactory log offloading; standardized Pydantic schemas across 10+ Khronos suites adopted by on-device benchmark team for KPIs.
- Agentic AI: shipped OAuth2-secured MCP server over live infra APIs; led org-wide talks onboarding teams to Claude Code, Codex, and AI Skills.
- Applied ML (KORE Wireless, 2020–2021): owned full ML lifecycle for anomaly-detection APIs on Pandas ETL over live IoT telemetry; PowerBI 3D clustering dashboards for C-suite.
- Deep Learning & GPU Projects: M.S. thesis hybrid WGAN+CycleGAN audio augmentation (10x data, +8% vs SOTA, transfer learning); TensorFlow/Keras RNN/LSTM speech recognition on AWS EC2; distributed PySpark on AWS EMR/S3; PyCUDA real-time HD face recognition on NVIDIA GPGPUs (IEEE SysCon 2018, NVIDIA Academic Seeding Grant).

**Technical Skills**:

- **Languages**: Python (primary), Bash/Shell
- **Infra & Cloud**: Docker, Singularity, Kubernetes (Rancher, GKE), AWS (EMR, EC2, S3), GCP (GKE, GCS), IBM Spectrum LSF (HPC), Jenkins, Git/Gerrit, Jira, Artifactory, Linux/Windows
- **Backend & Data**: FastAPI, Pydantic, Pandas, RabbitMQ, Redis (RedisJSON/RediSearch), PostgreSQL, DuckDB, Parquet, REST APIs, async pipelines, OAuth2, PowerBI
- **GPU/Graphics Validation**: Vulkan, OpenCL, OpenGL ES, Khronos CTS, VKPerf, GFXReconstruct, Device-capture Replays, pre-silicon emulation
- **ML/AI & Agentic**: PyTorch, TensorFlow, Keras, PySpark, PyCUDA, LangGraph, FastMCP, MCP, Claude Code, Codex, AI Skills
