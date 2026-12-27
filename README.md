# Yuanchen Peng

**Go & AI Backend** · Agent Infra & AI Infra<br>
**[OpenSandbox #3999](https://github.com/opensandbox-group/OpenSandbox/pull/3999)** · Snapshot recovery now survives Kubernetes controller restarts.<br>
**SGLang** tool-call parsing · **DeepSpeed** checkpoint loading · **llama.cpp** OpenCL kernels

<picture>
  <source media="(max-width: 951px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/agent-small-still-dark.svg">
  <source media="(max-width: 951px) and (prefers-reduced-motion: reduce)" srcset="./assets/agent-small-still-light.svg">
  <source media="(max-width: 951px) and (prefers-color-scheme: dark)" srcset="./assets/agent-small-dark.svg">
  <source media="(max-width: 951px)" srcset="./assets/agent-small-light.svg">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/agent-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/agent-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/agent-dark.svg">
  <img src="./assets/agent-light.svg" width="100%" alt="Agent Infra · OpenSandbox · 13 merged PRs. A terminal inside a glass sandbox.">
</picture>

**Recovering from failed snapshots**<br>
A failed snapshot could leave the source container paused. I made the controller wait for the unpause job and persist the source Pod UID and recovery state across restarts.

| PR | OpenSandbox · 13 merged PRs |
| :--- | :--- |
| [#3400](https://github.com/opensandbox-group/OpenSandbox/pull/3400) [#3422](https://github.com/opensandbox-group/OpenSandbox/pull/3422) | **Process cleanup** · Reserved the shell PID until cleanup and stopped orphaned jobs across process groups, even when the shell ignored `SIGHUP`. |
| [#3925](https://github.com/opensandbox-group/OpenSandbox/pull/3925) [#4018](https://github.com/opensandbox-group/OpenSandbox/pull/4018) | **Kubernetes compatibility** · Accepted dotted PVC names like `models.pvc` and fixed warm Pod creation for Pool names up to 253 characters. |
| [#4168](https://github.com/opensandbox-group/OpenSandbox/pull/4168) | **Python SDK** · Fixed an overflow that could interrupt retries before the backoff limit took effect. |

<details>
<summary>7 more OpenSandbox PRs · CLI, Go SDK, SQL, tests and docs</summary>

- **CLI** · Restored the terminal when a remote PTY stalled [#4068](https://github.com/opensandbox-group/OpenSandbox/pull/4068) and capped the cleanup request timeout at two seconds [#4135](https://github.com/opensandbox-group/OpenSandbox/pull/4135).
- **Go SDK** · Preserved JSON `null` as distinct from an empty string [#4091](https://github.com/opensandbox-group/OpenSandbox/pull/4091) and checked readiness options before resuming a sandbox [#4094](https://github.com/opensandbox-group/OpenSandbox/pull/4094).
- **SQL** · Fixed queries that lost their results when a comment preceded the statement [#4133](https://github.com/opensandbox-group/OpenSandbox/pull/4133).
- **Tests and docs** · Covered Pool capacity during Pod termination [#3966](https://github.com/opensandbox-group/OpenSandbox/pull/3966) and corrected snapshot options in the Go and C# guides [#3701](https://github.com/opensandbox-group/OpenSandbox/pull/3701).

</details>

**Docker Agent** · 4 merged PRs<br>
Batching writes after the first chunk cut updates to the assistant row **from 4,097 to 6** in a local SQLite test with 4,096 simulated chunks [#5182](https://github.com/docker/docker-agent/pull/5182). Nested replies can now finish while the parent is still streaming [#5287](https://github.com/docker/docker-agent/pull/5287).

**Kubernetes** [#144878](https://github.com/kubernetes/kubernetes/pull/144878) · Removed a validation dependency from three resource API versions and added a regression test for the 253-character pool name limit.

<details>
<summary>8 more PRs · Docker Agent and the Kubernetes ecosystem</summary>

- **Docker Agent** · Exposed inline skills as ACP slash commands [#5251](https://github.com/docker/docker-agent/pull/5251) and preserved the distinction between unpriced and free usage across session reloads [#5288](https://github.com/docker/docker-agent/pull/5288).
- **Kubespray** · Removed a stale DaemonSet when secondary NodeLocal DNS was disabled [#13921](https://github.com/kubernetes-sigs/kubespray/pull/13921) and migrated a Molecule scenario to native Ansible inventory [#13922](https://github.com/kubernetes-sigs/kubespray/pull/13922).
- **Kueue** · Tested CapacityBuffer reconciliation in both workload patch modes [#21314](https://github.com/kubernetes-sigs/kueue/pull/21314) and aligned the simulator factory return types [#21205](https://github.com/kubernetes-sigs/kueue/pull/21205).
- **Docs** · Gateway API [#5525](https://github.com/kubernetes-sigs/gateway-api/pull/5525) · Kind [#4344](https://github.com/kubernetes-sigs/kind/pull/4344).

</details>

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

**SGLang** [#57831](https://github.com/sgl-project/sglang/pull/57831) · Fixed the Ling3 parser so it keeps text between and after tool calls. Streaming and non-streaming text matched across **49 chunking patterns**.

**DeepSpeed** [#9345](https://github.com/deepspeedai/DeepSpeed/pull/9345) · Fixed AutoTP checkpoint loading for normalization layers such as `GemmaRMSNorm`. A two-shard inference test matched the reference output on **CPU and an RTX 4060**. *4 merged PRs total.*

| PR | llama.cpp · 6 merged PRs |
| :--- | :--- |
| [#35794](https://github.com/ggml-org/llama.cpp/pull/35794) | **OpenCL max pooling** · Parallelized 128-wide windows with subgroups. One Intel GPU benchmark went **from 7.70 to 1.58 ms** per run (`8192×4×512×1`). |
| [#35878](https://github.com/ggml-org/llama.cpp/pull/35878) | **1D pooling** · Kept supported operations on the GPU. Scheduler splits dropped **from 3 to 1** on ten synthetic graphs with matching output checksums. |
| [#35692](https://github.com/ggml-org/llama.cpp/pull/35692) | **Reflection padding** · All **5,124** OpenCL cases matched the reference bit for bit. Three text-to-speech models produced identical audio. |

<details>
<summary>6 more PRs · llama.cpp and DeepSpeed</summary>

- **llama.cpp** · Added OpenCL kernels for `COL2IM_1D` [#35542](https://github.com/ggml-org/llama.cpp/pull/35542), 2D pooling [#35763](https://github.com/ggml-org/llama.cpp/pull/35763) and Leaky ReLU [#34465](https://github.com/ggml-org/llama.cpp/pull/34465).
- **DeepSpeed** · Fixed the build metadata probe when PyTorch lacks the NCCL version binding [#9300](https://github.com/deepspeedai/DeepSpeed/pull/9300). Docs [#9299](https://github.com/deepspeedai/DeepSpeed/pull/9299) and [#9301](https://github.com/deepspeedai/DeepSpeed/pull/9301).

</details>

**llm-d Router** [#5698](https://github.com/llm-d/llm-d-router/pull/5698) · Added opt-in connection draining for standalone Envoy proxies. In a local Kubernetes rollout, a **25-second stream** completed without interruption and **209 of 209** concurrent short requests succeeded.

**[RAG-High-Availability](https://github.com/huadeng408/RAG-High-Availability)** · A retrieval service that indexes private documents in the background, combines keyword and vector search, and cites source pages in its answers.

<details>
<summary>More systems work · ClickHouse, Apache Dubbo and others</summary>

- **ClickHouse** · Stopped reporting cancelled scalar subqueries as server errors [#141292](https://github.com/ClickHouse/ClickHouse/pull/141292) and fixed a race in an MSSQL gateway test [#141286](https://github.com/ClickHouse/ClickHouse/pull/141286).
- **Apache Dubbo** · Fixed a Triple RPC readiness check that could throw before the stream initialized [#16788](https://github.com/apache/dubbo/pull/16788).
- **AIBrix** · Prevented RoleSet index collisions during scale-out and rolling updates [#3761](https://github.com/vllm-project/aibrix/pull/3761).
- **Home Assistant Core** · Added Bluetooth diagnostics [#198169](https://github.com/home-assistant/core/pull/198169) [#198176](https://github.com/home-assistant/core/pull/198176), tested repair counters [#198170](https://github.com/home-assistant/core/pull/198170) and refactored Shelly light descriptions [#198177](https://github.com/home-assistant/core/pull/198177).

</details>

M.S. candidate in AI · [ieeepyc@gmail.com](mailto:ieeepyc@gmail.com)
