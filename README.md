# Yuanchen Peng

**Go & AI Backend / Agent Infrastructure**<br>
M.S. candidate in AI · [ieeepyc@gmail.com](mailto:ieeepyc@gmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/opensandbox-dark.svg">
  <img src="./assets/opensandbox-light.svg" width="100%" alt="OpenSandbox · 4 merged PRs covering process cleanup, Kubernetes PVC names and documentation">
</picture>

| PR | OpenSandbox · 4 merged PRs |
| :--- | :--- |
| [#3400](https://github.com/opensandbox-group/OpenSandbox/pull/3400) | **Process cleanup**<br>Kept the shell’s PID reserved after exit so deleting or restarting a Linux session could safely stop leftover background jobs. |
| [#3422](https://github.com/opensandbox-group/OpenSandbox/pull/3422) | **PTY shutdown**<br>Stopped background jobs even if the shell ignores `SIGHUP`. |
| [#3925](https://github.com/opensandbox-group/OpenSandbox/pull/3925) | **Kubernetes PVC names**<br>Allowed dotted names like `models.pvc` without relaxing volume or pool rules. |
| [#3701](https://github.com/opensandbox-group/OpenSandbox/pull/3701) | **Docs** · Fixed the Go and C# snapshot option name. |

## Agent Infrastructure

- **Docker Agent** [#5182](https://github.com/docker/docker-agent/pull/5182) · Saved the first chunk immediately, then batched writes every 250 ms or 16 KiB to reduce I/O.
- **MCP Go** [#1445](https://github.com/mark3labs/mcp-go/pull/1445) · Made session registration atomic so a duplicate ID can’t disconnect an active SSE client.

## AI Infrastructure

- **vLLM AIBrix** [#3761](https://github.com/vllm-project/aibrix/pull/3761) · Prevented duplicate RoleSet indices during scale-out and rolling updates.
- **Kueue** [#21205](https://github.com/kubernetes-sigs/kueue/pull/21205) · Aligned simulator factory types across both builds and preserved a nil return on error.
- **DeepSpeed** [#9300](https://github.com/deepspeedai/DeepSpeed/pull/9300) · Fixed install crashes when a CUDA build of PyTorch lacks the NCCL version binding. *3 merged PRs total.*

## Developer Tools & Delivery

- **Orca** [#68184](https://github.com/stablyai/orca/pull/68184) · Removed a duplicate copy of Zod from the Electron main bundle to keep it within the existing size limit.
- **OpenAI Codex Security** [#3609](https://github.com/openai/codex-security/pull/3609) · Updated dry runs to show which partial results Deep Scan can save if it hits its cost limit.

## Selected projects

**[CodeOps-Agent](https://github.com/huadeng408/CodeOps-Agent)** checks tool permissions in Go and uses LangGraph to resume interrupted coding tasks.

**[RAG-High-Availability](https://github.com/huadeng408/RAG-High-Availability)** indexes files in the background, combines keyword and vector search, and cites source pages.
