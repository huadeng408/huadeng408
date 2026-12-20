# Yuanchen Peng

**Go & AI Backend** · Agent infrastructure, reliable workflows, and retrieval systems

M.S. Candidate in Artificial Intelligence (3rd Year, 211 University, Beijing) · Open to Go & AI Backend / Agent Infra roles · Contact: [ieeepyc@gmail.com](mailto:ieeepyc@gmail.com)

## Selected open-source contributions · Merged

### Agent Infrastructure & Runtime

| Project | Contribution |
| :--- | :--- |
| **OpenSandbox** | [#3400](https://github.com/opensandbox-group/OpenSandbox/pull/3400) Clean up background jobs after a PTY shell exits. [#3422](https://github.com/opensandbox-group/OpenSandbox/pull/3422) Clean up residual PTY jobs when the shell ignores `SIGHUP`. [#3925](https://github.com/opensandbox-group/OpenSandbox/pull/3925) Accept valid dotted Kubernetes PVC names without relaxing other volume name rules. |
| **Docker Agent** | [#5182](https://github.com/docker/docker-agent/pull/5182) Coalesce streamed answer persistence writes to reduce runtime I/O overhead. |
| **Orca** | [#68184](https://github.com/stablyai/orca/pull/68184) Remove a duplicate Zod copy from the Electron bundle so the build stays under its existing size limit. |
| **MCP Go** | [#1445](https://github.com/mark3labs/mcp-go/pull/1445) Preserve active SSE sessions on duplicate session IDs. |
| **OpenAI Codex Security** | [#3609](https://github.com/openai/codex-security/pull/3609) Surface Deep Scan cost-limit disk output in dry runs. [#3181](https://github.com/openai/codex-security/pull/3181) Include helper diagnostics when an SDK status assertion fails. |

### Cloud-Native & AI Infrastructure

| Project | Contribution |
| :--- | :--- |
| **Kubernetes** | [#144878](https://github.com/kubernetes/kubernetes/pull/144878) Remove an unnecessary dependency from the resource API and test that the pool-name limit stays consistent across API versions. |
| **Kueue** | [#21205](https://github.com/kubernetes-sigs/kueue/pull/21205) Make the scheduling simulator return the same interface in both build modes and no factory on error. [#21314](https://github.com/kubernetes-sigs/kueue/pull/21314) Extend CapacityBuffer controller tests to cover both workload update modes. |
| **DeepSpeed** | [#9300](https://github.com/deepspeedai/DeepSpeed/pull/9300) Prevent an install-time crash when CUDA-enabled PyTorch lacks the NCCL version binding. [#9299](https://github.com/deepspeedai/DeepSpeed/pull/9299) Clarify when `max_in_cpu` applies to ZeRO-3 training with NVMe offload. [#9301](https://github.com/deepspeedai/DeepSpeed/pull/9301) Explain how to build CPU ops when login and compute nodes support different instruction sets. |
| **VLLM-AIBrix** | [#3761](https://github.com/vllm-project/aibrix/pull/3761) Allocate unique RoleSet indices across StormService scale-out and rollouts. |
| **Kubernetes Gateway API** | [#5525](https://github.com/kubernetes-sigs/gateway-api/pull/5525) Prevent nested backend reference fields from being dropped in generated CRD API docs. |

## Selected projects

| Project | What it does |
| :--- | :--- |
| **[CodeOps-Agent](https://github.com/huadeng408/CodeOps-Agent)** | A Go and LangGraph coding agent with tool permissions, sandbox boundaries, persistent sessions, and resumable workflows. |
| **[RAG-High-Availability](https://github.com/huadeng408/RAG-High-Availability)** | A Go and Python multimodal knowledge-base backend with asynchronous ingestion, hybrid search, and page-level source citations. |
