# Yuanchen Peng

**Go & AI Backend / Agent Infrastructure**<br>
M.S. candidate in AI · [ieeepyc@gmail.com](mailto:ieeepyc@gmail.com)

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/opensandbox-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/opensandbox-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/opensandbox-dark.svg">
  <img src="./assets/opensandbox-light.svg" width="100%" alt="OpenSandbox · 6 merged PRs covering process cleanup, Kubernetes PVC names, Pool capacity, CLI terminal recovery and documentation">
</picture>

| PR | OpenSandbox · 6 merged PRs |
| :--- | :--- |
| [#3400](https://github.com/opensandbox-group/OpenSandbox/pull/3400) | **Process cleanup**<br>Reserved the Linux shell’s PID after exit so session deletion or restart could stop leftover jobs before PID reuse. |
| [#3422](https://github.com/opensandbox-group/OpenSandbox/pull/3422) | **PTY shutdown**<br>Cleaned up jobs in separate process groups even when the shell ignored `SIGHUP`. |
| [#3925](https://github.com/opensandbox-group/OpenSandbox/pull/3925) | **Kubernetes PVC names**<br>Accepted dotted PVC names such as `models.pvc` while keeping volume and pool naming rules intact. |
| [#3966](https://github.com/opensandbox-group/OpenSandbox/pull/3966) | **Kubernetes Pool capacity**<br>Added a regression test to ensure a terminating warm Pod still occupies a capacity slot until it is removed. |
| [#4068](https://github.com/opensandbox-group/OpenSandbox/pull/4068) | **CLI terminal recovery**<br>Restored the local terminal when a remote PTY stopped responding. |
| [#3701](https://github.com/opensandbox-group/OpenSandbox/pull/3701) | *Docs · Go and C# snapshot options.* |

## Agent Infrastructure

### Kubernetes Ecosystem

**K8s / Kubernetes** [#144878](https://github.com/kubernetes/kubernetes/pull/144878) · Removed a validation dependency from three resource API versions and verified the 253-character pool name limit. *1 merged PR.*

**K8s / Kueue** [#21314](https://github.com/kubernetes-sigs/kueue/pull/21314) · Covered CapacityBuffer reconciliation under both workload patch modes. [#21205](https://github.com/kubernetes-sigs/kueue/pull/21205) aligned simulator factory return types. *2 merged PRs.*

**K8s / Gateway API** [#5525](https://github.com/kubernetes-sigs/gateway-api/pull/5525) · Restored five missing fields in generated API reference documentation. *1 merged PR.*

**K8s / kubeadm** [#3350](https://github.com/kubernetes/kubeadm/pull/3350) · Upgrade tests for workload continuity and reconciliation. *Open PR.*

**K8s / Kubebuilder** [#6252](https://github.com/kubernetes-sigs/kubebuilder/pull/6252) · Configurable admission webhook timeouts in generated Helm charts. *Open PR.*

**K8s / Agent Sandbox** [#2745](https://github.com/kubernetes-sigs/agent-sandbox/pull/2745) · SandboxClaim shutdown policy documentation (open); [#2750](https://github.com/kubernetes-sigs/agent-sandbox/pull/2750) proposes an opt-in lifecycle policy for deleted sandbox Pods (draft).

### Docker Agent

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/stream-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/stream-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stream-dark.svg">
  <img src="./assets/stream-light.svg" width="100%" alt="Docker Agent · Assistant row writes in a local SQLite test fell from 4,097 to 6.">
</picture>

**Docker Agent** [#5182](https://github.com/docker/docker-agent/pull/5182) · Saved the first chunk immediately, then batched writes every 250 ms or 16 KiB. In a local SQLite test with 4,096 simulated chunks, writes to the assistant row fell **from 4,097 to 6**.

**Docker Agent** [#5251](https://github.com/docker/docker-agent/pull/5251) · Exposed enabled inline skills as ACP slash commands, including command precedence and agent-switch refresh. *2 merged PRs total.*

## AI Infrastructure

**DeepSpeed** [#9345](https://github.com/deepspeedai/DeepSpeed/pull/9345) · Fixed AutoTP checkpoint loading for GemmaRMSNorm and other unlisted normalization layers, validated on CPU and RTX 4060. [#9300](https://github.com/deepspeedai/DeepSpeed/pull/9300) fixed NCCL build metadata. *4 merged PRs total.*

**SGLang** [#57831](https://github.com/sgl-project/sglang/pull/57831) · Fixed Ling3’s non-streaming tool-call parser to preserve surrounding text and match streaming whitespace handling; verified parity across 49 streaming chunkings. *1 merged PR.*

**llama.cpp** [#34465](https://github.com/ggml-org/llama.cpp/pull/34465) · Added OpenCL support for contiguous FP32 Leaky ReLU, verified against a CPU reference on Intel graphics. [#35542](https://github.com/ggml-org/llama.cpp/pull/35542) added OpenCL support for F32 and F16 COL2IM_1D, reducing backend splits from 3 to 1 in a Qwen3-TTS layer test. *2 merged PRs total.*

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/roleset-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/roleset-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/roleset-dark.svg">
  <img src="./assets/roleset-light.svg" width="100%" alt="AIBrix · All 64 records were processed once in a local scale-out replay.">
</picture>

**vLLM Project / AIBrix** [#3761](https://github.com/vllm-project/aibrix/pull/3761) · Prevented RoleSet index collisions during scale-out and rolling updates. In a local Kubernetes replay, the old controller skipped 32 records and duplicated 32. The fixed controller processed **all 64 exactly once**. *1 merged PR.*

## Developer Tools & Delivery

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/bundle-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/bundle-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bundle-dark.svg">
  <img src="./assets/bundle-light.svg" width="100%" alt="ClickHouse · Six test cancellations still returned code 735. Extra executor error logs fell from six to zero.">
</picture>

**ClickHouse** [#141292](https://github.com/ClickHouse/ClickHouse/pull/141292) · Stopped the async executor from logging client cancellations as server errors during scalar subqueries. In six test runs, the client still received code `735` and **extra error logs fell from 6 to 0**. *2 merged PRs total.*

**Orca** [#68184](https://github.com/stablyai/orca/pull/68184) · Deduplicated Zod in the Electron main bundle to keep the profile worker under its original size limit.

**OpenAI Codex Security** [#3609](https://github.com/openai/codex-security/pull/3609) · Updated CLI dry runs to explain which partial results Deep Scan can save at its cost limit. *3 merged PRs total.*

*CI · [Spring Boot](https://github.com/spring-projects/spring-boot/pull/53184) &nbsp; · &nbsp; Docs · [Node.js](https://github.com/nodejs/node/pull/68247) · [Next.js](https://github.com/vercel/next.js/pull/103205)*

## Selected projects

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/codeops-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/codeops-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/codeops-dark.svg">
  <img src="./assets/codeops-light.svg" width="49%" alt="CodeOps-Agent · A run key represents permission-checked tool execution.">
</picture> <picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/rag-still-dark.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/rag-still-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/rag-dark.svg">
  <img src="./assets/rag-light.svg" width="49%" alt="RAG-High-Availability · Finding a passage and citing its source page.">
</picture>

**[CodeOps-Agent](https://github.com/huadeng408/CodeOps-Agent)** checks tool permissions in Go and uses LangGraph to resume interrupted coding tasks.

**[RAG-High-Availability](https://github.com/huadeng408/RAG-High-Availability)** indexes files in the background, combines keyword and vector search, and cites source pages.
