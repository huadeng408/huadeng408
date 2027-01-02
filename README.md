# Yuanchen Peng

**Go & AI Backend** · Inference Systems & Agent Runtimes

M.S. candidate in AI · [ieeepyc@gmail.com](mailto:ieeepyc@gmail.com)

<picture>
  <source media="(max-width: 951px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/agent-small-still-dark.svg">
  <source media="(max-width: 951px) and (prefers-reduced-motion: reduce)" srcset="./assets/agent-small-still-light.svg">
  <source media="(max-width: 951px) and (prefers-color-scheme: dark)" srcset="./assets/agent-small-dark.svg">
  <source media="(max-width: 951px)" srcset="./assets/agent-small-light.svg">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/agent-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/agent-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/agent-dark.svg">
  <img src="./assets/agent-light.svg" width="100%" alt="Agent Infra · OpenSandbox · 15 merged PRs. A terminal inside a glass sandbox.">
</picture>

**OpenSandbox** · 15 merged PRs

[**#3999**](https://github.com/opensandbox-group/OpenSandbox/pull/3999) · Made failed-snapshot recovery restart-safe, waiting for source-container unpause recovery before finalizing the failure.

| PR | Contribution |
| :--- | :--- |
| [#4298](https://github.com/opensandbox-group/OpenSandbox/pull/4298) | **Container log processing** · Indexed pending log spans by ACK token, cutting repeated-ACK time from **270.3 to 4.5 µs** and allocations from **4,114 to 16** in a 4,096-record benchmark. |
| [#3400](https://github.com/opensandbox-group/OpenSandbox/pull/3400) [#3422](https://github.com/opensandbox-group/OpenSandbox/pull/3422) | **Process cleanup** · Reserved the shell PID until cleanup and stopped orphaned jobs across process groups, even when the shell ignored `SIGHUP`. |
| [#3925](https://github.com/opensandbox-group/OpenSandbox/pull/3925) [#4018](https://github.com/opensandbox-group/OpenSandbox/pull/4018) | **Kubernetes compatibility** · Accepted dotted PVC names and fixed warm Pod creation for Pool names up to 253 characters. |
| [#4168](https://github.com/opensandbox-group/OpenSandbox/pull/4168) | **Python SDK** · Prevented retry backoff overflow. |
| [#4167](https://github.com/opensandbox-group/OpenSandbox/pull/4167) | **Resource limits** · Preserved exact CPU limits at nanocore precision. |

<details>
<summary>Other OpenSandbox contributions</summary>

- **CLI** · Restored the terminal when a remote PTY stalled [#4068](https://github.com/opensandbox-group/OpenSandbox/pull/4068) and capped the cleanup request timeout at two seconds [#4135](https://github.com/opensandbox-group/OpenSandbox/pull/4135).
- **Go SDK** · Preserved JSON `null` as distinct from an empty string [#4091](https://github.com/opensandbox-group/OpenSandbox/pull/4091) and checked readiness options before resuming a sandbox [#4094](https://github.com/opensandbox-group/OpenSandbox/pull/4094).
- **SQL** · Fixed queries that lost their results when a comment preceded the statement [#4133](https://github.com/opensandbox-group/OpenSandbox/pull/4133).
- Covered Pool capacity during Pod termination [#3966](https://github.com/opensandbox-group/OpenSandbox/pull/3966) and corrected snapshot options in the Go and C# guides [#3701](https://github.com/opensandbox-group/OpenSandbox/pull/3701).

</details>

**Docker Agent** · 7 merged PRs<br>
Batching writes after the first chunk cut updates to the assistant row **from 4,097 to 6** in a SQLite test with 4,096 simulated chunks [#5182](https://github.com/docker/docker-agent/pull/5182). Nested replies can now finish while the parent is still streaming [#5287](https://github.com/docker/docker-agent/pull/5287). Exposed inline skills as ACP slash commands [#5251](https://github.com/docker/docker-agent/pull/5251) and preserved unpriced usage across session reloads [#5288](https://github.com/docker/docker-agent/pull/5288). Ensured Zed receives ACP slash commands after session creation [#5339](https://github.com/docker/docker-agent/pull/5339). LSP rename now reports the files and edit counts already applied if a later workspace edit fails [#5418](https://github.com/docker/docker-agent/pull/5418). Isolated per-command provider lookups to eliminate a CI data race in model-list tests [#5455](https://github.com/docker/docker-agent/pull/5455).

**Kubernetes & ecosystem** · 11 merged PRs

| Project | Contributions |
| :--- | :--- |
| Kubernetes | Removed a validation dependency from three resource API versions and tested the 253-character pool name limit [#144878](https://github.com/kubernetes/kubernetes/pull/144878). |
| Kubespray | Restored Docker support on Debian 13 with deb822 APT repositories and a dedicated keyring, verifying idempotent setup and reset [#13934](https://github.com/kubernetes-sigs/kubespray/pull/13934). Fixed offline archive selection for Linux clusters when run on macOS [#13935](https://github.com/kubernetes-sigs/kubespray/pull/13935). Removed stale secondary NodeLocal DNS DaemonSets [#13921](https://github.com/kubernetes-sigs/kubespray/pull/13921), migrated Molecule to native Ansible inventory [#13922](https://github.com/kubernetes-sigs/kubespray/pull/13922), and centralized Youki, runc and Kata runtime binary paths to simplify reset [#13926](https://github.com/kubernetes-sigs/kubespray/pull/13926). Prevented duplicate runsc and kata-qemu runtime tables, with containerd configuration validation improving from **18/32 to 32/32** across two template versions [#13925](https://github.com/kubernetes-sigs/kubespray/pull/13925). |
| Kueue | Tested CapacityBuffer reconciliation in both workload patch modes [#21314](https://github.com/kubernetes-sigs/kueue/pull/21314) and aligned simulator factory return types [#21205](https://github.com/kubernetes-sigs/kueue/pull/21205). |
| Gateway API | Updated CRD reference generation depth [#5525](https://github.com/kubernetes-sigs/gateway-api/pull/5525). |
| Kind | Updated WSL2 session-affinity kernel guidance [#4344](https://github.com/kubernetes-sigs/kind/pull/4344). |

**[CodeOps-Agent](https://github.com/huadeng408/CodeOps-Agent)** · A coding agent that checks file and shell permissions in Go and resumes interrupted tasks from LangGraph checkpoints.

<picture>
  <source media="(max-width: 951px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/ai-small-still-dark.svg">
  <source media="(max-width: 951px) and (prefers-reduced-motion: reduce)" srcset="./assets/ai-small-still-light.svg">
  <source media="(max-width: 951px) and (prefers-color-scheme: dark)" srcset="./assets/ai-small-dark.svg">
  <source media="(max-width: 951px)" srcset="./assets/ai-small-light.svg">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/ai-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ai-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ai-dark.svg">
  <img src="./assets/ai-light.svg" width="100%" alt="AI Infra · SGLang, DeepSpeed and llama.cpp. A GPU built from layers of glass.">
</picture>

**DeepSpeed** · 6 merged PRs<br>
Fixed AutoTP checkpoint loading that left unrecognized normalization weights unloaded, including `GemmaRMSNorm`. A two-shard GemmaRMSNorm test matched reference inference on **CPU and an RTX 4060** [#9345](https://github.com/deepspeedai/DeepSpeed/pull/9345). Optimized selective AutoEP checkpoint loading, cutting read syscall volume from **95.22 MB to 1.30 MB** and median consolidation time from 1.024 s to 0.679 s in a 40-expert benchmark [#9375](https://github.com/deepspeedai/DeepSpeed/pull/9375). Fixed a build metadata probe when PyTorch lacks the NCCL version binding [#9300](https://github.com/deepspeedai/DeepSpeed/pull/9300). Preserved the CPU shared-memory fast path for eligible local groups and fixed non-local or replacement process groups to use distributed inference reductions [#9334](https://github.com/deepspeedai/DeepSpeed/pull/9334).

**SGLang** [#57831](https://github.com/sgl-project/sglang/pull/57831) · Fixed the Ling3 parser so it keeps text between and after tool calls. Streaming and non-streaming text matched across **49 chunking patterns**.

| PR | llama.cpp · 6 merged PRs |
| :--- | :--- |
| [#35794](https://github.com/ggml-org/llama.cpp/pull/35794) | **OpenCL max pooling** · **4.9× faster** in an operator benchmark on Intel integrated graphics (7.70 → 1.58 ms). |
| [#35878](https://github.com/ggml-org/llama.cpp/pull/35878) | **1D pooling** · Kept supported operations on the GPU, reducing scheduler splits from **3 to 1** on ten synthetic graphs with matching output checksums. |
| [#35692](https://github.com/ggml-org/llama.cpp/pull/35692) | **Reflection padding** · All **5,124** OpenCL cases matched the reference bit for bit. Three text-to-speech models produced identical audio. |
| [#35542](https://github.com/ggml-org/llama.cpp/pull/35542) | **COL2IM_1D** · Added an OpenCL kernel for 1D column-to-image conversion. |
| [#35763](https://github.com/ggml-org/llama.cpp/pull/35763) | **2D pooling** · Added OpenCL support for F32 pooling. |
| [#34465](https://github.com/ggml-org/llama.cpp/pull/34465) | **Leaky ReLU** · Added OpenCL support for contiguous F32 tensors. |

**vLLM-AIBrix** [#3761](https://github.com/vllm-project/aibrix/pull/3761) · Stopped scale-outs and rolling updates from assigning duplicate RoleSet indices, which could leave one workload partition unprocessed and another processed twice. A Kind scale-out replay went from 32 missing and 32 duplicated records to **zero of each**.

**llm-d Router** [#5698](https://github.com/llm-d/llm-d-router/pull/5698) · Added opt-in connection draining for standalone Envoy proxies. In a local Kubernetes rollout, a **25-second stream** completed without interruption and **209 of 209** concurrent short requests succeeded.

**[RAG-High-Availability](https://github.com/huadeng408/RAG-High-Availability)** · A retrieval service that indexes private documents in the background, combines keyword and vector search, and cites source pages in its answers.

<details>
<summary>Other systems contributions</summary>

- **ClickHouse** · Stopped reporting cancelled scalar subqueries as server errors [#141292](https://github.com/ClickHouse/ClickHouse/pull/141292) and fixed a race in an MSSQL gateway test [#141286](https://github.com/ClickHouse/ClickHouse/pull/141286).
- **Netty** · Clarified filesystem and alignment constraints for direct I/O transfers with io_uring [#18902](https://github.com/netty/netty/pull/18902).
- **Apache Dubbo** · Fixed a Triple RPC readiness check that could throw before the stream initialized [#16788](https://github.com/apache/dubbo/pull/16788).

</details>

[All merged contributions](https://github.com/pulls?q=is%3Apr+author%3Ahuadeng408+is%3Amerged)
